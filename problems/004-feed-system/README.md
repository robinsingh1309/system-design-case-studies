# 004. Design a Feed System

## Problem Statement

Design a feed system similar to the news feeds used by Instagram, Facebook, Twitter, and LinkedIn.

Users should be able to create text posts and retrieve a feed containing recent posts from the people they follow. The design explores push, pull, and hybrid feed-generation models.

---

## 1. Requirements and Assumptions

### Functional Requirements

1. A user can create a post.
2. A user can retrieve posts in their feed as a JSON response.

### Non-Functional Requirements

1. Low latency.
2. High availability.

### Scope Assumption

- Posts contain text only.
- Images and videos are outside the current scope.

### Capacity Estimation

Back-of-the-envelope traffic and storage calculations have not been included yet. They can be added later when defining expected users, posts per day, followers per user, read/write ratio, and retention period.

---

## 2. API Design

### Create a Post

```http
POST /api/post
```

Request:

```json
{
  "content": "Text-based post"
}
```

Response:

```json
{
  "postId": "generated-post-id"
}
```

### Get the Feed

```http
GET /api/feed
```

The initial feed-generation idea is:

1. Get the user's follower/followee list.
2. Get the latest 10 posts for each followed user, assuming each has at least 10 posts.
3. Merge the posts and order them by timestamp, with the latest post first.

Response:

```json
[
  {
    "content": "Post content",
    "metadata": {}
  }
]
```

---

## 3. Data Model

### `POST`

| Field | Purpose |
|---|---|
| `postId` | Primary key for the post. |
| `authorId` | User who created the post. |
| `content` | Text content of the post. |
| `createdAt` | Post creation timestamp. |

Index: `(authorId, createdAt DESC)` for reading an author's latest posts.

### `FOLLOW`

| Field | Purpose |
|---|---|
| `followerId` | User who follows another user. |
| `followeeId` | User being followed. |

Indexes:

- `(followerId, followeeId)` for finding whom a user follows.
- `(followeeId, followerId)` for finding a user's followers.

### `FEED_STORE`

| Field | Purpose |
|---|---|
| `followerId` | Owner of the materialized feed. |
| `postId` | Post included in that feed. |
| `createdAt` | Timestamp used to order feed entries. |

Index: `(followerId, createdAt DESC)` for retrieving a user's newest feed entries.

---

## 4. Design Approaches

### Push Model — Fan-out on Write

![Push model: fan-out on write for normal users](assets/push-model.png)

When a normal user creates a post:

1. The API Gateway sends the request to the Post Service.
2. The Post Service stores the post and publishes `{postId, authorId, createdAt}` to the message queue.
3. A worker reads the author's followers from the `FOLLOW` database.
4. The worker adds the post to each follower's `FEED_STORE`.
5. The Feed Service reads the prepared feed and fetches the corresponding post data.

This makes feed reads fast, but a post from an account with many followers creates a large amount of write work. The diagram therefore uses this model for normal users.

### Pull Model — Fan-out on Read

![Pull model: fan-out on read for hot users and celebrities](assets/pull-model.png)

When a feed is requested:

1. The Feed Service reads the list of accounts followed by the user.
2. It fetches recent posts from those accounts and combines them into the feed.

This avoids writing a celebrity's post into millions of follower feeds, but feed generation requires more work at read time. The diagram uses this model for hot users and celebrities.

### Hybrid Model

![Hybrid model: push for normal users and pull for celebrities](assets/hybrid-model.png)

The hybrid model combines both approaches:

- Posts from normal users are pushed asynchronously into follower feed stores.
- Posts from hot users or celebrities are pulled when a user requests their feed.
- The Feed Service combines the prepared entries with recently fetched celebrity posts and orders the result.

This balances read latency with the high write amplification caused by celebrity accounts, at the cost of more feed-merging logic.

### Easy Way to Remember

- **Push:** deliver a newspaper to every subscriber when it is published.
- **Pull:** visit each publisher and collect the latest newspapers when you want to read.
- **Hybrid:** deliver regular newspapers, but fetch high-demand special editions only when requested.

---

## 5. Design Decisions and Trade-offs

| Model | Best fit in this design | Main advantage | Main trade-off |
|---|---|---|---|
| Push | Normal users | Very fast feed reads. | Higher write and storage cost for every new post. |
| Pull | Hot users and celebrities | Avoids fan-out writes to very large follower sets. | More work and latency when reading the feed. |
| Hybrid | A system containing both user types | Balances read speed and write amplification. | More complex classification, merging, ordering, and failure handling. |

The message queue keeps fan-out work outside the post-creation request, while the worker allows that work to scale independently.

---

## 6. Editable Diagram

[Open the original Excalidraw file](assets/feed-system.excalidraw)

The PNG diagrams above are the supplied exports. The Excalidraw file is preserved so the architecture can be edited later.

---

## 7. Future Improvements

- Add back-of-the-envelope traffic, storage, bandwidth, and fan-out estimates.
- Define feed pagination and cursor behavior.
- Decide how to rank posts beyond chronological ordering.
- Add caching, retry, duplicate-event, and failed-worker handling.
- Define how the system identifies hot users and when it switches between push and pull.
