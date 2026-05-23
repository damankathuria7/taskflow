# TaskFlow

A full-stack task management application with authentication, categories, priorities, and filtering.

## Features

- **User Authentication** — Secure registration and login with bcrypt password hashing and JWT sessions
- **Task Management** — Create, edit, complete, and delete tasks
- **Categories** — Organize tasks by category (work, personal, health, finance, learning)
- **Priority Levels** — High, medium, and low priority with visual indicators
- **Filtering & Search** — Filter by status, priority, or search by keyword
- **Dashboard Stats** — At-a-glance view of total, pending, completed, and high-priority tasks
- **Responsive Design** — Works on desktop and mobile
- **Dark UI** — Modern dark theme

## Tech Stack

- **Backend:** Node.js, Express
- **Database:** SQLite (via better-sqlite3)
- **Auth:** bcrypt + JWT (httpOnly cookies)
- **Frontend:** Vanilla HTML/CSS/JavaScript (no framework dependencies)

## Setup

```bash
npm install
npm start
```

Open `http://localhost:3000` in your browser.

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/register | Create account |
| POST | /api/login | Sign in |
| POST | /api/logout | Sign out |
| GET | /api/me | Get current user |
| GET | /api/tasks | List tasks (with filters) |
| POST | /api/tasks | Create task |
| PUT | /api/tasks/:id | Update task |
| DELETE | /api/tasks/:id | Delete task |
| GET | /api/stats | Get task statistics |

## Screenshots

![TaskFlow Dashboard](screenshot.png)

## License

MIT
