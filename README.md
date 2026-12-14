# simple-run-plan

A small, installable web app that shows a training plan as a dated checklist: a
this-week view, the full plan, progress and weekly distance, plus notes and actual
distance per workout. It renders any plan in the format described in [SCHEMA.md](SCHEMA.md).

**No plan is built in.** On first open the app asks you to load one: paste JSON or choose a
file, or download a template and edit it ([template.json](template.json) is the same example).
The plan and your progress are stored in the browser (localStorage), nothing is sent anywhere,
and it works offline once loaded. "Download progress backup" on the Guide tab saves plan and
progress together so you can restore them on another device.

- Static files only, no build step. Run locally: `python3 -m http.server`, then open http://localhost:8000.
- Deploy: Settings > Pages > deploy from branch `main`, folder `/ (root)`.
- Changing the app? Bump `C` in `sw.js` so installed copies refresh.
