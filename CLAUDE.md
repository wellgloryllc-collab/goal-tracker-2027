# 2027 Goal Tracker — Claude Code handoff

## What this is
A single self-contained HTML goal tracker (`index.html`) for Mark's 2027 goals, hosted on GitHub Pages and synced between phone and laptop through a private GitHub repo.

- **App repo (public):** `wellgloryllc-collab/goal-tracker-2027`. Holds ONLY the blank app: `index.html`, `manifest.json`, `icon-180.png`, `icon-512.png`, this file.
- **Data repo (private):** `wellgloryllc-collab/goal-tracker-2027-data`. The app writes `progress.json` there. Never copy progress data into the public repo.

## Rules
- Do not change goals, wording of goals, book order, or UX. Strategy decisions happen in the Claude chat, not here.
- Never commit tokens, `progress.json`, or any personal/financial data to the public repo.
- One micro-task per session. Commit before every change:
  ```
  git add .
  git commit -m "pre-claude change"
  ```
- Preserve existing behavior unless the task says otherwise.

## How sync works (already built, in index.html)
- Each device stores state in `localStorage` key `goal-tracker-2027-v2`.
- "Sync" settings (tap the status pill in the header) take: account, private repo, fine-grained token. Token is stored in `localStorage` key `goal-tracker-2027-github` on that device only. It is never exported or written to `progress.json`.
- Sync uses the GitHub Contents API: GET `/repos/{owner}/{repo}/contents/progress.json`, PUT with `sha`. Newest `updatedAt` wins (last-writer-wins). Edits push ~2.5 s after the last change; the app pulls on load, on window focus, and on visibility change. Layout choice and selected week stay per-device.
- If a remote update arrives while a text field is focused, it is applied when the field loses focus (so typing is not clobbered).

## Verified so far (headless Chrome, mocked GitHub API)
- All 8 tabs, every control, reload persistence, export/import (including the old ChatGPT v1 backup format), phone and laptop layouts at 390px and 1280px: 49/49 passing.
- Sync: bad-token message, first connect creates `progress.json`, auto-push of edits, phone pulls laptop data, token excluded from file and exports, disconnect: 14/15 passing.
- One check not yet confirmed: "laptop picks up a change made on the phone." Likely a test-timing issue (the laptop had a text field focused, so the update was deferred until blur, and the check ran before the 50 ms apply). Verify in Task 3.

## Micro-tasks (run one per Claude Code session)

### Task 1: Push the app to the public repo
In `C:\Users\mwbcr\OneDrive\Desktop\goal-tracker-2027`:
```
git init
git branch -M main
git remote add origin https://github.com/wellgloryllc-collab/goal-tracker-2027.git
git pull origin main --allow-unrelated-histories
git add index.html manifest.json icon-180.png icon-512.png CLAUDE.md
git commit -m "Add 2027 goal tracker app"
git push -u origin main
```
Do not add any other files.

### Task 2: Turn on GitHub Pages
Repo Settings → Pages → Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` → Save.
Or with the GitHub CLI: `gh api -X POST repos/wellgloryllc-collab/goal-tracker-2027/pages -f "source[branch]=main" -f "source[path]=/"`
Site URL will be: `https://wellgloryllc-collab.github.io/goal-tracker-2027/`

### Task 3: Verify two-device sync for real
Open the site in two browsers (or a normal and a private window). Connect both with the token. Toggle a check-in in one, click into the other window, and confirm it appears within a few seconds. Report results; only fix code if it actually fails.

## Token setup (done by Mark, not Claude Code)
GitHub → Settings → Developer settings → Personal access tokens → Fine-grained tokens → Generate new token:
- Resource owner: `wellgloryllc-collab`
- Repository access: Only select repositories → `goal-tracker-2027-data`
- Permissions → Repository → Contents: **Read and write** (Metadata read-only is added automatically)
- Expiration: the longest offered; renew when it expires.
Paste the token into the tracker's Sync dialog on each device. Never paste it into a chat or a file.
