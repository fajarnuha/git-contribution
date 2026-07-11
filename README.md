# Git Contribution Skills

Two installable skills for turning git history into contribution artifacts:

- `git-contribution-notes` builds Obsidian markdown notes that summarize a contributor's work as narrative contribution arcs instead of a commit-by-commit changelog.
- `git-contribution-stats` builds a single self-contained HTML dashboard (double-click to open, no server) with commit counts, changed lines, activity over time, commit types, work rhythm, and module footprint — plus a hardcoded Key Numbers panel at the top for the exact headline figures.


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

## Usage

After installation, ask your coding agent for the artifact you want while working inside any git repository. A single sentence is usually enough.

Examples:

```text
$git-contribution-notes list down all my contributions so far
```

```text
$git-contribution-notes find my contributions related to tech debts only
```

If your agent supports invoking skills by name, call them explicitly will also work:

```text
$git-contribution-stats
```

(The `$name` syntax varies by agent — use whatever explicit-invocation form your tool provides.)

A few things to expect:

- Both skills resolve author identity variants from git history first, and may ask you to confirm which names/emails are yours before generating output — check that prompt, since an unconfirmed match can silently pick the wrong author.
- They write generated files into `./git-contribution/` inside the target repository (a git working tree), so expect new files there.
- For `git-contribution-notes`, giving a hint of scope (a time range, specific areas, or level of detail) produces noticeably better narrative results than a bare request.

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
