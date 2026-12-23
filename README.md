# WeekWise

Personal week plan: a fixed weekly rhythm, daily yes/no check-off with catch-up moments, one-off tasks and weekly goals.
Live at: https://weikai2001.github.io/weekwise/

Everything is in `index.html`. The older task planner, calendar, focus timer and habit tracker are still there under "Meer".

No personal plan is stored in this public repo. A plan is loaded once through a `#plan=<base64url JSON>` link or by pasting it (Meer → Weekplan vervangen), and is saved with the rest of the data.

Data lives in the private `weekwise-data` repo; editing requires a fine-grained PAT with Contents read/write on that repo, pasted once per device in the app's Sync settings. Without it, data stays in the browser.
