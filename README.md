# Library Management System

A full-stack bookstore app with a React frontend, Python (FastAPI) backend, and SQLite database.

---

## Features

- Browse all books in a sortable table (title, author, genre, published date, price, stock)
- Search by title, author, or genre — results update live
- Filter by genre or stock availability
- In Stock / Out of Stock badge per book
- Admin login — only admins can Add, Edit, or Delete books
- Guest users can browse and search freely (read-only)
- 20 pre-seeded books on first run

---

## Project Structure

```text
LibraryManagementSystem/
├── backend/
│   ├── main.py          # FastAPI app — all routes
│   ├── database.py      # SQLite setup, schema, seed data
│   ├── schemas.py       # Pydantic request/response models
│   ├── auth.py          # Login, session tokens, role check
│   └── requirements.txt
└── frontend/
    ├── src/
    │   ├── App.jsx                    # Root component, auth state
    │   └── components/
    │       ├── BookTable.jsx          # Table view for all books
    │       ├── BookForm.jsx           # Add / Edit modal form
    │       ├── SearchBar.jsx          # Search + filter controls
    │       └── LoginForm.jsx          # Login screen
    ├── index.html
    ├── vite.config.js
    └── package.json
```

---

## Getting Started

### Prerequisites

- Python 3.10+
- Node.js 18+

---

### 1. Backend

```bash
cd LibraryManagementSystem/backend

# Create and activate virtual environment (optional but recommended)
python -m venv .venv
.venv\Scripts\activate        # Windows
# source .venv/bin/activate   # macOS / Linux

pip install -r requirements.txt
uvicorn main:app --reload
```

Backend runs at: `http://localhost:8000`  
Interactive API docs: `http://localhost:8000/docs`

---

### 2. Frontend

Open a second terminal:

```bash
cd LibraryManagementSystem/frontend
npm install
npm run dev
```

Frontend runs at: `http://localhost:5173`

---

## Accounts & Roles

| Username | Password   | Role  | How created          |
|----------|------------|-------|----------------------|
| admin    | admin123   | Admin | Auto-seeded on start |
| any      | any        | User  | Self-register via UI |

- **Login is required** to access the app — the login screen is the entry point.
- Anyone can **create a new account** via the "Create Account" tab. New accounts get `role=user` (read-only).
- Only `admin` accounts see Edit and Delete buttons and the "+ Add Book" button.
- An admin can be created by directly inserting a row into the `users` table with `role='admin'`.

**Validation rules for registration:**

- Username: minimum 3 characters, must be unique
- Password: minimum 6 characters

---

## API Endpoints

| Method | Endpoint         | Auth Required | Description                           |
|--------|------------------|---------------|---------------------------------------|
| POST   | `/auth/register` | No            | Create account — returns token + role |
| POST   | `/auth/login`    | No            | Login — returns token + role          |
| POST   | `/auth/logout`   | Bearer token  | Invalidate session                    |
| GET    | `/books`         | No            | List books (search/filter params)     |
| GET    | `/books/{id}`    | No            | Get single book                       |
| POST   | `/books`         | Admin only    | Add a new book                        |
| PUT    | `/books/{id}`    | Admin only    | Update a book                         |
| DELETE | `/books/{id}`    | Admin only    | Delete a book                         |
| GET    | `/genres`        | No            | List all distinct genres              |

### Query Parameters for `GET /books`

| Param      | Type    | Example           | Description                     |
|------------|---------|-------------------|---------------------------------|
| `search`   | string  | `?search=orwell`  | Search title, author, or genre  |
| `genre`    | string  | `?genre=Fantasy`  | Filter by exact genre           |
| `in_stock` | boolean | `?in_stock=true`  | Filter by stock availability    |
| `year_from`| integer | `?year_from=2000` | Filter by published year range  |
| `year_to`  | integer | `?year_to=2020`   | Filter by published year range  |

---

## Database

SQLite file is created automatically at `backend/bookstore.db` on first run.  
To reset to seed data, delete `bookstore.db` and restart the backend.

**Books table columns:** `id`, `title`, `author`, `genre`, `description`, `price`, `stock`, `published_month`, `published_year`

**Users table:** `id`, `username`, `password_hash` (SHA-256), `role`

**Sessions table:** `token`, `user_id`, `username`, `role`

---

## Tech Stack

| Layer    | Technology                |
|----------|---------------------------|
| Frontend | React 18, Vite            |
| Backend  | Python, FastAPI, Uvicorn  |
| Database | SQLite (built-in)         |
| Auth     | Token-based (session DB)  |
