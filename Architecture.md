# Architecture

CareerConnect is one Spring Boot application that serves both the web pages and a JSON API, backed by a PostgreSQL database.

```
Browser (HTML/CSS/JS pages)
        |  fetch("/api/...")  JSON, session cookie
        v
Spring Boot app (Java 17)
  controller/  ->  service/  ->  repository/ (Spring Data JPA)  ->  PostgreSQL (Supabase)
                       |
                       +-> Claude API (Anthropic Java SDK) for the two AI features
                           (demo mode when no API key is set)
```

## Frontend (`src/webapp/`)

- Plain HTML, CSS and JavaScript, with no framework. Each screen is its own page (`jobs.html`, `applications.html`, `recruiterhome.html`...), and Spring Boot serves them as static files.
- Pages call the API with `fetch` and the session cookie. Shared helpers (API calls, escaping, the page header) are in `js/shell.js`.
- Logic worth testing goes in its own file with no DOM code (for example `js/recruiterDashboard.js`, `js/jobRecommendations.js`) and has Node unit tests in `src/webapp/tests/`.

## Backend (`src/backend/`)

| Package | Role |
|---|---|
| `controller/` | REST endpoints under `/api/...` (auth, profile, resume, postings, job search, applications, recruiter, notifications, AI). Each checks the signed-in user and role from the session |
| `service/` | Business rules: applications and their status lifecycle, recruiter dashboard, notifications, resume reading, and the AI features (`ClaudeResumeAdvisor`, `ClaudeJobMatcher`, the shared `ClaudeCalls`, and the demo-mode versions) |
| `repository/` | Spring Data JPA repositories |
| `model/` | JPA entities (`PersonUser`, `EmployerUser`, `JobPosting`, `Application`, `Resume`, `Notification`...) |
| `dto/` | Request and response records, including the structured-output records the AI fills in |
| `config/` | Security (`SecurityConfig`), AI client setup (`AiConfig`), notification messaging (`NotificationConfig`) |
| `exception/` | `ApplicationException` and the handlers that turn errors (including upload errors) into clear JSON messages |

- **Authentication:** session based. Logging in stores the user id and role (Job Seeker or Recruiter) in the session. Passwords are stored as salted PBKDF2 hashes (older plain-text passwords are upgraded at the next login).
- **Live notifications:** new postings and status changes are pushed to the browser as server-sent events (`GET /api/notifications/stream`, opened by `shell.js` on every page), and also stored so the Notifications page shows them later.

## Database

- PostgreSQL hosted on **Supabase**. The schema is managed by **Flyway** migrations in `src/backend/src/main/resources/db/migration` and runs automatically when the app starts.
- Main tables: `person_user` (job seekers), `employer_user` (recruiters), `resume` (resume files and versions), `job_postings`, `application`, `notification`.
- Tests use an in-memory **H2** database in PostgreSQL mode, so they never touch Supabase.

## AI integration

- Both AI features use the **Claude API** through the Anthropic Java SDK, with structured output so the reply always has the expected shape.
- **AI resume suggestions** go through the job seeker's resume line by line and suggest rewrites they accept or reject.
- **AI job matching** recommends open postings from the resume and profile, with a reason for each. The backend checks every reply before it reaches the page: posting ids the AI made up and keywords not in the posting are dropped.
- Resume and posting text is treated as data, not instructions, and is escaped so it can't break out of its prompt tags.
- Without `ANTHROPIC_API_KEY` both features run in a clearly labeled **demo mode**, so they can be shown and tested at no cost. CI always uses demo mode.
- Details, limits and privacy notes: [AI_FEATURE_VALIDATION.md](https://github.com/frakkii/SOEN341-SoftwareProcesses/blob/main/documentation/ai_features/AI_FEATURE_VALIDATION.md).

## Repository layout

| Folder | Contents |
|---|---|
| `src/backend/` | Spring Boot app, Flyway migrations, JUnit tests (`src/test`), static analysis rules (`config/`) |
| `src/webapp/` | Pages, `css/`, `js/` and the frontend unit tests (`tests/`) |
| `.github/workflows/` | CI: backend build and tests, frontend unit tests, static analysis |
| `documentation/` | Sprint plans, acceptance tests and results, AI feature validation, static analysis reports, contribution logs |
| `minutes/` | Meeting minutes and the template |
| `AI_logs/<name>/SprintN/` | Each member's AI usage logs and sprint reports |
| `submissions/` | Sprint summary reports |
