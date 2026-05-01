# To Do List — Project Context

Personal task manager. Single file, no build step, no server, no dependencies.

## How to run

Open `index.html` directly in a browser. That's it.

## Architecture

Everything lives in `index.html` — inline `<style>`, markup, and inline `<script>`. No frameworks, no bundler.

**Data** is stored in `localStorage` under the key `todos`. It's a JSON array — open DevTools → Application → Local Storage to inspect or edit it directly.

## Data model

```json
[
  {
    "id": "t_1234567890_abc",
    "text": "Write quarterly review",
    "completed": false,
    "order": 0,
    "deadline": "2026-05-01",
    "tags": [],
    "completedAt": null
  }
]
```

- `order`: integer, controls manual sort order of active items; recompacted (0, 1, 2, …) on every mutation
- `deadline`: ISO date string `"YYYY-MM-DD"` or `null`
- `tags`: array of strings — stored but no UI yet, reserved for a future feature
- `completedAt`: ISO timestamp set when `completed` flips to `true`, cleared on un-complete

## Key JS functions

| Function | What it does |
|----------|-------------|
| `load()` | Read + parse `localStorage` |
| `save(todos)` | Stringify + write `localStorage` |
| `render()` | Full re-render of both columns from current state |
| `buildItem(todo, today, isDone, disableDrag)` | Builds one todo card DOM node |
| `submitAdd()` | Reads the add-input fields and appends a new todo |
| `recompact(todos)` | Re-numbers `order` fields 0, 1, 2, … on active items |

State: one module-level `let sortByDate = false` toggle. No other global state beyond `draggingId` during a drag.

## UI features

- **Add**: type in the text input → Enter (or Enter in the date input)
- **Tomorrow button**: sets deadline to tomorrow + immediately submits
- **Complete / un-complete**: checkbox on any item
- **Delete**: hover an item → `×` button
- **Reorder**: drag the `⠿` handle (active items only, disabled when sort-by-date is on)
- **Deadline on existing item**: click the date or "Add date" label → inline `<input type="date">`
- **"Today" badge**: amber badge when `deadline === today's YYYY-MM-DD`
- **Sort by date**: toggle button in the active column header; sorts by deadline ascending, no-deadline items last; disables drag handles while active

## Dates

- Stored as `YYYY-MM-DD` (ISO, no time component)
- Displayed as `YYYY/MM/DD`
- The "Today" badge refreshes automatically via a 60-second `setInterval` in case the day rolls over while the tab is open

## What's not built yet

- Tags UI (the `tags` field is in the data model but nothing renders it)
