# Miguel's tasks — public mirror

Read-only snapshot of [`miguel-command-center`](https://github.com/project-orchid/miguel-command-center) `public/tasks.json`. Written by `server.py` after every dashboard edit.

**Raw URL** (for ChatGPT / Claude to fetch):

```
https://raw.githubusercontent.com/project-orchid/miguel-tasks/main/tasks.json
```

Each task: `id`, `text`, `tag`, `done`, `min`, `deadline` (`"YYYY-MM-DD"` or null), `day` (`"YYYY-MM-DD"` or null), `note`, optional `recurring: "daily"`.

The dashboard auto-sorts:
- `day = today` → Today
- `day` within this week or `deadline` within 7 days → Next Up
- everything else → Later
- `done = true` → Done
