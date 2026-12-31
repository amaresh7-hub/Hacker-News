# User Stories — Hacker News Clone

## Core Stories

### Public Reader

- As a visitor, I should be able to view the latest and top stories without logging in.
- As a visitor, I should be able to open a story and read its comments.
- As a visitor, I should see a proper 404 page for an invalid URL.

### Account and Access

- As a visitor, I should be able to register, log in, and log out.
- As a user, I should be able to view and update my profile.
- As a user, I should only be able to edit or delete my own stories and comments.
- As an administrator, I should be able to manage inappropriate content.

### Stories and Comments

- As a logged-in user, I should be able to submit a link story or a text story.
- As a story author, I should be able to edit or delete my own story.
- As a logged-in user, I should be able to comment on a story.
- As a user, I should be able to reply to a comment and view replies as nested threads.
- As a comment author, I should be able to edit or delete my own comment.

### Voting and Following

- As a logged-in user, I should be able to upvote a story or comment (like-style feedback).
- As a user, I should not be able to vote more than once on the same item.
- As a logged-in user, I should be able to follow and unfollow another user.
- As a user, I should be able to view the people I follow and my followers.

## Bonus Stories — After Core Features

- As a user, I should be able to search stories by title and text using Elasticsearch.
- As a user, I should be able to request an export of my content as a text file.
- As a user, I should be able to download the export when the Celery background task is complete.

## Delivery Checklist

- **31 Dec:** Finish requirements, create Django project, connect database, push code, deploy a basic version to Render.
- **1–2 Jan:** Registration, login/logout, profile, and authorization.
- **3–4 Jan:** Story submission, listing, detail page, edit/delete, and 404 handling.
- **5 Jan:** Upvotes and follow/unfollow.
- **6 Jan:** Threaded comments and permissions; test core flows.
- **7 Jan:** Elasticsearch search and Celery export, only if core features are stable.
- **8 Jan:** Fix bugs, test deployment, update README, and verify the live application.
