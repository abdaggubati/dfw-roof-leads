# DFW Roof Leads

A one-page web app that maps recent hail across Dallas–Fort Worth and ranks homes as roofing leads.

## What it does
- Pulls National Weather Service hail reports (Fort Worth office) from the Iowa Environmental Mesonet, live, for the last 30 days to 2 years.
- Shows each report on a map, sized and colored by hail size, and lists the hardest-hit cities.
- Lets you add homes by address, by clicking the map, or by importing a CSV (for example, an appraisal district export with year built).
- Scores each home 0–100: biggest hail within your chosen radius, number of storms, and roof age.
- Tracks status and notes per lead and exports everything to CSV.

Leads are stored in your browser only. Export regularly to back them up.

## Deploy on GitHub Pages
1. Create a new public repository on github.com (for example `dfw-roof-leads`).
2. Upload `index.html` and `README.md` (Add file → Upload files → Commit).
3. Settings → Pages → Source: "Deploy from a branch" → Branch: `main`, folder `/ (root)` → Save.
4. After a minute the site is live at `https://<your-username>.github.io/dfw-roof-leads/`.

## Notes
- Hail reports show where hail was observed, not confirmed roof damage. Inspect before quoting.
- Address lookup uses OpenStreetMap Nominatim (about one lookup per second), so large CSV imports take a while; include `lat` and `lon` columns to skip lookups.
- Many DFW cities require a solicitor permit for door-to-door sales.
