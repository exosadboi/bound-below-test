# Bound Below: test builds

Play: https://exosadboi.github.io/bound-below-test/

This repo is **build output only**. The game's source lives in a separate local project and
`tools/publish.js` there copies each build here and pushes it.

## For Claude (and anyone else) working in this repo

- **Don't add files or folders here.** Every build empties this repo (keeping only `.git`,
  `README.md` and `.nojekyll`), copies the new build in and pushes. Anything else is deleted on
  the next build, and everything here is also served publicly on the play link.
- **Claude Code skills for the game** live in the source project at `.claude/skills/`, not here.
  On 10 Dec 2026, PR #1 added seven skills to `.claude/skills/` in this repo. It was closed
  without merging. Four were moved to the source project: card-game, game-ui-ux, game-feel and
  claude-pxl. Three were left out:
  - roguelike: not for deckbuilders
  - webapp-testing: duplicates the existing Puppeteer tests
  - frontend-design: clashes with the set pixel-art direction

  The reasons are in `.claude/skills/SOURCES.md` in the source project.
- To change the game, work in the source project (ask the owner for it), not on this repo.
