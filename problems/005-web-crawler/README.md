# 005. Design a Web Crawler

## Problem Statement

Design a scalable web crawler that starts from a supplied set of seed URLs, traverses linked pages, extracts text content, and stores the results for later access.

The crawler should schedule work politely, avoid repeatedly processing the same URL or content, survive temporary failures, and allow fetching and parsing to scale independently.

---

## 1. Requirements and Assumptions

![Requirements, scope, and capacity assumptions](assets/requirements-and-capacity.png)

### Functional Requirements

1. Crawl the web from a given set of seed URLs.
2. Extract text from each fetched page.
3. Store the extracted text in an accessible form.
4. Extract newly discovered URLs and return them to the crawl frontier.

### Non-Functional Requirements

- **Scalability:** support a very large number of pages and parallel crawler workers.
- **Availability:** continue processing when individual workers or requests fail.
- **Performance:** maintain high crawl, parse, and storage throughput.
- **Politeness:** follow each domain's crawl rules and avoid overwhelming its servers.

### Out of Scope

- Non-text content such as images and videos.
- JavaScript-rendered or other dynamic page content.
- Pages that require authentication or login.

---

## 2. Back-of-the-Envelope Estimation

The calculation in the design uses decimal units for a text-only crawl:

| Assumption | Value |
|---|---:|
| Starting websites or URL groups | 1 billion |
| Average pages per website | 100 |
| Total pages | 100 billion |
| Average page size | 100 KB |
| Raw storage | Approximately 10 PB |

```text
1 billion × 100 pages × 100 KB ≈ 10 PB
```

The bandwidth calculation implies completing the crawl in approximately one day:

```text
10 PB ÷ 86,400 seconds ≈ 116 GB/second
100 billion pages ÷ 86,400 seconds ≈ 1.16 million pages/second
```

Using the rounded `100,000`-second divisor from the diagram gives approximately `100 GB/second` and `1 million pages/second`.

These numbers describe raw input only. Replication, metadata, queue storage, extracted text, indexes, retries, and recrawls would increase the actual capacity requirement.

---

## 3. Basic High-Level Design

![Basic web crawler high-level design](assets/basic-hld.png)

The initial loop is:

1. The **URL Frontier** supplies the next URL.
2. The **Crawler** resolves the domain through DNS and fetches the webpage.
3. The crawler extracts text and stores it in object storage.
4. The crawler extracts links from the page.
5. Newly discovered URLs return to the frontier for future crawling.

This design explains the core behavior, but the crawler performs fetching, parsing, storage, and link extraction in one component. A failure or bottleneck in one operation can slow the whole pipeline.

---

## 4. Detailed Design

![Detailed web crawler design](assets/detailed-hld.png)

![Detailed design with deduplication and operational notes](assets/detailed-hld-with-deduplication.png)

### End-to-End Flow

1. Seed URLs enter the **URL Frontier**.
2. The frontier schedules an eligible URL and sends it to a **Crawler**.
3. The crawler checks the domain's `robots.txt` rules and crawl delay.
4. The crawler resolves DNS, using Redis as a DNS cache to reduce repeated lookups.
5. The crawler fetches the page and stores the raw HTML in S3.
6. It records or updates URL state and the S3 reference in the Metadata DB.
7. It publishes `{url, attemptCount}` to the Parsing Queue.
8. A parser worker obtains the raw HTML reference, downloads the page from S3, extracts text and links, and calculates a content hash.
9. New text content is stored in a separate S3 location.
10. Newly extracted URLs return to the URL Frontier.

### Why the URL Frontier Is More Than a FIFO Queue

The frontier acts as a scheduler. It should choose work based on:

- Whether the URL has already been discovered.
- The domain's `robots.txt` rules.
- The last time that domain was crawled.
- The domain-specific crawl delay.
- Retry eligibility and backoff time.

SQS provides durable queueing in this design, while the scheduling logic is responsible for deciding when a URL is eligible to be placed on the work queue.

### Fetching and Parsing Are Decoupled

The crawler only downloads a webpage, stores its raw HTML, and records metadata. The Parsing Queue hands CPU-heavy parsing work to independent workers.

This separation provides:

- Independent scaling of network-bound crawlers and CPU-bound parsers.
- Retry of parsing without downloading the page again.
- Backpressure when parsing temporarily falls behind fetching.
- Smaller failure boundaries.

### Failure Handling

- Failed fetch or parse tasks are retried with jittered backoff.
- `attemptCount` tracks how many times a task has run.
- After the retry limit is exhausted, the task goes to a dead-letter queue (DLQ) for inspection or later replay.
- URL status is updated so interrupted work can be recovered instead of silently lost.

---

## 5. Data Model

### `URL`

| Field | Purpose |
|---|---|
| `id` | Internal identifier. |
| `urlLink` | Canonical URL being crawled. |
| `s3Link` | Reference to the stored raw HTML. |
| `lastCrawledTime` | Last successful crawl time. |
| `hashOfPageContent` | Hash used for content deduplication. |

Index: `urlLink`. At scale, this should normally be a unique index or conditional write so concurrent workers cannot insert the same URL twice.

### `DOMAIN`

| Field | Purpose |
|---|---|
| `domain` | Domain name and lookup key. |
| `lastCrawledTime` | Used to enforce per-domain delay. |
| `robots` | Parsed `robots.txt` rules, including user agent, disallowed paths, and crawl delay. |

Index: `domain`.

---

## 6. Deduplication

### URL Deduplication

Before scheduling a discovered URL:

1. Canonicalize the URL.
2. Check whether it already exists in the URL store.
3. Skip it if it exists; otherwise record and schedule it.

A database uniqueness constraint or atomic conditional insert is safer than a separate check-then-insert operation because multiple workers may discover the same URL concurrently.

### Page-Content Deduplication

After downloading and parsing raw HTML:

1. Normalize the relevant page content.
2. Calculate its content hash.
3. If the hash already exists, do not store another copy of the extracted text.
4. If the hash is new, store the extracted text and record the hash.
5. Update the URL metadata even when the content is a duplicate.

URL deduplication prevents repeated crawling of one address. Content deduplication prevents storing the same content when it is available through different addresses.

---

## 7. Component Responsibilities

| Component | Responsibility |
|---|---|
| Seed URLs | Starting points supplied to the crawler. |
| URL Frontier | Deduplicates, prioritizes, and schedules URLs while enforcing politeness. |
| Frontier Queue (SQS) | Durably buffers URLs ready to be fetched. |
| Crawler | Resolves DNS, fetches pages, stores raw HTML, and updates metadata. |
| Redis | Caches DNS results to reduce repeated resolver calls. |
| Metadata DB | Stores URL state, domain crawl policy, timestamps, hashes, and S3 references. |
| Raw HTML S3 | Stores the original downloaded HTML. |
| Parsing Queue (SQS) | Decouples page fetching from parsing. |
| Parser Worker | Extracts text and links, calculates hashes, and emits discovered URLs. |
| Extracted Text S3 | Stores deduplicated text output. |
| DLQ | Retains tasks that still fail after the retry limit. |

---

## 8. Design Decisions and Trade-offs

| Decision | Benefit | Trade-off |
|---|---|---|
| Store raw HTML in S3 | Durable, scalable storage and parsing can be retried without refetching. | Adds object-storage cost and an extra read before parsing. |
| Keep metadata separate from page bodies | Fast URL/domain lookups without placing large content in the database. | Metadata and object storage must remain consistent. |
| Separate fetch and parse queues | Each stage scales independently and absorbs temporary spikes. | Introduces asynchronous processing and more failure states. |
| Cache DNS in Redis | Reduces repeated DNS latency and resolver traffic. | Cached entries must expire and handle DNS changes. |
| Schedule by domain | Respects crawl delays and protects external websites. | More complex than a global FIFO queue and may reduce maximum throughput. |
| Hash page content | Avoids storing duplicate text from different URLs. | Hashing costs CPU and requires a scalable hash lookup store. |

---

## 9. Easy Way to Remember

Think of the crawler as a library collection operation:

- **Seed URLs** are the first list of libraries to visit.
- The **URL Frontier** is the trip planner that decides which library can be visited next.
- The **Crawler** collects and photographs each book.
- **S3 raw storage** keeps the photographs.
- The **Parsing Queue** sends photographs to librarians.
- **Parser workers** read the pages, copy useful text, and discover references to other libraries.
- **Deduplication** prevents shelving the same book twice.
- The **DLQ** is the problem desk for books that repeatedly fail processing.

The memory rule is: **schedule politely, fetch once, store raw, parse separately, deduplicate, and repeat.**

---

## 10. Editable Diagram

[Open the original Excalidraw file](assets/web-crawler.excalidraw)

The PNG diagrams above are the supplied exports. The Excalidraw file is preserved so the architecture can be edited later.

---

## References

- [Hello Interview: Web Crawler](https://www.hellointerview.com/learn/system-design/problem-breakdowns/web-crawler)
- [ByteByteGo: Design a Web Crawler](https://bytebytego.com/courses/system-design-interview/design-a-web-crawler)
- [AlgoMaster: Designing a Web Crawler](https://blog.algomaster.io/p/design-a-web-crawler-system-design-interview)
