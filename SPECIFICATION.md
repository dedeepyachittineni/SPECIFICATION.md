# Kudos App Specification

This document describes the full specification for the **Kudos App**, including the frontend UX, backend API, data model, and moderation rules.

---

## 1. Overview

**Kudos App** is a simple full-stack web application where users can send short "kudos" messages to one another. It includes:

- A **React + Vite** frontend UI for submitting and viewing kudos.
- A **Node + Express** backend API that stores kudos in memory.
- A moderation system to keep content safe and positive.

---

## 2. User Experience (UX)

### 2.1 Main Screen

The UI contains:
- A header that shows a friendly message fetched from the API.
- A **Send kudos** form with fields:
  - **From** (sender name)
  - **To** (recipient name)
  - **Message** (kudos text)
- A list of recent kudos with:
  - The message (quoted)
  - The sender and recipient.

### 2.2 Form Behavior

- All fields are required.
- On submit, the form posts to the API and immediately shows the newly created kudo at the top of the list.
- Errors returned from the API (validation, moderation blocking, etc.) are shown inline.

---

## 3. Backend API

### 3.1 Base URL

- Backend listens on: `http://localhost:4000`

### 3.2 Routes

#### `GET /api/hello`
- Response: `{ message: string }`
- Used to confirm the backend is reachable and to display a welcome message.

#### `GET /api/kudos`
- Response: array of kudos objects.

#### `POST /api/kudos`
- Request body (JSON):
  - `from` (string) - sender name
  - `to` (string) - recipient name
  - `message` (string) - kudos text
- Response (success): `201 Created` with the saved kudo object.
- Response (error): `400 Bad Request` with `{ error: string }`.

### 3.3 Kudo Object Schema

```json
{
  "id": 1,
  "from": "Alice",
  "to": "Bob",
  "message": "Great job on the launch!"
}
```

- `id`: unique integer (server-generated)
- `from`: sender name (string)
- `to`: recipient name (string)
- `message`: kudos text (string)

---

## 4. Moderation Rules

The app enforces a simple moderation layer before saving a kudo.

### 4.1 Blocked Content (Strict)

A kudo is rejected with `400 Bad Request` if any of the following are true:

- The message contains any of the following (case-insensitive):
  - Profanity / hate speech (e.g., slurs, explicit sexual content)
  - Threats, violent language, or encouragement of harm
  - Harassment or bullying (e.g., targeted insults)
- The `from` or `to` fields contain spam indicators (URLs, phishing content, or suspicious patterns).

### 4.2 Allowed Content (Friendly)

- Positive encouragement
- Gratitude messages
- Recognition of accomplishments or effort

### 4.3 Moderation Implementation Notes

Because the current prototype stores data in memory, moderation is done on the backend just before saving. The backend should:

1. Normalize input (trim whitespace)
2. Validate required fields exist
3. Check for blocked phrases/words
4. Return a clear error message on rejection

---

## 5. Future Enhancements (Optional)

Potential improvements for later versions:

- Persist kudos in a database (SQLite/Postgres) instead of memory.
- User accounts and authentication.
- Admin UI for reviewing or removing inappropriate kudos.
- Rate limiting to prevent spam.
- Enhanced moderation with an external service (e.g., content moderation API).

---

## 6. Running the App

From the project root:

```bash
npm install
npm run dev
```

- Frontend: `http://localhost:5173`
- API: `http://localhost:4000/api/hello`
