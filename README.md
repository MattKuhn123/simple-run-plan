# simple-run-plan

A small installable web app that shows a training plan as a dated checklist: this week,
the full plan, progress, and a note and actual distance per workout.

No plan is built in. On first open, choose a plan file (format in [SCHEMA.md](SCHEMA.md)) or
download the template and edit it. The plan and your progress stay in the browser's
localStorage and nothing is sent anywhere. It works offline once loaded.

- Static files, no build. Run locally: `python3 -m http.server`, open http://localhost:8000.
- Deploy: Settings > Pages > deploy from `main`, folder `/ (root)`.
- After changing the app, bump `C` in `sw.js` so installed copies refresh.
