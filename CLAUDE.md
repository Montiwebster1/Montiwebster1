# CLAUDE.md

This file provides guidance to AI assistants (including Claude) when working with this repository.

## Repository Overview

**Repository**: Montiwebster1/Montiwebster1
**Status**: Newly initialized repository

This repository is in its initial state. As the project develops, this file should be updated to reflect the codebase structure, conventions, and workflows.

## Project Structure

```
Montiwebster1/
├── CLAUDE.md                          # AI assistant guidance (this file)
├── scripts/
│   └── extract_subtitles.sh           # yt-dlp wrapper: pull subtitles for a YouTube URL
└── .git/                              # Git configuration
```

### Scripts

- **`scripts/extract_subtitles.sh <youtube-url> [output-dir] [sub-langs]`** — Wraps
  `yt-dlp` to download manual + auto-generated subtitles (VTT) for a video without
  downloading the video itself. Requires `yt-dlp` on PATH (`pip install -U yt-dlp`).
  Serves Wise AI Partners automation work (e.g. pulling transcripts for content/AI
  pipelines).

## Development Guidelines

### Getting Started

1. Clone the repository
2. Set up your development environment based on the chosen tech stack
3. Update this CLAUDE.md as project structure evolves

### Git Workflow

- Use descriptive commit messages
- Keep commits focused and atomic
- Push changes to feature branches, not directly to main

### Goal Alignment & Safeguards

Before starting any new project or building any automation in or from this repository, confirm it clearly serves one of Monti's broader goals — DBR engineering business goals, Wise AI Partners (automation/AI) goals, Sagemont Congregation service goals, or another personal goal he's stated — and check that it doesn't conflict with or work against the others (e.g. an automation that saves time on one front but creates risk or extra burden on another). If the linkage isn't clear, ask before building.

### Front-End Design Standards

For any website, landing page, dashboard, or UI work in this repository, apply both of these:

1. The `frontend-design:frontend-design` skill (built in). Plan first: 4-6 named hex colors, type roles, a layout sketch. Review the plan against the brief before writing code.
2. The Taste Skill 2.6 rules (source: github.com/Leonxlnx/taste-skill, `skills/taste-skill/SKILL.md`). Applied by hand. Its Stop hook and helper scripts are NOT installed.

Taste rules to follow:
- Respect the brief, language, brand, stack, and accessibility. Keep edits scoped.
- Opening: the offer and next step are clear in 3 seconds. One subject or type idea dominates. One short paragraph at most.
- Use plain language. Never invent claims, features, terms, or success states. Label samples and proposals.
- Full sites: at least 8 distinct sections unless told otherwise. Each section answers one new question with evidence. Change scale midway.
- Skip: decorative rules, routine arrows, 01/02 numbering, eyebrow labels, uppercase mono labels, card trios, badges, glow, accent italics, preset purple, neon, repeated giant names.
- Serif only when the supplied identity or the request calls for it. Take color from the material or light, not presets.
- Use original or licensed assets and credit them. One-color icons.
- Interaction: start with a working example. Keep native scroll, keys, and touch. Reduced motion goes straight to the result.
- Check at desktop and phone sizes before calling it done (Playwright and Chromium are available in cloud sessions). Report what passed and what was not checked.

### Updating This File

As the project grows, update this CLAUDE.md with:

- **Build commands**: How to build, test, lint, and run the project
- **Architecture**: Key directories, modules, and their responsibilities
- **Dependencies**: Core libraries and frameworks used
- **Testing**: How to run tests, testing conventions, and coverage requirements
- **Code style**: Formatting rules, linting configuration, and naming conventions
- **Common patterns**: Architectural patterns and idioms used in the codebase
