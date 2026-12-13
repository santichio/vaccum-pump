# Agent instructions

This repository is a **parametric SolidCraft CAD project for a vacuum pump**.

Follow [CONTRIBUTING.md](./CONTRIBUTING.md) for every change. That file is the source of truth for project process. Git conventions live in the gitflow skill. Do not copy those rules into this file.

## Non-negotiables

- Record every notable change in [CHANGELOG.md](./CHANGELOG.md) under `[Unreleased]`, using [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
- Follow the gitflow skill for branching, commits, review, and releases.
- Write Markdown in GitHub Flavored Markdown. Use Mermaid for diagrams. Use GitHub alerts for callouts.
- Keep SolidCraft source in `cad/`. Put STEP, STL, and drawings in `exports/`.
- Update the living files listed in [CONTRIBUTING.md](./CONTRIBUTING.md#files-that-must-stay-updated) in the same change that makes them stale.
- Use SolidCraft for CAD. Units are millimetres and degrees. Z is up.
