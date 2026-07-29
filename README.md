# SBO-DO Discrepancy Index & IOTN Calculator

**Live:** https://wan292.github.io/di-calculator/

A single-file, offline-capable calculator for scoring orthodontic case complexity:

- **Discrepancy Index (DI)** — all 10 target disorders of the SBO-DO / ABO DI worksheet
  (overjet, overbite, anterior & lateral open bite, crowding, occlusal relationship,
  lingual & buccal posterior crossbite, cephalometrics, other), with live per-section
  points and the total.
- **IOTN Dental Health Component** — tick the features present; the grade is set by the
  single worst feature (MOCDO), plus the Aesthetic Component (1–10).
- **Case-by-case saving** — cases are stored in the browser (localStorage) with a sidebar
  list, per-case copyable summary for presentations, a copy-all table for Template 1,
  and JSON export/import for backup.

## Privacy

No server, no analytics, no data leaves the browser. Use patient **initials only** —
never names, file numbers, or dates of birth.

## Use

Open https://wan292.github.io/di-calculator/ in any modern browser, or download
`index.html` and open it locally — it works with no network connection.

## Publishing

`.github/workflows/pages.yml` deploys the repo root to GitHub Pages on every push
to `main` (and on demand via **Actions → Deploy to GitHub Pages → Run workflow**).
Any extra `.html` pages added to the repo are published alongside `index.html`.
