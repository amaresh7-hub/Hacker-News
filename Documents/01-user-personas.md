# User Personas

I selected two real users from a Hacker News discussion about
SQLite transactions. One user shared a project he developed,
while the other participated in the technical discussion.

I used their public posts to understand how they interact with
Hacker News. Their goals, needs, motivations and frustrations
are inferred from their contributions.

## Persona 1 - Mike Seddon

### Background

- Name: Mike Seddon
- Hacker News username: seddonm1
- User type: Developer and content creator
- Interests: Software development, databases and technical experiments

Mike developed a tool to compare different types of SQLite
transactions and shared his work through a Show HN post.
He also published an article explaining his experiments.

### Goals

- Share his projects and technical findings with other developers.
- Receive feedback and suggestions from the community.
- Understand how his project behaves in different environments.
- Answer questions related to his work.
- Improve his project based on community feedback.

### Needs

- A simple form to submit projects with a title, URL and description.
- A dedicated discussion page for each submission.
- The ability to reply to individual comments.
- A Show HN page where users can discover his projects.
- The ability to view and manage his previous submissions.
- A voting system that helps useful contributions gain visibility.

### Motivation

- Sharing knowledge and practical experience with other developers.
- Learning from people with different technical backgrounds.
- Receiving constructive feedback on his projects.
- Connecting with developers who have similar interests.
- Improving his technical skills through community discussions.

### Frustrations

- Difficulty finding his previous submissions.
- Useful projects receiving little visibility.
- Unorganized comment sections that make conversations difficult
  to follow.
- Complicated submission forms.
- Irrelevant or unhelpful comments on technical discussions.

### References

- [Hacker News Profile](https://news.ycombinator.com/user?id=seddonm1)
- [Show HN Submission](https://news.ycombinator.com/item?id=40990641)
- [SQLite Transactions Article](https://reorchestrate.com/posts/sqlite-transactions/)

## Persona 2 - Simon Willison

### Background

- Name: Simon Willison
- Hacker News username: simonw
- User type: Developer, technical reader and active contributor
- Interests: Python, Django, databases and open-source software

Simon Willison is the creator of Datasette and one of the
original developers of Django.

In the same SQLite discussion, he answered a question about
asynchronous SQLite wrappers using an example from his own
Python code. His contribution shows how experienced developers
can share their knowledge through technical discussions.

### Goals

- Discover interesting technical articles and projects.
- Learn about new technologies and development approaches.
- Share technical knowledge with other developers.
- Participate in meaningful discussions.
- Discover other developers with similar interests.

### Needs

- A homepage displaying popular and recent stories.
- A threaded comment system that supports multiple levels of replies.
- The ability to reply directly to a specific comment.
- Parent links to understand the context of a reply.
- Collapse and expand functionality for long comment threads.
- An upvote system to support useful contributions.
- Search functionality to find previous discussions.
- The ability to follow interesting contributors.

### Motivation

- Learning new concepts from other developers.
- Sharing knowledge gained through practical experience.
- Supporting interesting open-source projects.
- Helping other developers solve technical problems.
- Participating in informative and meaningful discussions.

### Frustrations

- Difficulty navigating long comment threads.
- Losing the context of a reply in an unorganized discussion.
- Difficulty finding previously read articles and comments.
- Low-quality or irrelevant submissions.
- Missing useful contributions from interesting developers.

### References

- [Hacker News Profile](https://news.ycombinator.com/user?id=simonw)
- [Technical Comment](https://news.ycombinator.com/item?id=40995986)
- [About Simon Willison](https://simonwillison.net/about/)

## Summary

Mike represents users who submit projects and expect feedback
from the community. Simon represents users who discover content,
share knowledge and participate in technical discussions.

Understanding these two personas helped me identify the main
features required for my Hacker News clone, including story
submission, authentication, threaded comments, upvotes,
user profiles, following and search.
