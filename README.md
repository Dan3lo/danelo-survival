# Danelo Survival — Budget Tracker

A single-file, offline-first personal budget tracker. No build step, no
backend, no external JS libraries — `index.html` is the entire app
(HTML + CSS + vanilla JS), including a hand-rolled PDF report generator
and canvas-based charts.

## What's inside

- Projects with 12 renameable monthly sections
- Expenses split into Food, Utilities, Loan, Others — with sub-item
  breakdowns, paid/unpaid checkboxes, and a 12-month loan schedule helper
- Editable base budget + "additional budget" add-ons, with remaining-budget
  calculation (only **paid** items count toward totals/charts)
- Donut + bar charts, a real-time interactive calendar with holidays and
  due dates, a year-end countdown, light/dark mode, multiple gradient
  themes, and several font choices
- A whole-year transportation/fare tracker (road + horizontal day strip)
- A desk pet (your choice of animal) with its own sound and movement style
- A downloadable, designed PDF monthly report (no external PDF library)
- Export/Import as JSON for backups

All data is stored in the browser's `localStorage` — nothing is sent
anywhere.

## Deploying to Vercel

### Option A — Vercel CLI
```bash
npm i -g vercel
cd danelo-survival-vercel
vercel --prod
```

### Option B — Drag and drop
Go to https://vercel.com/new, choose "Deploy" without a Git repo, and
drag this folder (or a zip of it) onto the page.

### Option C — Import from GitHub (recommended for ongoing updates)
1. Push this folder to a new GitHub repository (see below).
2. In Vercel, click **Add New → Project**, import that repository.
3. Framework preset: **Other** (it's a static file, no build command
   needed). Leave the build command empty and the output directory as
   the repo root.
4. Deploy.

## Pushing this repo to GitHub

```bash
cd danelo-survival-vercel
git init
git add .
git commit -m "Initial commit — Danelo Survival budget tracker"
git branch -M main
git remote add origin https://github.com/<your-username>/<your-repo>.git
git push -u origin main
```

(If this folder already has a `.git` directory because you downloaded it
from an assistant session, just update the remote URL above and push.)

## Important: your data won't follow you automatically

`localStorage` is tied to the origin (domain) the page is served from.
Data you entered while running the file locally (`file://...`) will
**not** appear on your new `vercel.app` domain, and vice-versa.

To move your data over:
1. On the old version, click **⬇️ Export** to download a JSON backup.
2. On the new deployed version, click **⬆️ Import** and select that file.

## Why some things only work once deployed (or opened directly)

When this file is viewed inside a sandboxed preview (like an embedded
artifact viewer), browsers block downloads, `mailto:` links, and
`window.print()` for security reasons. Once this is:
- opened directly as a file in a normal browser tab, or
- deployed to Vercel (or any normal web host),

...all of these work normally: JSON export/import, the PDF report
download, and the "open email draft" button in the monthly report modal.
