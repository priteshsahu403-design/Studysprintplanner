# StudySprint: Smart Study Planner

IAIB 2026 · BUILD – Education

A browser-based study planner that turns daily study logs into clear feedback. Log sessions, spot weak or neglected subjects, and track progress toward a weekly study-hours goal. No login, no server. Data is saved in the browser (localStorage).

**Live app:** _add your link here_

## Features

| # | Required feature | What it does |
|---|---|---|
| F1 | Add an entry | Form with Date, Subject, Minutes, Confidence (1–5). Rejects blanks, zero or negative minutes, decimals, over 1440 minutes, invalid dates and future dates. |
| F2 | Saved history | All sessions listed newest first. Persisted in localStorage, so they survive refresh. |
| F3 | Edit and delete | Edit any session in the form, or delete it with an inline confirmation. Dashboard, charts, progress and alerts update at once. |
| F4 | Filter / search | Filter by subject and date range, plus a search box (subject or topic). |
| F5 | Goal and dashboard | Weekly hours goal, hours in the last 7 days, bar chart of study time per subject (all time or last 7 days), 7-day daily chart, weakest subject (lowest average confidence) and a progress bar. |
| F6 | Smart alerts | "You haven’t studied Science for 3 days. Time to revise it!" and "You’re 7 hours short of this week’s target." Both change as data changes. Extra alerts: low confidence, no study today. |

**"This week"** means the last 7 days, including today and the 6 days before.

**Usability:** one-tap subject, minutes and confidence chips; alert buttons that jump straight to logging that subject; undo after delete; goal presets; a floating "+" button on phones; welcome screen with sample data; CSV export.

**More features:** subject overview cards (confidence, last studied, "Needs revision" tag, Study now button), 28-day activity heatmap, achievement badges, history sorting, focus timer with 15/25/45 minute options that logs a session in one tap, JSON backup and restore, and keyboard shortcuts (N = new session, / = search).

**Bonus:** exam countdown, focus timer (25 min, prefills the form when done), study streak, a rule-based study coach (tips computed from your own data, no AI model), and two themes: Cyber · Dark (default) and Retro · Light, switched with the toggle in the header.

## Screenshots

_Add screenshots of the dashboard, the add form, history with filters, and the mobile view._

## Run locally

Open `index.html` in a browser. It is a single static file with no dependencies and no build step.

## Deploy

GitHub Pages: Settings → Pages → deploy from the `main` branch root.

## Tools used

- Claude (Anthropic): AI assistant used to generate and refine the code
- No third-party libraries or frameworks. Plain HTML, CSS and JavaScript
- Charts are built with HTML and CSS

## Notes

- Sample data is fictional ("Load sample data" button). No personal data is collected.
- No passwords, API keys or secrets are included.
