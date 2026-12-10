# Project hub

A personal dashboard for all projects, shared across phone, desktop and laptop through a Claude account, and kept up to date by Claude.

- **Live dashboard:** https://claude.ai/artifact/NPYZnTww2DvYJC6RvcZBYj (pinned in the claude.ai sidebar)
- **Dashboard source:** `dashboard/index.html`. This is a Claude artifact page; its data is stored in the artifact's own database, not in this file.
- **Skill:** `skill/`. Upload as a zip in claude.ai (Settings → Capabilities → Skills) so every Claude chat can build, audit and update projects in the hub.

## How the pieces fit

| Piece | Where it lives | What it does |
|---|---|---|
| Dashboard page | Claude artifact | Overview, one tab per project, Toolbox with a map of how tools link projects |
| Project data | Artifact database, `projects/<id>` | One document per project: status, goal, next step, blocks |
| Skill `project-hub` | Your Claude account | Project builder (intake, standards, stack), gap audits, keeps the hub current, archive/delete with confirmation |
| Templates | `skill/references/templates.md` | Intake questions, bare-minimum standards and best practice for website, web app, game, home server, automation, general |

## Improvement review (10 Dec 2026)

Review of the first version, and what changed in the redesign.

| # | Finding in v1 | Fix in v2 |
|---|---|---|
| 1 | No way to see all projects at once; the page opened on the first project | **Overview** tab: a title-block card per project with standards gauge, freshness bar, missing count, open tasks and next step, plus totals |
| 2 | Standards progress was a plain checklist, easy to miss | **Segmented gauge**: one segment per standard, filled in the project's colour |
| 3 | "What's missing" only existed if you asked Claude | **What's missing** panel on every project, computed live from unmet standards, empty records, empty blocks, no next step, and 30+ days without an update |
| 4 | No picture of how tools, repos and projects connect | **How it links up** map in the Toolbox: projects on the left, tools on the right, lines show use; shared tools draw heavier |
| 5 | Toolbox mixed standards into one long task list | Open tasks now exclude standards (those live in each project's gaps) and carry the project's colour |
| 6 | Adding one task or update meant opening the editor | **Quick-add** fields on checklists and the Updates log |
| 7 | Blocks could only move up | Up and Down on every block |
| 8 | Empty records looked like blanks | Empty record values show **missing** in red and count as gaps |
| 9 | Toolbox and New were cut off on phones | Divider-tab strip scrolls the active tab into view; the missing panel folds away on phones |
| 10 | New projects started empty | New projects start with Standards, Next steps, Links, Stack & tools and Updates blocks, and a Type field matching the skill's templates |
| 11 | Stale projects were invisible | Freshness bar (green under 14 days, amber under 30, red after) and a stale count on the Overview |

**Design:** an engineering drawing rather than a default card dashboard: graph-paper ground, ruled title blocks, labelled sheets in a masonry layout, divider tabs, condensed Archivo with IBM Plex Sans, blueprint colours at night.

### Still open / ideas for next round
- **Live service status** needs the home server to report in: either Claude checks it through Remote Control and updates the hub, or a status page (Uptime Kuma) is linked.
- **Search** across all projects once there are more than a handful.
- **Today view**: next step of every active project in one list.
- **Thumbnail** for the gallery card (set from the Share menu, or ask Claude to make one).
