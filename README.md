# Git Contribution Skills

Two installable skills for turning git history into contribution artifacts:

- `git-contribution-stats` builds a single self-contained HTML dashboard (double-click to open, no server) with commit counts, changed lines, activity over time, commit types, work rhythm, and module footprint — plus a hardcoded Key Numbers panel at the top for the exact headline figures.
- `git-contribution-notes` builds Obsidian markdown notes that summarize a contributor's work as narrative contribution arcs instead of a commit-by-commit changelog.

## Install

Install both skills from this repository:

```bash
npx skills add fajarnuha/git-contribution --all
```

Install only one skill:

```bash
npx skills add fajarnuha/git-contribution --skill git-contribution-stats --all
npx skills add fajarnuha/git-contribution --skill git-contribution-notes --all
```

You can also list the available skills first:

```bash
npx skills add fajarnuha/git-contribution --list
```

## Usage

After installation, ask your coding agent for the artifact you want while working inside any git repository.

Examples:

```text
Analyze my contribution stats in this repo and create a dashboard.
```

```text
Summarize my contributions in this repo as Obsidian notes.
```

Both skills resolve author identity variants from git history before generating output. They write generated files into `./git-contribution/` in the target repository.

## Skills

### git-contribution-stats

Generates exactly one file:

- `./git-contribution/dashboard.html`

The dashboard is a single self-contained file: all data is embedded inline, so the user can just double-click it to open — no server, no build step, no external files. A hardcoded **Key Numbers** panel at the top surfaces the exact headline totals (commits, insertions, deletions, net LOC, files touched, active days, features delivered, date range) so they're trivially findable, with interactive charts below.

### git-contribution-notes

Generates an Obsidian-friendly contribution note set:

- `./git-contribution/00 - Overview.md`
- one markdown note per contribution arc

The notes focus on what changed, why it mattered, key areas touched, and representative commits.
