---
name: verify
description: Prove that a change to this repo works, before you say it is done or open a pull request. Works from a fresh clone, such as a Claude Code cloud session.
---

# Verify a change

## 1. Install

```bash
npm ci
```

## 2. Run the checks

```bash
npm run lint && npm run typecheck
npm test
npm run check:questions
npm run build && npm run check:dist
```

## Run it and look

```bash
npm start   # serves the build; health check at /health
```

For a change players can see, also run `npm run e2e` (Playwright) for the screens you touched.

## Rules

- Never use production keys, databases or phone numbers here. If a check needs one, say that you skipped it.
- If a check fails, find out whether it also fails on `main`, and say so.
- Report which commands you ran and what they printed. A push to `main` goes live on Railway, so open a pull request instead.
