# Student Authentication and Profile Management Portal

A full-stack student portal application built with React, Vite, Node.js, Express, and MongoDB (Mongoose). Users can register an account, log in with JWT-based authentication, view and update their profile details, and change their password.

## Features

- User registration with name, email format validation, duplicate email checks, and bcrypt password hashing (`bcryptjs`).
- User login returning a signed JSON Web Token (`jsonwebtoken`, 1-day expiration).
- Protected profile endpoints verified via `Authorization: Bearer <token>` middleware.
- Dashboard to view and update profile details (`name`, `email`) and change passwords (`currentPassword` verification).
- MongoDB connection readiness checks on API routes and a health endpoint (`GET /api/health`).

## Tech Stack

- **Frontend:** React 19, React Router DOM 7, Vite 8
- **Backend:** Node.js, Express 5, Mongoose 8, `bcryptjs`, `jsonwebtoken`, `cors`, `dotenv`
- **Database:** MongoDB

## Project Structure

```text
1AT24CS159-student-mart/
├── .gitignore
├── client/
│   ├── .gitignore
│   ├── README.md
│   ├── eslint.config.js
│   ├── index.html
│   ├── package-lock.json
│   ├── package.json
│   ├── vite.config.js
│   ├── public/
│   │   ├── favicon.svg
│   │   └── icons.svg
│   └── src/
│       ├── App.css
│       ├── App.jsx
│       ├── index.css
│       ├── main.jsx
│       ├── assets/
│       │   ├── hero.png
│       │   ├── react.svg
│       │   └── vite.svg
│       └── pages/
│           ├── Dashboard.jsx
│           ├── Registration.jsx
│           ├── dasboard.jsx
│           ├── login.jsx
│           └── regi.jsx
└── server/
    ├── .gitignore
    ├── index.js
    ├── package-lock.json
    ├── package.json
    ├── server.js
    ├── middleware/
    │   └── authenticate.js
    ├── models/
    │   └── users.js
    └── routers/
        ├── auth.js
        └── profile.js
```

Note: Active frontend routes in `client/src/App.jsx` use `login.jsx`, `regi.jsx`, and `dasboard.jsx` (`Dashboard.jsx` and `Registration.jsx` are legacy/unused components). `server/server.js` is an unused driver artifact.

## Frontend Routes

| Route | Component | Description |
|---|---|---|
| `/` | Redirect | Redirects to `/login` |
| `/login` | `client/src/pages/login.jsx` | Student login form; stores JWT in `localStorage` |
| `/register` | `client/src/pages/regi.jsx` | Account registration form |
| `/dashboard` | `client/src/pages/dasboard.jsx` | Profile management and password change view |

## API Endpoints

Base URL in development: `http://localhost:5000`

| Method | Endpoint | Auth Required | Description |
|---|---|---|---|
| `GET` | `/api/health` | No | Returns server and MongoDB connection status |
| `POST` | `/api/auth/register` | No | Registers a new user (`name`, `email`, `password`) |
| `POST` | `/api/auth/login` | No | Authenticates user and returns JWT (`token`) |
| `GET` | `/api/auth/me` | Yes | Returns the authenticated user without password |
| `GET` | `/api/profile` | Yes | Returns the authenticated user's profile |
| `PUT` | `/api/profile` | Yes | Updates `name` and `email` |
| `PUT` | `/api/profile/change-password` | Yes | Verifies `currentPassword` and sets `newPassword` |

## Environment Variables

Create `server/.env` before starting the backend:

| Variable | Required | Default | Description |
|---|---|---|---|
| `MONGO_URI` | Yes | — | MongoDB connection string |
| `JWT_SECRET` | Yes | — | Secret key used to sign and verify JWTs |
| `PORT` | No | `5000` | Port for the Express server |
| `CLIENT_URL` | No | `http://localhost:5173` | Allowed CORS origin for the frontend |

Note: Frontend pages currently send requests directly to `http://localhost:5000/api`.

## Setup and Run

### Prerequisites

- Node.js (v18+ recommended) and npm
- Running MongoDB instance (local or MongoDB Atlas)

### 1. Start the Backend

```bash
cd server
npm install
npm start
```

(`npm run dev` also runs `node index.js`.)

### 2. Start the Frontend

In a separate terminal:

```bash
cd client
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

### Frontend Build and Lint

```bash
cd client
npm run lint
npm run build
npm run preview
```
