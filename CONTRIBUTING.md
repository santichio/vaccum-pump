# Contributing

How to work in this repository. This file is the source of truth for **project process**. Git mechanics — branching, commits, review, versioning, and repository naming — live in the gitflow skill. [AGENTS.md](./AGENTS.md) points here and does not repeat these rules.

## Contents

- [Git conventions](#git-conventions)
- [Workflow](#workflow)
- [Commit patterns](#commit-patterns)
- [Files that must stay updated](#files-that-must-stay-updated)
- [Markdown syntax](#markdown-syntax)
- [Layout](#layout)
- [Versioning and changelog](#versioning-and-changelog)

## Git conventions

Branching, commits, pull requests, versioning, and repository naming follow the gitflow skill. Do not copy those rules into this file.

### What belongs in git

Commit SolidCraft source under `cad/`, design notes under `docs/`, and export files under `exports/` that are part of the design record.

## Workflow

```mermaid
flowchart LR
  idea[Idea] --> gitconv[Git conventions]
  gitconv --> living[Update living files]
  living --> pr[PR ready for review]
  pr --> human[Human approves and merges]
```

1. Follow the gitflow skill for sync, branch, quality gates, commit, push, and PR.
2. Update living files in the same change, including `CHANGELOG.md` under `[Unreleased]`.
3. Stop at "PR ready for review". Do not approve or merge a PR you authored.

## Commit patterns

Commit messages follow the gitflow skill.

### Scopes

Use a scope when the change is limited to one area:

| Scope | Area |
|-------|------|
| `cad` | SolidCraft models |
| `docs` | Design notes and specs |
| `exports` | Manufactured file exports |

## Files that must stay updated

Update these files in the same change that makes them stale. Do not leave the update for a follow-up commit.

| File | Update when |
|------|-------------|
| [CHANGELOG.md](./CHANGELOG.md) | Every notable change. Write the entry under `[Unreleased]`. |
| [README.md](./README.md) | Purpose, layout, or setup changes. |
| [CONTRIBUTING.md](./CONTRIBUTING.md) | Process overlays, living files, related repos, or syntax rules change. Git mechanics live in the gitflow skill. |
| [AGENTS.md](./AGENTS.md) | Only when the pointer to CONTRIBUTING, git conventions, or the short non-negotiables list, must change. |

> [!IMPORTANT]
> A change that is missing its changelog entry is incomplete. Add the entry before you merge.

## Markdown syntax

Every Markdown file in this repository uses [GitHub Flavored Markdown](https://docs.github.com/en/get-started/writing-on-github/getting-started-with-writing-and-formatting-on-github/basic-writing-and-formatting-syntax).

| Rule | Practice |
|------|----------|
| Flavor | GitHub Flavored Markdown only |
| Diagrams | [Mermaid](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams) fenced blocks |
| Callouts | GitHub alerts (`NOTE`, `TIP`, `IMPORTANT`, `WARNING`, `CAUTION`) |
| Code | Fenced blocks with a language tag |
| Tables | Use a table for parallel fields (paths, types, scopes) |
| Links | Relative links to files in this repo; absolute URLs for external standards |

### Callouts

```markdown
> [!NOTE]
> Useful context that is easy to miss while skimming.

> [!TIP]
> Optional advice that makes the work easier.

> [!IMPORTANT]
> Information required to complete the task.

> [!WARNING]
> Urgent information. Act on it to avoid a problem.

> [!CAUTION]
> A risky or destructive outcome.
```

Use `WARNING` and `CAUTION` for privacy and data-loss risks. Use `IMPORTANT` for process gates such as the changelog. Use `TIP` for shortcuts. Use `NOTE` for background.

### Diagrams

Use Mermaid whenever a flow, structure, or relationship is easier to see than to read. Preferred diagrams: `flowchart`, `gitGraph`, `sequenceDiagram`. Keep node labels short. Put the diagram next to the section it explains.

## Layout

```text
.
├── docs/      Design notes, specs, and context
├── cad/       SolidCraft parts and assemblies
└── exports/   STEP, STL, and drawings for manufacture
```

## Versioning and changelog

This project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html) and [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/). Version numbering, tags, and release branches follow the gitflow skill. The table and steps below are how this repository applies that spec.

| Version bump | When |
|--------------|------|
| MAJOR | Breaking rename, removal, or contract change |
| MINOR | New backward-compatible capability |
| PATCH | Fix, clarification, or docs-only correction |

Changelog groups, in this order when present: `Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`, `Security`. Omit empty groups. Write entries for humans. Latest version first. Dates are ISO 8601 (`YYYY-MM-DD`).

On release:

1. Move `[Unreleased]` items into `## [X.Y.Z] - YYYY-MM-DD`.
2. Leave an empty `[Unreleased]` heading at the top.
3. Commit `docs: release X.Y.Z` (or `chore: release X.Y.Z` if the commit is only the version bump).
4. Tag `vX.Y.Z`.
5. Once origin exists, add compare links at the bottom of `CHANGELOG.md`.

> [!NOTE]
> Yanked releases keep their heading and append `[YANKED]`, for example `## [1.2.3] - 2026-11-18 [YANKED]`.
