---
name: git-contribution-notes
description: Generate Obsidian markdown notes summarizing a specific author's contributions to a git repository, clustering related commits into narrative "contribution arcs" and breaking each arc into the concrete tasks that were actually shipped — grounded in real diffs, not just commit subjects. Use this whenever the user asks to document, summarize, or showcase their (or someone's) work in a repo — including phrases like "list my contributions", "what did I build here", "make notes about my commits", "brag doc", "portfolio from this repo", or "contribution report" — even if they don't mention Obsidian or markdown explicitly.
---

# Git Contribution Notes

Turn a repository's git history into a small set of readable Obsidian notes that
explain what one author contributed — organized by theme, and within each theme,
by the concrete tasks that actually shipped.

The core failure modes this skill prevents:
1. **Missed commits** from author identity variants (work email vs personal email).
2. **Changelog dumps** — hundreds of one-line commit entries nobody will read.
3. **Mechanics without meaning** — "modified FooAdapter.kt" instead of "rebuilt the
   list rendering to cut jank on low-end devices".
4. **Vague arcs** — a 400-commit "Attribution Platform" note that says the work
   happened but never says *what* was built. The reader should finish an arc
   knowing the specific things that got done, not just the theme.

## Audience

The notes are read by **PMs and engineers who did not work on this code**. That
sets the altitude:

- **Business / product work** (a new checkout flow, an address book, a promo
  widget) → describe it as a *product outcome*: what can a user now do, or what
  got faster/safer for them. Avoid class names and framework jargon.
- **Technical / platform work** (a refactor, a module split, a dependency
  migration, build changes) → describe the *engineering outcome* in plain terms:
  what became easier, safer, or faster to build on. Name the technical thing when
  it *is* the point (e.g. "moved image loading to Fresco"), but explain why it
  mattered.
- When in doubt, write the sentence a teammate would say in standup, not the one
  they'd write in a code comment.

The directory a change lives in is a strong altitude signal: `features/...`
usually means a user-facing product surface; `libraries/`, `buildSrc`, build
config, and dependency files usually mean technical/platform work.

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

### 4. Break each arc into tasks, then read diffs to understand them

This is the step that makes the notes valuable. An arc is a theme; a **task** is a
concrete piece of work inside it that a reader would recognize as "a thing that
got done" — a feature that shipped, a problem that got fixed, a system that got
built or restructured. Aim for **3–8 tasks per arc**, regardless of commit count.
A 500-commit arc still resolves to a handful of real deliverables; the commits are
the how, the tasks are the what.

**Find the tasks by sub-clustering the arc**, then confirm each one against the
actual diff — commit subjects underspecify and sometimes mislead:

1. Sub-cluster the arc's commits by shared directory/module and by sub-theme in
   the subjects. Each sub-cluster is a candidate task.
2. For each candidate task, pick the 1–3 most representative commits (usually the
   largest by lines changed, or the one whose subject names the feature) and look
   at what actually changed:

   ```bash
   git show --stat <hash>              # scope: which files/areas, how big
   git show <hash> -- <key-file>       # intent: what the change actually does
   git show <hash> | head -200         # quick read when unsure where to look
   ```

   You do **not** need to read every commit. Read enough diffs per task to answer:
   *what problem did this solve, and what does it let a user or a developer do now?*
   New files and large additions signal "something was built"; edits spread across
   many call sites signal "an existing thing was migrated or refactored"; deletions
   signal cleanup or removal.
3. Name each task in the reader's language (see **Audience**). Prefer outcome
   phrasing — "Added a saved-address book to checkout" — over mechanism phrasing —
   "Introduced AddressRepository".

Budget the diff reading: a few well-chosen `git show` calls per task is plenty.
The goal is confident, specific claims — not exhaustive review.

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

<1–3 paragraphs of narrative: the problem this arc addressed, the overall
approach, and the visible impact. Written for someone who knows software but not
this codebase. Impact first, mechanics last.>

## What was done

<The concrete tasks inside this arc. 3–8 items. Each is a short bold outcome
followed by 1–2 plain sentences on what it did and why it mattered. Tag each with
its altitude so a PM can skim past the technical ones.>

- **[Product] Saved-address book at checkout** — Shoppers can store and reuse
  delivery addresses instead of retyping them, cutting drop-off on the address
  step. `abc1234`
- **[Product] Cash-on-delivery option** — Added COD as a payment path in the
  checkout flow, with eligibility handled per shipping option. `def5678`
- **[Technical] Split logistics out of the checkout module** — Moved dropoff and
  shipping logic into their own module so checkout builds faster and teams can
  change shipping without touching the payment flow. `9abcdef`

## Key areas
- `path/to/module` — <one line on what changed there>

## Reference commits
- `abc1234` — <subject> (representative only, max 5)
```

Link related arcs to each other with `[[wikilinks]]` where the work genuinely
connects (e.g. a refactor arc that enabled a later feature arc).

## Style rules

- Narrative prose in the summary; a scannable task list in **What was done**.
  Never a bullet-per-commit anywhere.
- Every task is grounded in a diff you actually looked at — no guessing from
  subjects alone. Attach the representative commit hash(es) to each task so
  claims are traceable.
- Impact first: lead with what the work made possible or fixed, not the files.
- Match altitude to the work: product outcomes for product work, plain
  engineering outcomes for technical work. Don't inflate a dependency bump into a
  product win, and don't bury a shipped feature under class names.
- Keep commit hashes as light references, never as the organizing structure.
- If the author's contribution is small (< ~10 commits), collapse to a single
  note plus the overview, and let **What was done** carry most of the detail.
