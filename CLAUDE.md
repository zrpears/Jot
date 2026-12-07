# Jot — notes for Claude

Read this before changing anything in this repo. It explains how Jot is built, how it syncs, and the choices Zach has made.

## What Jot is
A sticky-note to-do app for Zach's Android phone. It opens to a full-screen yellow sticky note for quick capture. Peeling the bottom-left corner (or tapping it) reveals the list underneath.

## Where it lives
- **App code:** GitHub repo `zrpears/Jot` (public), hosted with GitHub Pages at https://zrpears.github.io/Jot/ and installed on the phone with Chrome's "Add to Home screen".
- **Data:** private repo `zrpears/Jot-data`, file `data.json`. The app reads and writes it through the GitHub API using a fine-grained access key (Contents: read and write, Jot-data only), stored in the phone's browser storage.

## Files in the Jot repo
- `index.html` — the whole app: HTML, CSS and JavaScript in one file, no build step, no libraries (Google Fonts only: Caveat and Figtree).
- `sw.js` — service worker that keeps the app working offline (network first, cached copy as fallback). Bump `CACHE` when changing shell files.
- `manifest.webmanifest` — makes it installable full screen (display: standalone, yellow theme).
- `icon-192.png`, `icon-512.png`, `icon-maskable.png` — the yellow "J" icon.
- `.nojekyll` — tells GitHub Pages to serve files as-is.

## Features (v1, all working)
1. Sticky-note capture: Enter or "Stick it" tears the note off into the Inbox stack (animation). Chips: Inbox / Today / Tomorrow / Pick date (deliberately faint so the note stays the focus).
2. Typed shortcuts parsed from the note: dates (today, tomorrow, weekday names, "next tue", 12/18, "dec 20"), tags (#work, #home), repeats ("every day", "weekdays", "every mon and thu", "monthly"), and templates ("RFP: Gilpin" or a template's exact name). A preview line shows what was detected; × ignores it.
3. List views: Today (overdue in red at top), Upcoming (grouped by day), Inbox. Filter: All / Work / Home. "Tmrw" snooze button, edit sheet (text, date, tag, repeat, checklist), undo toast on every change, confetti when Today is cleared.
4. Repeating tasks: daily, weekdays, weekly, monthly, custom days. Checking one off moves it to its next date and logs a done copy (`of` = parent id).
5. Checklists and templates: tasks can have `steps`; checking the last step completes the task. "Save as template" from any task; Templates sheet to use/edit/delete. Adding a step to a task from a template offers "Add to template".
6. Voice: mic button uses Chrome's Web Speech API.
7. Daily Inbox sort: first open each day, if the Inbox has notes, a card walks through them one at a time (tag, then Today / Tomorrow / Pick date / Leave / Delete).

## Data format (`data.json` in Jot-data)
```json
{
  "app": "jot", "version": 2,
  "tasks": {
    "<id>": {"text": "...", "due": "YYYY-MM-DD" | null, "tag": "work" | "home" | null,
             "done": false, "doneAt": null, "created": <ms>, "src": "me" | "claude",
             "repeat": null | {"k":"daily"} | {"k":"weekdays"} | {"k":"weekly","days":[5]} | {"k":"monthly","md":15} | {"k":"days","days":[1,3,5]},
             "steps": [{"t": "step", "d": false}], "tpl": "<template id>", "u": <ms last changed>}
  },
  "templates": {"<id>": {"name": "...", "steps": ["..."], "tag": null, "repeat": null, "created": <ms>, "u": <ms>}}
}
```
- `u` is the last-changed time in ms. Sync merges by id and keeps whichever copy has the newer `u`, so anything added or edited outside the app must set `u` to the current time.
- Deleted items become `{"deleted": true, "u": <ms>}` and are pruned after 30 days; done tasks are pruned after 60 days.
- Weekday numbers: 0 = Sunday.

## How sync works (in index.html, "GitHub sync" section)
- Syncs on open, when the app comes back to the foreground, 1.2 s after any change, and every 90 s.
- Each sync: GET data.json → merge with the local copy → if different, PUT with the file's sha; on a 409/422 conflict it re-reads and retries (up to 4 times).
- Local copy is kept in localStorage (`jot.data.v2`), so the app works offline and catches up later.
- Tapping the status text (top right of the list) opens the sync settings (username, repo, access key, disconnect).

## Decisions Zach made
- No notifications; keep it simple.
- Phone is Android; work days are Monday to Friday.
- Peel corner is bottom-left. Playful but minimal look: yellow note, clean white list.
- Untagged notes get a tag during the daily Inbox sort.
- Starter templates: "RFP" (Work) and "Morning carry" (weekdays: phone, badge, book, knife, flashlight, water, coffee, headphones).

## Ideas not built yet
- Real push notifications (would need a server).
- Search across tasks.
- Reordering checklist steps.

## Working on Jot
- Keep everything in `index.html`: one file, no build step, no frameworks.
- Test changes at phone size (about 360 × 760) in light and dark mode before pushing.
- When `sw.js` or the files it caches change, bump `CACHE` in `sw.js` so phones pick up the new version.
- Never change the `data.json` format in a way that breaks older copies of the app; add fields, don't rename them.
- To add a task for Zach, edit `data.json` in `zrpears/Jot-data` (see the data format above) and set `src` to `"claude"` and `u` to the current time in ms.

## Leads (separate app)
Zach's prospect-contact app, Jot's blue sibling, lives in its own repo `zrpears/Leads` at https://zrpears.github.io/Leads/ (moved out of `Jot/leads/` because a nested scope made Android open it inside Jot). It stores `leads.json` in the same private Jot-data repo and reuses Jot's saved access key. See that repo's CLAUDE.md.
