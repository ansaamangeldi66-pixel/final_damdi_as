
# Damdi As — Recipe Website

## Project Description

Damdi As is a full-stack recipe website designed
to help users discover recipes, find cooking ideas,
save favourite dishes and share their own recipes.

The website uses a PostgreSQL database and
a Node.js Express backend.

## Technologies

### Frontend
- HTML5
- CSS3
- JavaScript
- Fetch API
- LocalStorage

### Backend
- Node.js
- Express.js
- PostgreSQL
- pg
- dotenv

## Main Features

- Browse recipes from the database
- Search recipes by name
- Filter recipes by category
- Sort recipes by name and cooking time
- Save favourite recipes
- View recipe details in a modal window
- Submit personal recipes
- Client-side and server-side validation
- Dark and light themes
- Responsive design
- Loading and error messages
- Admin panel

## Project Structure

    damdi-as/
    ├── database/
    │   ├── schema.sql
    │   └── seed.sql
    ├── docs/
    │   ├── presentation.pdf
    │   └── Damdi_As_Final_Defense.pptx
    ├── public/
    │   ├── css/
    │   │   ├── styles.css
    │   │   └── admin.css
    │   ├── js/
    │   │   ├── common.js
    │   │   ├── recipes.js
    │   │   ├── favourites.js
    │   │   ├── share.js
    │   │   └── admin.js
    │   ├── index.html
    │   ├── recipes.html
    │   ├── details.html
    │   ├── healthy.html
    │   ├── share.html
    │   └── admin.html
    ├── db.js
    ├── server.js
    ├── .env.example
    ├── .gitignore
    ├── package.json
    ├── package-lock.json
    └── README.md

## Database

The PostgreSQL database is called damdi_as.

The database contains two tables.

### recipes

| Column | Data Type |
|---|---|
| id | SERIAL PRIMARY KEY |
| name | VARCHAR(100) |
| category | VARCHAR(30) |
| time | INTEGER |
| level | VARCHAR(20) |
| image | TEXT |
| text | TEXT |
| link | TEXT |

### submissions

| Column | Data Type |
|---|---|
| id | SERIAL PRIMARY KEY |
| name | VARCHAR(100) |
| category | VARCHAR(30) |
| time | INTEGER |
| ingredients | TEXT |
| instructions | TEXT |
| author | VARCHAR(100) |
| email | VARCHAR(150) |
| created_at | TIMESTAMP |

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | /api/recipes | Get all recipes |
| POST | /api/recipes | Add a new recipe |
| DELETE | /api/recipes/:id | Delete a recipe |
| POST | /api/submissions | Submit a recipe |
| GET | /api/submissions | Get all submissions |

## HTTP Status Code
- 200 OK
- 201 Created
- 204 No Content
- 400 Bad Request
- 404 Not Found
- 500 Internal Server Error

## Installation and Setup

### 1. Install dependencies

    npm install

### 2. Create the database

Open pgAdmin 4 and create a database named:

    damdi_as

### 3. Create database tables

Open Query Tool and execute database/schema.sql.

### 4. Insert initial data

Execute database/seed.sql once to insert 10 recipes.

### 5. Configure environment variables

Copy .env.example to a new file named .env (the .env file is in .gitignore and is never uploaded to GitHub).

    DB_HOST=localhost
    DB_PORT=5432
    DB_USER=postgres
    DB_PASSWORD=your_password
    DB_NAME=damdi_as
    PORT=3000

Replace your_password with your PostgreSQL password.

### 6. Start the server

    npm start

### 7. Open the website

http://localhost:3000

## Admin Panel

http://localhost:3000/admin.html

The admin page is not linked in the public menu; open it by this address.
A login is not required.

The administrator can:

- View all recipes
- Add new recipes
- Delete recipes
- View user submissions
- View recipe and submission counts

## Security

- Environment variables for database credentials
- Parameterized SQL queries
- Server-side validation
- Client-side validation
- Safe DOM manipulation using textContent
- Error handling with try/catch
- Sensitive files excluded using .gitignore

## Limitations

- The project is intended for local educational use.
- Admin authentication is not implemented.
- Favourites are stored in browser localStorage.
- Recipe images depend on external image URLs.

## Team and Who Did What

| # | Member | Role | Responsibility |
|---|---|---|---|
| 1 | Балсезім | Backend Developer | Node.js, Express, REST API endpoints, server-side validation and error handling |
| 2 | Қарақат | Database Developer | PostgreSQL, database schema, seed data and SQL queries |
| 3 | Аңсаған | Frontend Developer | Fetch API, dynamic recipe cards, search, filtering, sorting and favourites |
| 4 | Алина | UI/UX Developer | HTML, CSS, responsive design, dark mode and footer improvements |
| 5 | Жанару | Admin Panel and Testing | Admin panel, recipe submission form, functional testing and documentation |

## Fixes (Part 1 — Midterm 1 and Midterm 2 feedback)

| Feedback (what was wrong) | What we changed | File(s) |
|---|---|---|
| No mistakes in the Midterm feedback | — | — |

## What We Added for the Final Assessment

| Before (Midterm 2) | Final version |
|---|---|
| Static recipe data in `data.js` | Recipes are loaded from PostgreSQL with `fetch("/api/recipes")` |
| No backend server | Node.js + Express server, also serves the `public/` folder |
| No REST API | Five JSON routes with correct status codes |
| Form without storage | Form is checked in the browser, then saved to PostgreSQL via `POST /api/submissions` |
| Browser validation only | Server-side validation (400 + error message) |
| No recipe management | Admin page: list of submissions, add recipe, delete recipe |
| No error handling | `try/catch`, `console.error`, 500 JSON message, "Loading…" and error messages in the browser |
| No database settings | `.env` (not on GitHub) and `.env.example` |

## Conclusion

Damdi As demonstrates the integration of frontend,
backend and database technologies in a functional
full-stack web application.

## Final presentation

[presentation.pdf](docs/presentation.pdf) — six slides for the final assessment.

[Damdi_As_Final_Defense.pptx](docs/Damdi_As_Final_Defense.pptx) — editable PowerPoint version (six slides).
