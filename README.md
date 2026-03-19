# Kudos App (Full-stack)

A beginner-friendly full-stack app with **React (Vite)** frontend and **Node + Express** backend.

## Getting started

> ⚠️ This project requires **Node.js (>=18)** and **npm** installed on your machine.

1. Install dependencies (from the project root):

```bash
npm install
```

2. Run both servers (frontend + backend) together:

```bash
npm run dev
```

3. Open the app at:

- Frontend: http://localhost:5173
- API: http://localhost:4000/api/hello

## Project structure

- `client/` - React + Vite frontend
- `server/` - Express backend API

## Notes

- The frontend proxies requests starting with `/api` to the backend.
- Backend runs on port `4000`.
