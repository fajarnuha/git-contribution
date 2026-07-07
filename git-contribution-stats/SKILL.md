---
name: git-contribution-stats
description: Analyze a specific author's contribution statistics in a git repository (commit counts, lines of code, activity over time, features delivered, module footprint) and produce exactly two files - a CSV dataset and a single-file static HTML dashboard that visualizes it. Use this whenever the user asks for contribution stats, metrics, a contribution dashboard, "how much did I contribute", commit/LOC counts, activity charts, or any visual/quantitative summary of someone's work in a repo - even if they don't say "CSV", "HTML", or "dashboard" explicitly.
---

# Git Contribution Stats Dashboard

Extract one author's contribution statistics from git history and render them as
a self-contained HTML dashboard backed by a CSV dataset.

**Output contract — exactly two files, always:**
- `./git-contribution/stats.csv` — one row per commit (the raw dataset)
- `./git-contribution/dashboard.html` — a simple static page that fetches and
  renders `stats.csv` from the same folder; no build step, no dependencies,
  viewed by serving the folder (e.g. `python3 -m http.server`)

## Workflow

### 1. Resolve author identities

Authors commit under multiple identities (work vs personal email). Always run:

```bash
git log --format='%an <%ae>' | sort | uniq -c | sort -rn
```

Match the target author case-insensitively across name/email variants; confirm
ambiguous matches with the user. Build a `--author` regex covering all of them.
If the user says "my", infer from `git config user.name` / `user.email`.

### 2. Extract the per-commit dataset

```bash
git log --author='<pattern>' --date=iso-strict \
  --pretty=format:'COMMIT|%h|%ad|%s' --numstat
```

Parse with a script (not by eye) into one CSV row per commit. Exclude binary
files (numstat shows `-`) from line counts, and consider excluding obvious
noise (lockfiles, generated code, vendored dirs) — note any exclusions in the
dashboard footer.

**CSV schema (fixed — the dashboard depends on these exact columns):**

```csv
hash,date,weekday,hour,subject,type,files_changed,insertions,deletions,top_dir
a1b2c3d,2025-03-14,Fri,15,"feat: add checkout retry",feat,6,240,31,app/checkout
```

- `type`: derived from conventional-commit prefix (`feat`, `fix`, `refactor`,
  `docs`, `test`, `chore`); infer from the subject when no prefix exists
  ("add"/"implement" → feat, "fix"/"resolve" → fix, etc.); fall back to `other`.
- `top_dir`: the directory receiving the most changed lines in that commit
  (first 1–2 path segments).
- Quote fields containing commas; escape embedded quotes per RFC 4180.

### 3. Build the dashboard

One HTML file, dependency-free: inline CSS, inline vanilla JS, charts rendered
as inline SVG (no CDN scripts — the file must work fully offline).

**Data loading:** the HTML fetches the CSV from the same folder:

```js
const rows = parseCsv(await (await fetch('stats.csv')).text());
```

Keep it that simple — no embedded data, no file-input widgets. If the fetch
fails (e.g. the file was opened via `file://`, where browsers block local
fetches), render a friendly full-page message instead of a blank screen:
"Serve this folder to view the dashboard: `python3 -m http.server` in
`./git-contribution/`, then open http://localhost:8000/dashboard.html".
All aggregation happens in JS from the CSV rows — never hardcode computed
numbers into the markup, so regenerating `stats.csv` updates the dashboard
with no HTML changes.

**Required sections:**
1. **Header** — repo name, author, date range covered.
2. **Summary cards** — total commits, total insertions, total deletions, net
   LOC, files touched, active days, features delivered (count of `feat` commits).
3. **Activity over time** — commits per month as a bar or line chart.
4. **LOC over time** — monthly insertions vs deletions.
5. **Work rhythm** — weekday × hour heatmap built from `weekday`/`hour`.
6. **Commit type breakdown** — share of feat/fix/refactor/etc. (donut or bars).
7. **Module footprint** — top 8–10 `top_dir` values by changed lines.
8. **Footer** — generation date, identity variants matched, exclusions applied.

**Design:** clean and restrained — one accent color, neutral grays, generous
whitespace, system font stack, cards on a light background. Numbers formatted
with thousands separators. Every chart needs axis labels and hover tooltips
(`<title>` elements inside SVG shapes are sufficient).

### 4. Verify before finishing

- Confirm the CSV row count equals the commit count from `git rev-list --count`.
- Spot-check one month's commit total in the chart against
  `git log --author=... --since/--until --oneline | wc -l`.
- Open-check the HTML by serving the folder (`python3 -m http.server`) and
  confirming it renders with no console errors; the only network request
  should be `stats.csv`. Tell the user this command when handing over.

## Notes

- LOC is a footprint measure, not a merit score — a 3-line fix can matter more
  than a 3,000-line one. Keep dashboard copy neutral (say "changed lines", not
  "productivity").
- For merge-heavy histories, add `--no-merges` to avoid double counting unless
  the user wants merges included.
- If the repo is huge (>10k matching commits), still emit every row — CSV and
  the aggregation JS handle it fine; just avoid rendering per-commit DOM elements.
