# Features

Each feature comes from a user story issue, split into frontend, backend, database and testing tasks (sub-issues), with at least one acceptance test. Issues are grouped by sprint in the [milestones](https://github.com/frakkii/SOEN341-SoftwareProcesses/milestones?state=all).

## For job seekers

| Feature | What it does | Story | Sprint |
|---|---|---|---|
| Account and login | Register as a job seeker or recruiter, log in and out; passwords stored as salted hashes | #1, #139 | 1, 2 (hashing in 4) |
| Profile | Headline, location, about and skills, with validation | #69 | 2 |
| Resume upload and versions | Upload a PDF or DOCX resume, replace it, keep earlier versions and make one current again | #2, #32 | 2 (restore in 4) |
| Job search | Search and filter open postings by keyword, location, category and job type; job details page | #3 | 2 |
| Apply | Apply with the current resume, with a confirmation; can't apply twice or to closed postings | #4 | 2 |
| Application tracker | Every application with its status (Applied, Under Review, Interview, Offered, Rejected), with search, filter and sort | #5 | 2, 3 |
| Application analytics | Applications by status and submitted over time | #33 | 3 |
| Notifications | Status changes, interviews, new postings (live) and deadline reminders, with an unread badge | #6 | 3, 4 |
| **AI resume suggestions** | The AI goes through the resume line by line and suggests rewrites to accept or reject; download the improved resume and a report, or save it as a new version | #10 | 3 |
| **AI job matching** | "Recommended for you" on Postings: up to 5 open postings that fit the resume and profile, each with a reason and shared keywords | #215 | 4 |

## For recruiters

| Feature | What it does | Story | Sprint |
|---|---|---|---|
| Job postings | Create, edit, close, archive and restore postings | #8 | 2, 3 |
| Applicants | Applicants per posting with status, date and search filters; open their resume; move them through the stages | #9 | 2, 3 |
| Recruiter dashboard | Open and closing-soon jobs, applicant counts, pipeline by stage and recent activity | #191 | 4 |
| Recruiter profile | Edit name, company and location | (PR #213) | 4 |

## In progress or not built

| Feature | Story | Status |
|---|---|---|
| Notification category preferences and application stage durations | #206, #207 | In review (PR #208) |
| Sort postings by newest or deadline | #190 | Not built |
| Cover letter with an application | #189 | Not built |
| Withdraw an application | #34 | Backlog |
| Saved jobs and favourites | #7 | Backlog |
| Password reset by email | #31 | Backlog |
| Messaging | #30 | Backlog |

## AI features

Both use the Claude API, check the AI's reply before showing it, show a notice that the output is AI-generated, and run in a labeled demo mode without an API key. How each one was validated (inputs, prompt, checks, edge cases, failure handling, privacy) is in [AI_FEATURE_VALIDATION.md](https://github.com/frakkii/SOEN341-SoftwareProcesses/blob/main/documentation/ai_features/AI_FEATURE_VALIDATION.md).
