# Git Contribution Skills

Two installable skills for turning git history into contribution artifacts:

- `git-contribution-stats` builds a per-commit CSV and a self-contained HTML dashboard with commit counts, changed lines, activity over time, commit types, work rhythm, and module footprint.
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

Generates exactly two files:

- `./git-contribution/stats.csv`
- `./git-contribution/dashboard.html`

The dashboard is dependency-free and reads the CSV from the same folder. Serve the output folder to view it:

```bash
cd git-contribution
python3 -m http.server
```

Then open `http://localhost:8000/dashboard.html`.

### git-contribution-notes

Generates an Obsidian-friendly contribution note set:

- `./git-contribution/00 - Overview.md`
- one markdown note per contribution arc

The notes focus on what changed, why it mattered, key areas touched, and representative commits.
