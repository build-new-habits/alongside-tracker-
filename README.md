<!-- 21 Dec 2026 v1 -->
# Alongside: Move work tracker

A one-page tracker for getting Alongside: Move to launch: topics, task cards and tickable steps, with a history of what's done. Build New Habits.

Live page: https://build-new-habits.github.io/alongside-tracker-/

## How ticking works

- **Graeme** ticks on his phone. Ticks are saved in the phone's browser.
- **Claude** ticks by editing `data.json`: add the step id with the date to `done`, and set `updated` to today. Then open a pull request and merge it (standing permission).
- Every week Graeme taps *Send my ticks to Claude* and pastes the text into a chat, so the two copies match.

## Rules

- Step ids are `taskId.stepNumber` (for example `biz-ico.3`). Never renumber them. Add new steps only at the end of a task.
- Content lives in `index.html` (the `TRACKER_CONTENT` block). Source and build script: BNH-Files `Admin/tracker/`.
- Every file has a `DD Mon YYYY vN` header.
- This repo is public. Never put tester names, phone numbers, other people's email addresses or money balances in it.
- WCAG 2.2 AA for every change.
