# AI Interview Prep

An AI-powered web app that helps you prepare for job interviews. Upload your resume, add a job description and a short self-description, and get a tailored interview report — likely technical and behavioral questions, skill gaps, a day-by-day prep plan, and an ATS-friendly tailored resume you can download as a PDF.

🔗 **Repo:** [github.com/Gagan2477/interview_ai](https://github.com/Gagan2477/interview_ai)

## Features

- 🔐 **Authentication** — register/login with JWT stored in an HTTP-only cookie, plus a token blacklist for logout
- 📄 **Resume parsing** — upload a PDF resume, parsed on the backend
- 🤖 **AI-generated interview report** — powered by Google Gemini, including:
  - A match score against the job description
  - Likely technical questions (with interviewer intent and how to answer)
  - Likely behavioral questions (with interviewer intent and how to answer)
  - Identified skill gaps with severity ratings
  - A day-by-day preparation plan
- 🧾 **Tailored resume PDF** — generates a job-specific, ATS-friendly resume and renders it to PDF with Puppeteer
- 📚 **Report history** — view all past interview reports for a logged-in user

## Tech Stack

**Backend**
- Node.js + Express 5
- MongoDB with Mongoose
- Google Gemini (`@google/genai`) for AI generation, with Zod schemas for structured output
- JWT (`jsonwebtoken`) + `bcryptjs` for auth
- `multer` for file uploads, `pdf-parse` for resume text extraction
- `puppeteer` for HTML → PDF resume generation

**Frontend**
- React 19 + React Router 7
- Vite
- Axios
- Sass

## Project Structure

```
interview_ai/
├── Backend/
│   ├── server.js                 # entry point
│   └── src/
│       ├── app.js                # express app setup
│       ├── config/                # database connection
│       ├── controllers/           # auth & interview controllers
│       ├── middlewares/           # auth guard, file upload
│       ├── models/                # user, interviewReport, blacklist
│       ├── routes/                # /api/auth, /api/interview
│       └── services/              # AI service (Gemini + Puppeteer)
└── Frontend/
    └── src/
        ├── app.routes.jsx         # route definitions
        ├── features/
        │   ├── auth/               # login/register pages, auth context & hooks
        │   └── interview/          # home/interview pages, interview context & hooks
        └── style/                 # global styles
```

## Getting Started

### Prerequisites

- Node.js (v18+ recommended)
- A MongoDB instance (local or Atlas)
- A Google Gemini API key ([Google AI Studio](https://aistudio.google.com/))

### 1. Clone the repo

```bash
git clone https://github.com/Gagan2477/interview_ai.git
cd interview_ai
```

### 2. Backend setup

```bash
cd Backend
npm install
```

Create a `.env` file in `Backend/`:

```env
PORT=3000
MONGODB_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
GOOGLE_GENAI_API_KEY=your_gemini_api_key
```

Start the backend (runs on port 3000):

```bash
npm run dev
```

### 3. Frontend setup

```bash
cd Frontend
npm install
npm run dev
```

The frontend runs on Vite's default dev server (`http://localhost:5173`) and is pre-configured to talk to the backend at `http://localhost:3000` with credentials enabled.

## API Overview

### Auth (`/api/auth`)

| Method | Endpoint         | Description                     | Access  |
|--------|------------------|----------------------------------|---------|
| POST   | `/register`      | Register a new user              | Public  |
| POST   | `/login`         | Log in with email & password     | Public  |
| GET    | `/logout`        | Log out and blacklist the token  | Public  |
| GET    | `/get-me`        | Get the logged-in user's details | Private |

### Interview (`/api/interview`)

| Method | Endpoint                          | Description                                                              | Access  |
|--------|------------------------------------|----------------------------------------------------------------------------|---------|
| POST   | `/`                                 | Generate an interview report from resume (PDF), self-description & job description | Private |
| GET    | `/`                                 | Get all interview reports for the logged-in user                        | Private |
| GET    | `/report/:interviewId`            | Get a single interview report by ID                                     | Private |
| POST   | `/resume/pdf/:interviewReportId`  | Generate a tailored resume PDF for a given report                       | Private |

> Private routes require a valid JWT, sent automatically via cookie after login/register.

## How It Works

1. A user logs in and submits their resume (PDF), a short self-description, and a target job description.
2. The backend extracts text from the resume PDF and sends it, along with the self-description and job description, to Gemini using a structured Zod schema.
3. Gemini returns a structured JSON report (match score, questions, skill gaps, prep plan), which is saved to MongoDB and returned to the user.
4. Optionally, the user can request a tailored resume, which Gemini generates as HTML and Puppeteer converts into a downloadable PDF.

## License

ISC
