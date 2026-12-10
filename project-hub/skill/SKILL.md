---
name: project-hub
description: Keeps the user's Project hub dashboard (a Claude artifact) in sync with their projects, and acts as their project builder. Use whenever the user starts, plans, scopes or names a new project ("I want to make a website that…", "new project"); asks what is missing, what the best practices are, or whether a project is ready; or updates, finishes, archives or deletes a project. Also use when they report progress, a shipped build, or a new tool, repo, service, link or task, or say "add this to my hub" or "update my dashboard".
---

# Project hub

The user's projects live in one artifact, **Project hub**:
- slug: `ad35ba42-0013-4cdf-9c99-3b747a888668`
- url: https://claude.ai/artifact/NPYZnTww2DvYJC6RvcZBYj

Each project is one database document at `projects/<id>`. Read and write it with the
claude-artifacts tools `db_list`, `db_get` and `db_write` (search your tools for them if they are not loaded).
Always read the document first and pass its `version` as `ifVersion` when writing.
Prefer `merge`/`update` for small changes; use `set` only for a whole new project.

Three jobs, in this order of importance:
1. **Build** new projects properly (intake → minimum standards → hub entry).
2. **Audit** projects for what is missing and how the pieces link up.
3. **Keep the hub current**, and archive or delete cleanly.

---

## 1. Project builder

Run this whenever the user starts or describes a new project, even casually
("tomorrow I want to make a website that does X").

### Step 1: identify the type
Pick the closest template in `references/templates.md`: **website**, **web app**, **game**,
**home server / self-hosted**, **automation / script / tool**, or **general** (anything else;
combine templates when a project spans two, e.g. a game with a website).

### Step 2: intake (short)
Ask only the intake questions from that template that you cannot already answer from the
conversation, at most 6, in one message, each with a sensible default the user can accept
("Hosting: GitHub Pages unless you need a backend?"). Never block on optional answers:
record unknowns as gaps instead.

### Step 3: brief back
Give a compact project brief:
- **Goal**, one sentence, and **done looks like**, 2 to 4 testable bullets
- **Recommended stack** with one-line reasons (prefer what the user already uses: check
  the hub's Toolbox via existing `tools` blocks before suggesting something new)
- **Bare minimum standards** for this type (from the template), marked met / missing
- **First 3 steps**, concrete enough to start today
- **Risks or decisions** the user must make

### Step 4: create it in the hub
After the user agrees (or says "go"), create `projects/<id>` with:
- `summary` = goal; `next` = first step; status `Planning` (or `Active` if work starts now)
- the template's blocks, always including:
  - `links` (repo, live URL, docs; only real URLs)
  - `tools` (the agreed stack, each with `kind` and what it is for)
  - `checklist` titled **"Standards"**: one item per bare-minimum standard, `done` where already met
  - `checklist` titled **"Next steps"**
  - `facts` titled **"Records"** with the template's record fields (empty values allowed)
  - `log` with "Project created" dated today
- Do not invent URLs, versions, ports or services; leave them empty and list them as gaps.

### Step 5: set it up where the work happens
Offer (do not do without a yes): create the repo, add a `CLAUDE.md` to it that states the
goal, stack, standards and the hub link, and create a Claude Project with the same brief.
Add whatever gets created to the hub's `links`/`tools`.

---

## 2. Gap audit ("what's missing?")

Run when the user asks what is missing, whether something is ready, before a launch or
release, when they return to a project after a break, and briefly at the end of any large
piece of work on a project.

1. Read the project's hub doc, and the repo / files if available.
2. Check it against its template's **bare minimum standards** and **best practices**,
   plus the **universal minimum** below.
3. Check how it **links up**: every tool has a purpose and a link; the repo, live URL,
   hosting, domain/DNS, accounts and secrets location are all recorded and point at each
   other; anything used by two projects is noted in both.
4. Report in three groups: **Blocking** (must fix before launch/use), **Should fix**,
   **Nice to have**, each item one line with the fix. Then the single best next step.
5. With the user's OK, update the hub: tick met items in "Standards", add missing ones,
   add new tasks to "Next steps", update `next`, prepend a `log` entry ("Audit: 3 blocking, 5 to fix").

### Universal minimum (every project)
- One-sentence goal and "done looks like" written down
- Status and a single next step
- Where the work lives (repo or folder) and where it runs or is published
- Every tool, service and account it depends on is listed with a link
- Secrets are in a password manager or environment settings, never in the repo or the hub
- Backups or version control exist; you know how to restore
- A dated log entry within the last 30 days, or status is Paused/Done/Archived

---

## 3. Keeping it current

When the user reports progress, ships something, adds a tool/repo/skill/service, or a task is done:
update the matching block, prepend a `log` entry, refresh `next` if it changed, set `updated`.
Mention the change in one short line with the hub link.

### Finishing, archiving and deleting
- "Done", "finished", "pause", "shelve" → set `status` (`Done`, `Paused` or `Archived`).
  Archived projects are hidden in an Archived group but keep their data. Prefer this when unsure.
- "Delete" / "get rid of" a project:
  1. Show what the hub holds for it and list related context you can find:
     Claude Projects, repos, scheduled tasks, other artifacts, anything in memory.
  2. Ask once which of those to remove. Deleting a GitHub repo, a Claude Project or a scheduled
     task cannot be undone: name each one and get a clear yes for each before acting.
  3. Delete `projects/<id>` with `db_write` op `delete` (with `ifVersion`), then remove what they approved.
  4. Report what was removed and what was left, including what you could not delete
     yourself (e.g. old chats, which the user deletes from the claude.ai sidebar).

---

## Document shape

```json
{
  "id": "home-server",              // lowercase-hyphen, same as the doc id, never "toolbox"
  "name": "Home server",
  "status": "Active",               // Active | Planning | Paused | Done | Archived
  "type": "home-server",            // template name from references/templates.md
  "color": "#0d7a5f",               // one of #0d7a5f #2f5bd3 #b4442c #6a45b8 #a35f10 #2b3440
  "order": 1,
  "summary": "One or two sentences.",
  "next": "The single next step.",
  "updated": 1796887500000,         // Date.now() in ms; set on every write
  "blocks": [ { "id": "abc", "type": "links", "title": "Links", "items": [] } ]
}
```

Block types and item fields:
- `links`: `{label, url, note}`
- `services`: `{name, state: up|degraded|down|unknown, url, note}`; set block `checked` (ms) when states change
- `tools`: `{name, kind: software|repo|skill|service|account|hardware, url, note}`
- `checklist`: `{text, done: bool}`
- `facts`: `{key, value}`. Never passwords, keys or tokens.
- `log`: `{date: "10 Dec", text}`, newest first (prepend)
- `notes`: no items; a `text` string instead

Only `https://` URLs become links on the page; others show as copyable text.

How the page reads the data (keep it working):
- A `checklist` whose title contains "Standards" drives the segmented standards gauge.
- The page's **What's missing** panel lists: unchecked Standards items, `facts` rows with an empty
  value (so add known-needed records with `value: ""` to flag them), empty blocks, a missing `next`,
  and no update in 30 days. Your audits should agree with that panel and go further.
- Other checklists count as **Open tasks** and appear in the Toolbox.
- The Toolbox map links projects to `tools` items by name (case-insensitive): use the same
  name for a tool shared by several projects so the map shows the link.
