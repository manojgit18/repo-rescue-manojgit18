# Campus Notice Board

A small HTTP API for reading current campus club notices in one place.

## Prerequisites

- [Node.js](https://nodejs.org/) 18 or later

No external npm packages are required — the app and tests use Node.js built-in modules (`http`, `node:test`, `node:assert`).

## Setup

1. Clone this repository:

   ```bash
   git clone https://github.com/manojgit18/repo-rescue-manojgit18.git
   cd repo-rescue-manojgit18
   ```

2. Create your local environment file from the example template:

   ```bash
   cp .env.example .env
   ```

   On Windows PowerShell:

   ```powershell
   Copy-Item .env.example .env
   ```

   Update `.env` with your local values. Never commit `.env` — it is ignored by Git.

### Environment Variables

| Variable | Description | Default / Placeholder |
| --- | --- | --- |
| `PORT` | Port the HTTP server listens on | `3000` |
| `ADMIN_API_KEY` | Placeholder API key for admin access | `your_admin_api_key_here` |
| `DB_PASSWORD` | Placeholder database password | `your_db_password_here` |

## Run the App

Start the server using the `start` script in `package.json` (`node src/server.js`):

```bash
npm start
```

The server listens on `http://localhost:3000` (or the value of the `PORT` environment variable).

### API Endpoints

| Method | Path | Response |
| --- | --- | --- |
| `GET` | `/health` | `200 OK` — `{ "status": "ok" }` |
| `GET` | `/notices` | `200 OK` — JSON list of current club notices |

## Run the Tests

Run the test suite using the `test` script in `package.json` (`node --test tests/*.test.js`):

```bash
npm test
```

## Project Structure

```text
.
├── .github/
│   └── pull_request_template.md  # PR template with required review sections
├── docs/
│   ├── PRD.md                 # Product requirements (sample)
│   └── PROBLEM_STATEMENT.md   # Problem statement (sample)
├── src/
│   └── server.js              # HTTP server and route handler
├── tests/
│   └── notices.test.js        # Automated tests using node:test
├── .env.example               # Template for local environment variables
├── .gitignore                 # Ignores secrets, logs, and local artifacts
├── package.json               # Project metadata and npm scripts
└── README.md                  # Setup, run, and test instructions
```

## License

MIT
