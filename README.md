# SecOpsFlow

A DevSecOps dashboard that collects the results of GitHub Actions security scans in one place, with an AI explanation for each vulnerability.

<!-- Add three screenshots here: the dashboard, a scan, and a vulnerability with its AI analysis -->

## Why

Each security tool in a CI/CD pipeline writes its own report in its own format. SecOpsFlow turns them into one list that you can search, filter and follow until each problem is fixed.

## Features

- Start a scan automatically when a pull request is opened or updated, or manually from the interface
- Collect results from Semgrep, Composer Audit, npm audit, OWASP ZAP and other tools
- Follow each vulnerability: severity, file, CVE, recommended fix and status
- Ask an AI model (Gemini or Claude) to analyse a vulnerability
- See trends, open problems by severity and recent scans on a dashboard

## How it works

1. A pull request triggers a webhook from a GitHub App.
2. The backend checks the webhook signature, creates a scan and starts the GitHub Actions workflow.
3. The workflow runs the security tools and uploads their results.
4. The backend downloads the results, converts them to one format and saves them.
5. The dashboard shows the scan and its vulnerabilities.

## Tech stack

| Part | Technologies |
|---|---|
| Frontend | Next.js 15, React 19, TypeScript, Tailwind CSS, Recharts |
| Backend | Python, FastAPI, SQLAlchemy, Pydantic |
| Database | SQLite or MySQL |
| Integrations | GitHub App, GitHub OAuth, GitHub Actions, Gemini API, Claude API |

## Security

- Passwords are hashed with bcrypt
- The session token is kept in an HTTP-only cookie
- Webhook signatures are verified with HMAC SHA-256
- Secrets are read from `.env` files, which are not in the repository

