# TeamDesk QA assessment

A frontend assessment app with deterministic synthetic data and mock client-side authentication. No backend, API, real credentials, external fonts, or CDN assets are used. Defects may exist.

## Hosted assessment

Open https://pdp-banyan.github.io/teamdesk-qa-assessment/ to test the app without local installation. Use the same demo credentials below. Read CANDIDATE_BRIEF.md for tasks; automation can target the hosted URL.

## Setup

Prerequisites: Node.js 22.12+ (or Node.js 20.19+) and npm. From this directory:

```sh
npm ci
npm run dev
```

Open http://127.0.0.1:5173/teamdesk-qa-assessment/. Other checks:

```sh
npm run typecheck
npm run build
```

## Access and reset

Email: `qa@example.test`  
Password: `DemoPass123!`

This is a mock login, not secure authentication. The dummy session uses localStorage and survives refresh. Log out clears the session. Reset demo is available on Login and inside the workspace; it removes only this app's storage key and restores the initial state. No user or project editing is provided.

## Expected product behavior

- Login requires both fields. Email comparison trims surrounding whitespace and ignores case. Password comparison is exact, including case and whitespace. Invalid credentials show an inline error. Protected routes redirect unauthenticated visitors to Login.
- Dashboard totals: 12 users, 8 active users, 6 projects, 3 active projects. Only Active projects count as active.
- Users search matches a substring of name OR email, ignores case, and trims surrounding whitespace. Status choices are All, Active, Inactive. When both search and a specific status are set, a user must satisfy BOTH conditions. Searching `peter` with Active selected returns exactly Peter Parker and Peter Quill.
- Filtered users retain their original order and are paginated five per page. Search or status changes return to page 1. Clear filters empties search, selects All, and returns to page 1. The first five users are Peter Parker, Stephen Strange, Wanda Maximoff, Tony Stark, Peter Quill. Pagination shows the count and current page and disables unavailable actions. Empty results show “No users found” without a row range.
- Projects contains six records: three Active, two Paused, one Completed. Filter by status and open project details. Owners exist in Users. The details dialog supports Escape and restores focus when closed.
- Activity shows a fixed list with actors from Users and UTC timestamps.

See CANDIDATE_BRIEF.md for the exercise. Use the blank submission templates and put automation in candidate-tests/.

## Deployment

GitHub Actions builds and deploys only dist/ to GitHub Pages on pushes to main. Repository Settings → Pages must use GitHub Actions as the source. The Vite base path matches the repository name.
