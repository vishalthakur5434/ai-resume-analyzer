# AI Resume Analyzer (MERN)

An advanced full-stack resume analyzer with JWT authentication, PDF upload, ATS-style scoring, job-description matching, AI suggestions, and saved analysis history.

## Requirements
- Node.js 20+
- MongoDB Community Server locally OR a MongoDB Atlas connection string
- OpenAI API key (optional; deterministic fallback analysis works without it)

## Setup
1. Install Node.js LTS and MongoDB, or create a MongoDB Atlas database.
2. Copy `server/.env.example` to `server/.env` and configure values.
3. From this project root run:
   ```bash
   npm run install:all
   npm run dev
   ```
4. Open http://localhost:5173

Backend: http://localhost:5000/api/health

## Environment
`MONGO_URI` is your MongoDB connection string. For local MongoDB use:
`mongodb://127.0.0.1:27017/ai_resume_analyzer`

Set a long random `JWT_SECRET`. Add `OPENAI_API_KEY` to enable AI analysis. The app uses the OpenAI Chat Completions API with `gpt-4o-mini` by default. Never put the API key in the React client.

## API
- `POST /api/auth/register` - create account
- `POST /api/auth/login` - login
- `GET /api/auth/me` - current account (JWT)
- `POST /api/resumes/analyze` - multipart form: `resume` PDF, optional `jobDescription`
- `GET /api/resumes` - current user's saved reports
- `GET /api/resumes/:id` - report details
- `DELETE /api/resumes/:id` - delete report
- `GET /api/health` - health check

All resume endpoints except health and auth register/login require `Authorization: Bearer <token>`.

## Run on Windows / ASUS TUF F16
Open the project folder in VS Code. In the integrated terminal run the commands above. If PowerShell blocks npm scripts, use Command Prompt terminal or run:
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`
only if you understand and want to change that PowerShell setting.

## Production
Build frontend with `npm run build`. Serve `client/dist` using a static host and deploy the Express server separately. Configure `CLIENT_URL`, `MONGO_URI`, `JWT_SECRET`, and `OPENAI_API_KEY` in the hosting provider's environment settings. Use HTTPS and a managed database in production.

## Security notes
This starter validates PDF uploads, limits file size, hashes passwords, protects routes with JWT, and scopes report access to the logged-in user. For a public production deployment, add rate limiting, malware scanning, stronger file inspection, email verification, password reset, audit logging, and privacy/retention controls. AI output is advisory and should be reviewed; an ATS score is an estimate, not a guarantee of hiring success.
