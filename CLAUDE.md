# CLAUDE.md

Guidance for Claude Code (claude.ai/code) working in repo.

## Overview

Personal "now page" at sadikkuzu.com/now — single-page Jekyll site on GitHub Pages.

## Structure

- `README.md` — sole content file; GitHub Pages renders as site index
- `_config.yml` — sets theme (`jekyll-theme-dinky`); no other config needed

## Content Updates

All updates go to `README.md`. Top line = last-updated date. Typical changes: activities, current reads, location, music. Commit pattern: `Add <thing>` or `Update <section>`.

## Deployment

Push to `master` → GitHub Pages auto-builds and deploys. No local build needed.