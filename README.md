# Hacker News Clone

A full-stack web application inspired by Hacker News using Django.
The main objective of this project is to understand full-stack web
development by building the application from scratch.

## Tech Stack

- Frontend: HTML, CSS and Vanilla JavaScript
- Backend: Python, Django
- Database: PostgreSQL
- Version Control: Git and GitHub
- Deployment: Render

## Project Duration

31 December 2026 - 7 January 2027

## Documentation

- [User Personas](Documents/01-user-personas.md)
- [User Stories](Documents/02-user-stories.md)
- [ER Diagram](Documents/03-er-diagram.md)

## Current Progress

- Completed the initial Django project setup.
- Configured PostgreSQL as the database.
- Created a Django application named `home`.
- Configured URL routing, views and templates to render a basic webpage.
- Set up the GitHub repository.
- Deployed the initial Django application on Render.

## Run Locally

Clone the repository.

```bash
git clone https://github.com/amaresh7-hub/Hacker-News.git
cd Hacker-News
```

Create and activate a virtual environment.

```bash
python3 -m venv venv
source venv/bin/activate
```

Install dependencies.

```bash
pip install -r requirements.txt
```

Configure PostgreSQL database credentials and apply migrations.

```bash
python manage.py migrate
```

Start the development server.

```bash
python manage.py runserver
```

Open http://127.0.0.1:8000/ in the browser.

## Project Status

Under development.

## Reference

[Hacker News](https://news.ycombinator.com/)
