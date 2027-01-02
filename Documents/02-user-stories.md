# User Stories - Hacker News Clone

## Actors and Permissions

| Actor     | Allowed actions                                                                             |
| --------- | ------------------------------------------------------------------------------------------- |
| Visitor   | Browse public feeds, profiles and discussions. Register or log in.                          |
| Member    | Submit stories, comment, reply, upvote, undo votes and follow other members.                |
| Author    | A member who owns a story or comment. Can edit or delete their own contributions.           |
| Moderator | A staff member who can moderate content through Django admin based on assigned permissions. |

The [user personas](01-user-personas.md) helped me understand
what different users expect from the application.

All permissions will be checked on the backend. Operations that
modify data will use POST requests with CSRF protection.

## Core Features

### Accounts and Story Discovery

| ID   | User Story                                                                                            | Acceptance Criteria                                                                                                                                                                                                                  |
| ---- | ----------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| US01 | As a visitor, I want to browse popular and recent stories so that I can discover interesting content. | Both Top and New pages are accessible without login. Top displays stories based on points, followed by submission time. New displays the latest stories first. Each page displays 30 stories with a More link to view the next page. |
| US02 | As a visitor, I want to create an account so that I can participate in discussions.                   | Users can register with a unique username and valid password. Duplicate usernames, invalid passwords and mismatched passwords display appropriate error messages.                                                                    |
| US03 | As a registered user, I want to log in and log out so that I can securely access my account.          | Valid credentials allow login. Invalid credentials display an error. The username appears in the navigation bar after login. Logging out ends the session. Unauthenticated users cannot perform restricted actions.                  |
| US04 | As a reader, I want to access the original article and its discussion separately.                     | Clicking a link story opens its external URL. Clicking a text story opens its discussion. The comments link opens the local discussion page. Invalid story IDs return a 404 response.                                                |

### Story Submission and Management

| ID   | User Story                                                                                                     | Acceptance Criteria                                                                                                                                                                                                                                               |
| ---- | -------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| US05 | As a member, I want to submit an article, question or project so that other users can discover and discuss it. | A title is required. Users can provide a URL, text or both. A submission without a URL becomes a text discussion. Invalid URLs are rejected. The story is associated with the logged-in user and appears in the appropriate feeds.                                |
| US06 | As an author, I want to edit or delete my stories so that I can correct mistakes or remove unwanted content.   | Only the author can edit or delete their story through the public interface. Editing preserves existing comments and the story ID. Deleted stories disappear from public feeds, while existing discussions remain accessible through a deleted-story placeholder. |

### Comments and Threaded Discussions

| ID   | User Story                                                                                                         | Acceptance Criteria                                                                                                                                                                                                                                                            |
| ---- | ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| US07 | As a member, I want to comment on stories and reply to existing comments so that I can participate in discussions. | Logged-in users can add comments and reply to other comments. Empty comments are rejected. Each reply is associated with its immediate parent. Multiple levels of nested comments are supported. Replies cannot be attached to comments belonging to another story.            |
| US08 | As a reader, I want to navigate, collapse and expand comment threads so that I can easily read long discussions.   | Nested replies are displayed with indentation. Parent links navigate to the corresponding comments. Collapsing a comment hides its reply branch. Expanding restores the branch and its previous nested state. Discussions remain readable when JavaScript is disabled.         |
| US09 | As a comment author, I want to edit or delete my comments so that I can correct or withdraw my contributions.      | Only the owner can edit or delete a comment through the public interface. Editing preserves the comment's parent relationship. Deleting replaces the original content with a placeholder and preserves existing replies. Deleted comments cannot receive new replies or votes. |

### Upvotes, Profiles and Following

| ID   | User Story                                                                                                                      | Acceptance Criteria                                                                                                                                                                                                                                                 |
| ---- | ------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| US10 | As a member, I want to upvote interesting stories and comments so that I can support useful contributions.                      | Each upvote increases the points by one. A user can vote only once per item. Users cannot upvote their own contributions. Visitors must log in before voting.                                                                                                       |
| US11 | As a member, I want to undo my upvote so that I can correct an accidental vote.                                                 | Removing an upvote decreases the points by one. Users can remove only their own votes. Repeated undo requests do not change the points further. Vote counts remain correct after refreshing the page.                                                               |
| US12 | As a reader, I want to view user profiles and follow or unfollow other users so that I can discover their future contributions. | Profiles display the username, account creation date, karma and public submissions. Logged-in users can follow and unfollow other users. Duplicate follows and self-following are prevented. Following a user does not automatically create a reverse relationship. |
| US13 | As a member, I want a Following feed so that I can discover stories submitted by users I follow.                                | The feed displays active stories from followed users, ordered by submission time. Unfollowing a user removes their stories from the Following feed. Public feeds remain unchanged. An appropriate message is displayed when the feed is empty.                      |

## Business Rules

### Story Categories

- New displays all active stories in chronological order, with
  the latest submission first.
- Ask HN displays text-based discussions without an external URL,
  except submissions classified as Show HN.
- Show HN displays submissions whose titles begin with "Show HN".
- Story categories are determined during submission and updated
  whenever a story is edited.

### Points and Karma

- Every new story starts with one point.
- Every new comment starts with zero points.
- Each valid upvote adds one point.
- Removing an upvote removes one point.
- A user can upvote an individual story or comment only once.
- Users cannot upvote their own contributions.
- Karma is calculated from valid upvotes received on the user's
  active stories and comments.
- For the initial version, the Top feed will rank stories based
  on points, followed by submission time and ID.

Hacker News uses a more complex ranking system that also considers
the age of submissions. I will start with a simple ranking system
and improve it later if time permits.

### Threaded Comments

- Every comment belongs to a story.
- A top-level comment is attached directly to the story.
- A nested reply is attached to its immediate parent comment.
- Multiple levels of nested replies are supported.
- Comments belonging to the same parent are displayed with older
  comments first, using ID to resolve ties.
- The total comment count includes active comments and nested replies.
- Deleted comments display a placeholder to preserve the discussion.
- Deleted stories and comments cannot receive new replies or upvotes.

### Authentication and Authorization

- Visitors can browse public content without creating an account.
- Users must log in to submit stories, comment, vote or follow others.
- Only the author can edit or delete their own contributions through
  the public interface.
- Moderator permissions are managed through Django admin.
- Users cannot change the author or parent of an existing contribution.
- Authorization checks are performed on the server.
- State-changing operations use POST requests with CSRF protection.

## Delivery Order

Project duration: 31 December 2026 to 7 January 2027 (8 days).

| Date        | Goal                                                                                                                                              | Stories                           |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------- |
| 31 Dec 2026 | Understand Hacker News, identify features, prepare user personas, user stories and ER diagram.                                                    | Requirements and planning         |
| 1 Jan 2027  | Set up the Django project, GitHub repository, PostgreSQL database and dummy deployment on Render. Submit the mentor deliverables before 1 PM IST. | Foundation                        |
| 2 Jan 2027  | Create Django applications, database models and migrations. Implement registration, login, logout and authentication.                             | US02–US03                         |
| 3 Jan 2027  | Implement story submission, editing, deletion, homepage, New, Ask HN, Show HN and pagination.                                                     | US01, US04–US06                   |
| 4 Jan 2027  | Implement threaded comments, nested replies, collapse and expand functionality, ownership checks and deletion placeholders.                       | US07–US09                         |
| 5 Jan 2027  | Implement upvotes, undo upvotes, karma, user profiles, following, Following feed and story ranking.                                               | US10–US13 and final US01 ordering |
| 6 Jan 2027  | Improve the frontend, fix remaining issues and implement Elasticsearch and Celery if the core features are complete.                              | US14–US15                         |
| 7 Jan 2027  | Test all implemented features, fix bugs, verify the final deployment, update documentation and prepare for the final review.                      | All implemented user stories      |

I plan to complete the core features by 5 January and use the
remaining two days for advanced features, testing, deployment
and final review preparation.

## Advanced Features

These features will be implemented after completing and testing
the core features.

| ID   | User Story                                                                                       | Acceptance Criteria                                                                                                                                                                                                                                                                        |
| ---- | ------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| US14 | As a reader, I want to search stories using keywords so that I can easily find relevant content. | Elasticsearch indexes story titles and text. Users can search using keywords. Edited stories are updated in the search index and deleted stories are removed. A search service failure does not prevent users from browsing other pages.                                                   |
| US15 | As a member, I want to export my contributions so that I can keep a copy of my data.             | An export request creates a background task using Celery. A worker generates a downloadable file containing the user's active contributions. Only the requesting user can access the export status and download the file. Failed exports display an appropriate status and can be retried. |

## Future Improvements

- Edit user profiles.
- Add and remove favorite stories.
- Hide and unhide stories.
- Jobs page.
- Past stories and historical rankings.
- Best stories and best comments.
- Curated highlights.
- Improved story ranking based on points and submission time.

## References

- [User Personas](01-user-personas.md)
- [Database Design and ER Diagram](03-er-diagram.md)
- [Hacker News](https://news.ycombinator.com/)
- [Hacker News FAQ](https://news.ycombinator.com/newsfaq.html)
- [Show HN Guidelines](https://news.ycombinator.com/showhn.html)
