---
name: git-contribution-notes
description: Generate Obsidian markdown notes summarizing a specific author's contributions to a git repository, clustering related commits into narrative "contribution arcs" instead of per-commit changelogs. Use this whenever the user asks to document, summarize, or showcase their (or someone's) work in a repo — including phrases like "list my contributions", "what did I build here", "make notes about my commits", "brag doc", "portfolio from this repo", or "contribution report" — even if they don't mention Obsidian or markdown explicitly.
---

# Git Contribution Notes

Turn a repository's git history into a small set of readable Obsidian notes that
explain what one author contributed — organized by theme, not by commit.

The core failure modes this skill prevents:
1. **Missed commits** from author identity variants (work email vs personal email).
2. **Changelog dumps** — hundreds of one-line commit entries nobody will read.
3. **Mechanics without meaning** — "modified FooAdapter.kt" instead of "rebuilt the
   list rendering to cut jank on low-end devices".

## Inputs

- **Author**: name and/or email of the contributor. If the user says "my", ask or
  infer from `git config user.name` / `user.email` in the repo.
- **Output directory**: always write to `./git-contribution/` at the repo root.
  Create it if it doesn't exist. If notes from a previous run are present,
  overwrite them rather than appending duplicates.

## Workflow

### 1. Resolve author identities

Authors often commit under multiple identities. Always start with:

```bash
git log --format='%an <%ae>' | sort | uniq -c | sort -rn
```

Match the target author against this list (case-insensitive, partial matches,
plausible email variants). Confirm ambiguous matches with the user. Build a
`--author` regex covering all confirmed identities.

### 2. Extract the commit dataset

```bash
git log --author='<pattern>' --date=short \
  --pretty=format:'%h|%ad|%s' --numstat
```

Capture per commit: hash, date, subject, files touched, lines added/removed.
For large histories, write this to a temp file and analyze it with a script
rather than eyeballing raw output.

### 3. Cluster into contribution arcs

Group commits along two axes simultaneously:
- **Theme**: same feature, module, directory, or ticket prefix.
- **Time**: commits on the same area within a contiguous period belong to one arc;
  the same area revisited months later is a separate arc.

Heuristics that work well:
- Directory/module overlap in `--numstat` output is the strongest clustering signal.
- Conventional-commit prefixes (`feat:`, `fix:`, `refactor:`) and ticket IDs
  (`JIRA-123`) are reliable grouping keys.
- Target **5–15 arcs total**. Merge trivial work (typo fixes, dependency bumps,
  formatting) into one "Maintenance & housekeeping" arc rather than letting it
  fragment.

### 4. Understand each arc before writing

For each arc, don't summarize from commit subjects alone — subjects lie or
underspecify. Sample the actual changes:

```bash
git show --stat <representative-hash>
git show <hash> -- <key-file>   # when a diff is needed to understand intent
```

Answer for each arc: what problem did this solve, what was the approach, and
what's the visible impact on the product or codebase?

### 5. Write the notes

Write to `./git-contribution/` using Obsidian conventions.

**Index note** — `00 - Overview.md`:

```markdown
---
repo: <repo-name>
author: <author>
date-range: <first commit> to <last commit>
tags: [contribution-notes]
---

# Contributions to <repo-name>

<One paragraph: the author's overall role and footprint in this repo.>

## Timeline

- [[2025-03 - Checkout Refactor]] — Mar 2025
- [[2025-05 - Payment Gateway Integration]] — May–Jun 2025
...
```

**One note per arc** — named `YYYY-MM - Short Title.md` (use the arc's start month):

```markdown
---
date-start: YYYY-MM-DD
date-end: YYYY-MM-DD
tags: [feature|refactor|fix|infra|maintenance]
commits: <count>
---

# <Short Title>

<2–4 paragraphs of narrative: the problem, the approach, the outcome. Write for
a reader who knows software but not this codebase. Explain impact, not mechanics.>

## Key areas
- `path/to/module` — <one line on what changed there>

## Reference commits
- `abc1234` — <subject> (representative only, max 5)
```

Link related arcs to each other with `[[wikilinks]]` where the work genuinely
connects (e.g. a refactor arc that enabled a later feature arc).

## Style rules

- Narrative prose in summaries — never bullet-per-commit.
- Impact first: lead with what the work made possible or fixed.
- Keep commit hashes as light references, never as the organizing structure.
- If the author's contribution is small (< ~10 commits), collapse to a single
  note plus the overview rather than forcing multiple arcs.
