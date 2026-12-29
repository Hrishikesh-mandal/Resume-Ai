# Resume-Ai

An AI-powered interview preparation app. Upload your resume, paste a job description, and get a report tailored to that role, plus a matching resume as a PDF.

## Features

- Register, log in and log out (JWT stored in a cookie)
- Match score between your profile and the job
- Likely technical and behavioral questions, with the intention behind each and a suggested answer
- Skill gaps ranked by severity
- Day-wise preparation plan
- Tailored resume download as a PDF
- History of your previous reports

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 19, Vite, React Router, Axios, SCSS |
| Backend | Node.js, Express 5, Multer |
| Database | MongoDB with Mongoose |
| AI | Google Gemini, structured output with a Zod-derived JSON schema |
| PDF | pdf-parse (reading), Puppeteer (generating) |
| Auth | JSON Web Tokens, bcryptjs |
| DevOps | Docker, Docker Compose, Nginx, GitHub Actions, GHCR |

## How it works

1. The API extracts text from the uploaded PDF.
2. The text, job description and self-description are sent to Gemini.
3. The structured response is saved as a report in MongoDB.
4. For a resume download, Gemini returns HTML, which Puppeteer renders to PDF.

## Getting started

### Prerequisites

- Node.js 20.19 or later
- MongoDB, either local or MongoDB Atlas
- A [Google Gemini API key](https://aistudio.google.com/apikey)

### 1. Clone

```bash
git clone https://github.com/Hrishikesh-mandal/Resume-Ai.git
cd Resume-Ai
```

### 2. Configure the backend

Create `Backend/.env`:

```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/resume-ai
JWT_SECRET=replace_with_a_long_random_string
GOOGLE_GENAI_API_KEY=your_gemini_api_key
```

### 3. Run the backend

```bash
cd Backend
npm install
npm run dev
```

### 4. Run the frontend

In a second terminal:

```bash
cd Frontend
npm install
npm run dev
```

Open http://localhost:5173. The API runs on http://localhost:3000.

## Docker

In `Backend/.env`, use the Compose service name for the database:

```env
MONGODB_URI=mongodb://mongo:27017/resume-ai
```

Then run from the project root:

```bash
docker compose up --build
```

See the known limitations below before relying on the Docker setup.

## API

| Method | Endpoint | Auth | Description |
|---|---|---|---|
| POST | `/api/auth/register` | No | Create an account (`username`, `email`, `password`) |
| POST | `/api/auth/login` | No | Log in (`email`, `password`) |
| GET | `/api/auth/logout` | No | Clear the cookie and blacklist the token |
| GET | `/api/auth/get-me` | Yes | Current user |
| POST | `/api/interview/` | Yes | Generate a report (`multipart/form-data`: `resume`, `jobDescription`, `selfDescription`) |
| GET | `/api/interview/` | Yes | List your reports |
| GET | `/api/interview/report/:interviewId` | Yes | Get one report |
| POST | `/api/interview/resume/pdf/:interviewReportId` | Yes | Download a tailored resume |

## Project structure

```
Backend/
  server.js
  src/
    config/        database connection
    controllers/   request handling
    middlewares/   auth and file upload
    models/        Mongoose schemas
    routes/        API routes
    services/      Gemini and PDF generation
Frontend/
  src/features/
    auth/          login, register, protected routes
    interview/     report generation and viewing
```