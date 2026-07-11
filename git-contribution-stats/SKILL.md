---
name: git-contribution-stats
description: Analyze a specific author's contribution statistics in a git repository (commit counts, lines of code, activity over time, features delivered, module footprint) and produce a single self-contained HTML dashboard that the user can double-click to open - no server, no build step, no external files. Use this whenever the user asks for contribution stats, metrics, a contribution dashboard, "how much did I contribute", commit/LOC counts, activity charts, or any visual/quantitative summary of someone's work in a repo - even if they don't say "HTML" or "dashboard" explicitly.
---

# Git Contribution Stats Dashboard

Extract one author's contribution statistics from git history and render them as
a single self-contained HTML dashboard that opens with a double-click.

**Output contract — exactly one file, always:**
- `./git-contribution/dashboard.html` — a single self-contained page. All data
  is embedded inline; it opens directly via `file://` (double-click) with no
  server, no build step, and no external files or dependencies.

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

Parse with a script (not by eye) into one record per commit. Exclude binary
files (numstat shows `-`) from line counts, and consider excluding obvious
noise (lockfiles, generated code, vendored dirs) — note any exclusions in the
dashboard footer.

**Per-commit record fields (used to build the embedded dataset and the charts):**

- `hash`, `date` (YYYY-MM-DD), `weekday`, `hour`, `subject`
- `type`: derived from conventional-commit prefix (`feat`, `fix`, `refactor`,
  `docs`, `test`, `chore`); infer from the subject when no prefix exists
  ("add"/"implement" → feat, "fix"/"resolve" → fix, etc.); fall back to `other`.
- `files_changed`, `insertions`, `deletions`
- `top_dir`: the directory receiving the most changed lines in that commit
  (first 1–2 path segments).

### 3. Build the single-file dashboard

One HTML file, dependency-free: inline CSS, inline vanilla JS, charts rendered
as inline SVG (no CDN scripts — the file must work fully offline via `file://`).

**Data embedding (this is what makes it double-click-openable):** embed the
per-commit dataset directly in the file — never `fetch()` an external CSV, since
browsers block local fetches under `file://`. Put the raw rows in a
`<script type="application/json" id="commits">…</script>` block (or an inline JS
array), and read them synchronously on load:

```js
const rows = JSON.parse(document.getElementById('commits').textContent);
```

**Key Numbers block (required, top of page, hardcoded):** the very first section
below the header is a prominent, easy-to-scan panel of the headline totals with
their exact values written directly into the markup as clearly-labeled values —
so the user can double-click the file and immediately read the precise numbers
without hovering a chart or opening a data file. Compute these while generating
the file and write them in as literal, labeled values, for example:

```html
<section id="key-numbers">
  <div class="kn"><span class="kn-label">Total commits</span><span class="kn-value">4,278</span></div>
  <div class="kn"><span class="kn-label">Insertions (+)</span><span class="kn-value">312,905</span></div>
  <div class="kn"><span class="kn-label">Deletions (−)</span><span class="kn-value">148,220</span></div>
  <div class="kn"><span class="kn-label">Net LOC</span><span class="kn-value">164,685</span></div>
  <div class="kn"><span class="kn-label">Files touched</span><span class="kn-value">9,140</span></div>
  <div class="kn"><span class="kn-label">Active days</span><span class="kn-value">612</span></div>
  <div class="kn"><span class="kn-label">Features delivered</span><span class="kn-value">1,004</span></div>
  <div class="kn"><span class="kn-label">Date range</span><span class="kn-value">2019-04-02 → 2025-06-30</span></div>
</section>
```

Keep the embedded per-commit dataset as the source for the charts below, but the
Key Numbers panel is intentionally hardcoded at generation time so the exact
headline figures are trivially findable. Numbers formatted with thousands
separators.

**Required sections (in order):**
1. **Header** — repo name, author, date range covered.
2. **Key Numbers** — the hardcoded headline panel described above: total commits,
   total insertions, total deletions, net LOC, files touched, active days,
   features delivered (count of `feat` commits), date range.
3. **Activity over time** — commits per month as a bar or line chart.
4. **LOC over time** — monthly insertions vs deletions.
5. **Work rhythm** — weekday × hour heatmap built from `weekday`/`hour`.
6. **Commit type breakdown** — share of feat/fix/refactor/etc. (donut or bars).
7. **Module footprint** — top 8–10 `top_dir` values by changed lines.
8. **Footer** — generation date, identity variants matched, exclusions applied.

**Design:** clean and restrained — one accent color, neutral grays, generous
whitespace, system font stack, cards on a light background. Make the Key Numbers
panel visually distinct (large values, grid of cards). Every chart needs axis
labels and hover tooltips (`<title>` elements inside SVG shapes are sufficient).

### 4. Verify before finishing

- Confirm the embedded record count equals the commit count from
  `git rev-list --count`.
- Confirm the hardcoded Key Numbers match what the embedded dataset aggregates
  to (they must not drift — recompute both from the same parsed data).
- Spot-check one month's commit total in the chart against
  `git log --author=... --since/--until --oneline | wc -l`.
- Open-check by double-clicking `dashboard.html` (or opening the `file://` path):
  it must render fully with no console errors and no network requests. Tell the
  user they can just double-click the file — no server needed.

## Notes

- LOC is a footprint measure, not a merit score — a 3-line fix can matter more
  than a 3,000-line one. Keep dashboard copy neutral (say "changed lines", not
  "productivity").
- For merge-heavy histories, add `--no-merges` to avoid double counting unless
  the user wants merges included.
- If the repo is huge (>10k matching commits), still embed every record — the
  inline dataset and aggregation JS handle it fine; just avoid rendering
  per-commit DOM elements. The file may get large but stays a single document.
