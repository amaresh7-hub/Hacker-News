# Database design

The first thing I had to decide was how to store replies. On Hacker News, I can reply to a story, reply to a comment or reply to someone else’s reply. I also want to use the same upvote feature in all three cases.

I decided to keep stories and comments in one table called `Item`. The `item_type` field tells me whether a row is a story or a comment. The `parent_id` tells me what it’s replying to.

## ER diagram

I’m using Django’s built-in `User` model. The diagram shows the fields relevant to this project. I’ve included `ExportJob` for the export feature I plan to add later.

```mermaid
erDiagram
    USER ||--o{ ITEM : authors
    ITEM |o--o{ ITEM : parents
    USER ||--o{ VOTE : casts
    ITEM ||--o{ VOTE : receives
    USER ||--o{ FOLLOW : initiates
    USER ||--o{ FOLLOW : receives
    USER ||--o{ EXPORT_JOB : requests

    USER {
        int id PK
        string username UK
        string password "Django encoded password"
        string email "optional"
        boolean is_active
        boolean is_staff
        datetime date_joined
    }

    ITEM {
        bigint id PK
        int author_id FK
        bigint parent_id FK "null for stories"
        string item_type "story or comment"
        string title "required on active stories"
        string url "optional on stories"
        text text "description or comment"
        boolean is_deleted
        datetime created_at
        datetime updated_at
    }

    VOTE {
        bigint id PK
        int user_id FK
        bigint item_id FK
        datetime created_at
    }

    FOLLOW {
        bigint id PK
        int follower_id FK
        int followed_id FK
        datetime created_at
    }

    EXPORT_JOB {
        bigint id PK
        int user_id FK
        string status "pending, running, completed or failed"
        string file_key "private storage key, optional"
        datetime created_at
        datetime completed_at "optional"
    }
```

## How I’ll store a discussion

Suppose I post a calculator for estimating the cost of a print order. Two people ask different questions, and one of them asks a follow-up.

|  ID | Type    | Parent ID | Title or comment                                     |
| --: | ------- | --------: | ---------------------------------------------------- |
|  42 | Story   |      NULL | Show HN: A printing cost calculator                  |
|  51 | Comment |        42 | How do you calculate the cost of colour pages?       |
|  52 | Comment |        51 | I count colour and black-and-white pages separately. |
|  53 | Comment |        52 | Can I have both in the same PDF?                     |
|  54 | Comment |        42 | Do you deliver to the hostel?                        |

The first comment points to story 42. My answer points to comment 51, and the follow-up points to my answer. The delivery question goes directly under the story.

There’s a small detail here that matters when displaying the comment count. If I filter by `parent_id = 42`, I’ll get only 51 and 54. The story actually has four comments. To count the whole discussion, I’ll have to include the replies under those comments as well.

## Rules I’ll use when implementing the models

### Items

A story needs a title and has no parent. A comment needs some text and an existing parent. The server will take the author from the logged-in account and check that the parent belongs to the same discussion. Once an item is created, its parent stays the same.

If someone deletes comment 52, I’ll clear its text and set `is_deleted` to true. Comment 53 can still point to 52, so the follow-up stays in the right place. I’ll use the same approach for a removed story and leave it out of the public feeds.

### Votes

I’ll add a unique constraint on `(user_id, item_id)`. This lets me vote on several items and lets several people vote on the same item. It also prevents me from voting twice on one item.

A story starts with one point. A comment starts with zero. I’ll count the vote rows to get the additional points. Undoing a vote removes that user’s row. Authors can’t vote on their own items.

### Following

If user 7 follows user 12, I’ll store `follower_id = 7` and `followed_id = 12`. For user 12 to follow back, there would need to be a second row with the IDs reversed.

I’ll make the pair unique and add a check that the two IDs are different. To build the Following feed for user 7, I’ll look up the authors they follow and fetch those authors’ active stories.

### Exports

When a member requests an export, I’ll create a job linked to their account. Celery will prepare the file and update the job status. The download view will check the owner before returning the file.

[User stories](02-user-stories.md)
