# ER Diagram — Hacker News Clone

## Entities

- **User:** Account, profile, and access level.
- **Item:** A story or a comment. A story can be a link or text; a comment can belong to a story or another comment.
- **Vote:** One user's upvote on one item. A unique constraint on `(user_id, item_id)` prevents duplicate votes.
- **Follow:** A directed relationship from one user to another. A unique constraint prevents duplicate follows.
- **ExportJob:** Tracks a user's asynchronous text export request handled by Celery.

## Mermaid ER Diagram

[Paste this into [Mermaid Live Editor](https://mermaid.ai/app/projects/39e6fb4a-f99e-45a4-9737-bb7ecd75c84f/diagrams/35bd8e71-6d91-4b3b-bdb9-c30ad88b500e/share/invite/eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJkb2N1bWVudElEIjoiMzViZDhlNzEtNmQ5MS00YjNiLWJkYjktYzMwYWQ4OGI1MDBlIiwiYWNjZXNzIjoiRWRpdCIsInB1cnBvc2UiOiJzaGFyZS1pbnZpdGUiLCJpYXQiOjE3OTg3MDE2NDcsImV4cCI6MTgwMTI5MzY0N30.T79M4DqQ5iA5Nh_ZoExg73vS1ayLnjaN_1dpYSoUCnM?entryPoint=share-modal)

```mermaid
erDiagram
    USER ||--o{ ITEM : creates
    USER ||--o{ VOTE : casts
    ITEM ||--o{ VOTE : receives
    USER ||--o{ FOLLOW : follows
    USER ||--o{ FOLLOW : is_followed_by
    USER ||--o{ EXPORT_JOB : requests
    ITEM o|--o{ ITEM : has_replies

    USER {
        bigint id PK
        string username UK
        string email UK
        string password_hash
        string bio
        boolean is_active
        boolean is_staff
        datetime date_joined
    }

    ITEM {
        bigint id PK
        bigint author_id FK
        bigint parent_id FK "null for a story"
        string item_type "story or comment"
        string title "story title"
        string url "optional story URL"
        text text "story body or comment body"
        datetime created_at
        datetime updated_at
        boolean is_deleted
    }

    VOTE {
        bigint id PK
        bigint user_id FK
        bigint item_id FK
        datetime created_at
    }

    FOLLOW {
        bigint id PK
        bigint follower_id FK
        bigint followed_id FK
        datetime created_at
    }

    EXPORT_JOB {
        bigint id PK
        bigint user_id FK
        string status "pending, running, completed, failed"
        string file_path
        datetime created_at
        datetime completed_at
    }
```

## Rules to Implement

- `ITEM.parent_id` is empty for stories; for comments it points to the story or parent comment. This creates threaded replies.
- `ITEM.author_id` identifies who can edit or delete the item; administrators can moderate it.
- A user can vote only once per item: unique `(user_id, item_id)`.
- A user cannot follow themselves; unique `(follower_id, followed_id)`.
- Search is handled by Elasticsearch as an external index; it does not need a relational table in this ERD.
- `EXPORT_JOB` stores export status and file location; Celery performs the work in the background.
