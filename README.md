# Quiz App

A web app for taking timed multiple-choice quizzes, built with Flask and SQLite.

## Features

- Register, log in and log out
- Browse the available quizzes
- Take multiple-choice quizzes (login required)
- Countdown timer that submits the quiz when time runs out

Two sample quizzes are included.

## Getting started

You need [Python 3](https://www.python.org/downloads/) and Git.

1. Download the project:

   ```bash
   git clone https://github.com/Jeffrey55661/python-final-project-2024.git
   cd python-final-project-2024
   ```

2. Install Flask:

   ```bash
   python -m pip install flask
   ```

3. Start the app from inside the `quizz_app` folder:

   ```bash
   cd quizz_app
   python app.py
   ```

4. Open <http://127.0.0.1:5000> and register an account.

### Rebuilding the database

The repo includes a ready-to-use database. To start with a fresh one:

1. Stop the app and delete `quizz_app/database/quiz.db`. This erases all accounts.
2. Run `python app.py` from `quizz_app` to create the tables, then stop it with `Ctrl+C`.
3. Run `python create_questions.py` once to add the sample quizzes.

## Project structure

```text
quizz_app/
├── app.py                Routes and app startup
├── config.py             Flask settings
├── IPBlocking.py         Decorator that blocks listed IP addresses
├── create_questions.py   Loads the sample quizzes
├── schema.sql            Database tables
├── questions.sql         Sample quizzes and questions
├── database/             SQLite database
├── models/               User and quiz database code
├── static/               CSS and JavaScript
└── templates/            HTML pages
```

## Known issues

- **Scores always show 0%.** The quiz form and the grading code use different names and values for answers, and the results page doesn't receive the calculated score.
- **Results aren't saved.** The database change is never committed.

The app is for local use only.
