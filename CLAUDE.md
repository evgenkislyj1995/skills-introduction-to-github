# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

This is a generated instance of GitHub's ["Introduction to GitHub" Skills course](https://github.com/skills/introduction-to-github) — an interactive, self-paced exercise, not an application. There is no source code to build, lint, or test. The repo's content is the exercise itself: a learner works through creating a branch, committing a file, opening a pull request, and merging it, with progress tracked via comments on GitHub Issue #1.

## Structure

- `README.md` — the exercise landing page with a link to the tracking issue.
- `.github/workflows/0-start-exercise.yml` … `4-merge-your-pull-request.yml` — GitHub Actions that watch for the learner's next action (branch creation, commit, PR, merge), post the corresponding step's instructions as an issue comment, and enable the next workflow in sequence. Each workflow is gated on the previous one via `gh workflow enable`.
- `.github/steps/1-*.md` … `4-*.md` and `x-review.md` — the markdown lesson content posted into the issue at each step, sourced from the shared `skills/exercise-toolkit` repo.
- `.github/images/` — screenshots referenced by the step markdown.

## Working in this repo

Because this repo's purpose is the scripted exercise flow itself, treat the `.github/workflows/*.yml` and `.github/steps/*.md` files as the actual content of the project — changes here alter what the learner is instructed to do and how progress is detected, not application behavior. There's no build/test/lint tooling to run; validate changes by reading the workflow trigger conditions and step content directly.
