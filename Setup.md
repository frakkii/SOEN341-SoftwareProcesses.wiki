# Setup

The full, up-to-date instructions are in the [README](https://github.com/frakkii/SOEN341-SoftwareProcesses#running-the-web-app). This page is the short version.

## What you need

- **Java 17 or newer** (`java -version`). Maven is included (`mvnw`), so you don't need to install it.
- **Git**.
- **Node 20+**, only to run the frontend unit tests and ESLint.

## Run the app

1. Clone the repository:
   ```bash
   git clone git@github.com:frakkii/SOEN341-SoftwareProcesses.git
   cd SOEN341-SoftwareProcesses
   ```
2. Set `SUPABASE_DB_PASSWORD` in the terminal you'll start the app from (the value is in the README, step 2). It lasts until the terminal is closed.
3. Start it from the repository root: `./run.sh` (macOS, Linux, Git Bash), `.\run` (PowerShell) or `run` (Command Prompt). It's ready when the output shows `Started DemoApplication`.
4. Open **http://localhost:8081**, register a job seeker or recruiter account and sign in.

Stop it with **Ctrl+C**, or `./stop.sh` / `.\stop` if it's running somewhere you can't reach.

## AI features

Set `ANTHROPIC_API_KEY` before starting the app to use the real Claude API. Without it, both AI features run in **demo mode**, clearly labeled, at no cost. Never commit a key.

## Run the tests

| What | Command | Notes |
|---|---|---|
| Backend (JUnit) | `./mvnw test` from `src/backend` | Uses an in-memory H2 database; no password needed |
| Frontend (Node) | `node --test src/webapp/tests/` from the root | Logic files in `src/webapp/js/` |
| Static analysis | `mvn compile pmd:check spotbugs:check` from `src/backend`; `npm ci` then `npm run lint` from the root | CI fails on any finding |

## If it won't start

Scroll up above `Process terminated with exit code: 1` for the real error. The common ones (password not set, port 8081 in use, too many Supabase connections, no network) and their fixes are in the README's [If the app won't start](https://github.com/frakkii/SOEN341-SoftwareProcesses#if-the-app-wont-start) table.
