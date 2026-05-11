# ExamPro Online

ExamPro Online is a Django-based computer-based test platform for practicing and reviewing mock exams. It includes email-based sign up and login, timed multiple-choice exams, a question palette, automatic scoring, answer review, topic-wise analysis, and a student dashboard that tracks attempt history.

The project currently ships with a local SQLite database and a built-in question bank for four subjects:

- Physics
- Chemistry
- Mathematics
- Computer Science

## What this project does

The app simulates an NTA-style CBT workflow:

1. A student creates an account or signs in with email and password.
2. From the dashboard, the student starts either a subject-specific practice test or a complete mock test.
3. The exam screen shows one question at a time, a countdown timer, navigation controls, and a question palette.
4. Answers can be saved, cleared, or marked for review.
5. On submission, the system stores the attempt, calculates score and accuracy, and shows a detailed result page.
6. The result page includes overall performance, topic-wise breakdown, and a table of every response.

## Tech Stack

- Python
- Django 5.2
- SQLite
- HTML templates
- CSS
- JavaScript

The backend logic lives in the `exams` app, while the project configuration is under `online_exam`.

## Main Features

- Email-based user registration and login
- Session-based exam start and timed exam flow
- Subject-wise tests and complete mock test mode
- Auto-seeded question bank for the four supported subjects
- Question palette with visited, answered, unattempted, and review states
- Save and next, clear response, and mark for review actions
- Automatic scoring, accuracy calculation, and time tracking
- Topic-wise analysis on the results page
- Attempt history on the dashboard
- Admin panel for managing questions, results, and responses
- Downloadable plain-text question paper

## Project Structure

- `manage.py` - Django management entry point
- `db.sqlite3` - Local SQLite database
- `online_exam/` - Project settings, URLs, ASGI, and WSGI config
- `exams/models.py` - Question, result, and response models
- `exams/views.py` - Authentication, dashboard, exam, submission, and result logic
- `exams/urls.py` - App URL routes
- `exams/admin.py` - Admin registrations
- `exams/templates/exams/` - Login, dashboard, exam, and result templates
- `exams/static/exams/` - CSS and JavaScript assets

## Data Model

### Question
Stores each MCQ with:

- subject
- question text
- options A to D
- correct answer
- topic

### Result
Stores one completed exam attempt with:

- user
- subject
- title
- total questions
- attempted, correct, incorrect
- score
- accuracy
- time taken
- submission timestamp

### UserResponse
Stores each selected answer for a question in a given attempt, including whether it was correct and whether it was marked for review.

## How the App Works

### Authentication

The login page supports both sign up and sign in. During sign up, the email address is used as the Django username.

### Dashboard

After login, the dashboard shows:

- total attempts
- best score
- best accuracy
- average accuracy
- test cards for each subject and the complete mock test
- recent attempt history

### Exam Flow

The exam screen is powered by JavaScript and Django template data. It handles:

- question rendering
- answer selection
- timer countdown
- subject navigation buttons
- response state tracking
- automatic submission when the timer ends

### Result Screen

After submission, the result page shows:

- total questions
- attempted questions
- score
- accuracy
- total time taken
- correct vs incorrect vs unattempted count
- topic-wise analysis
- a per-question response table
- recent attempts list

## Setup Instructions

### 1. Clone or open the project

Open the `ExamPro` folder in VS Code or your terminal.

### 2. Create and activate a virtual environment

On Windows PowerShell:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, run:

```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
```

Then activate the environment again.

### 3. Install dependencies

```powershell
pip install -r requirements.txt
```

### 4. Apply database migrations

```powershell
python manage.py migrate
```

The app uses SQLite by default, so no separate database server is required.

### 5. Create an admin user

```powershell
python manage.py createsuperuser
```

Use this account to access the Django admin panel at `/admin/`.

### 6. Run the development server

```powershell
python manage.py runserver
```

Open the app at:

- `http://127.0.0.1:8000/`
- `http://127.0.0.1:8000/admin/`

## Using the Application

1. Open the home page and create an account or sign in.
2. Go to the dashboard.
3. Choose a subject test or the complete mock test.
4. Answer questions, mark items for review, and use the palette to jump between questions.
5. Submit the exam manually or wait for the timer to finish.
6. Review the result summary and detailed response analysis.

## Admin Panel

The Django admin panel is available at `/admin/`.

From there you can manage:

- questions
- exam results
- individual user responses

## Notes

- The app automatically seeds a built-in question bank the first time the dashboard, exam, or result views are used.
- Questions are grouped across Physics, Chemistry, Mathematics, and Computer Science.
- The exam duration is 30 minutes per attempt.
- Results are stored per attempt, so the same user can take multiple tests and compare progress over time.
- The project is configured for local development with `DEBUG = True` in `online_exam/settings.py`.

## Troubleshooting

- If you see missing tables or database errors, rerun `python manage.py migrate`.
- If the exam shows no questions, make sure you have opened the dashboard or started an exam at least once so the built-in question bank can be created.
- If static files do not load, confirm you are running the development server from the project root and that the `exams` app is installed.

## License

No license file is currently included in the repository.
