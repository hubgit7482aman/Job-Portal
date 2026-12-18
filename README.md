# Job Portal & Resume Analyzer

A full-stack job portal with a separate Python resume-analysis service. This repository is a fork of [amit012005/Job-Portal](https://github.com/amit012005/Job-Portal); upstream authorship is retained. It is included here as a collaborative/learning project.

## Project overview

- Candidate-facing React interface and job listings.
- Company-side job management and applicant workflows.
- Candidate authentication through Clerk and company-side JWT authentication.
- Resume upload with Cloudinary integration.
- Python/Flask service for PDF resume analysis with Gemini.
- Error monitoring integration through Sentry.

## Architecture

```mermaid
flowchart LR
    UI[React / Vite] --> API[Express API]
    API --> DB[(MongoDB)]
    API --> CLOUD[Cloudinary]
    UI --> AUTH[Clerk]
    UI --> RES[Flask resume analyzer]
    RES --> AI[Gemini API]
```

## Repository layout

| Directory | Role |
| --- | --- |
| client | React web application |
| server | Node.js / Express REST API and MongoDB models |
| resumeAnalyzer | Python / Flask resume analysis service |

## Local development

Install Node.js, npm, Python and access to MongoDB. Configure local environment variables in accordance with the application source for database access, JWT signing, Clerk, Cloudinary, Sentry and Gemini. Use your own credentials; do not commit them.

Run each service in a separate terminal from the repository root:

```bash
cd server
npm install
npm run dev
```

```bash
cd client
npm install
npm run dev
```

```bash
cd resumeAnalyzer
python -m pip install -r requirement.txt
python app.py
```

The resume analyzer uses port 8001. Configure the frontend service URLs to match your local development setup.

## API organization

- `/api/company` — company-side operations.
- `/api/jobs` — job listings and details.
- `/api/users` — candidate-side operations.

## Future improvements

Add integration and authorization tests, standardize configuration examples, and document failure handling for the external resume-analysis service. This is a portfolio/learning project; deployment and test results are not asserted here.
