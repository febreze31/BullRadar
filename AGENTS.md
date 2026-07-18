# AGENTS.md

## Cursor Cloud specific instructions

This repository is **documentation-only** at this stage (design/spec for the
"주식불장레이더" / Korean stock market-regime radar product). It contains only
Markdown files under `README.md` and `docs/`.

- There is **no application code** yet. `server/` (planned Node API) and `app/`
  (planned web app) described in `docs/STRUCTURE.md` do not exist in the tree.
- There are **no dependencies to install** — no `package.json`, lockfiles,
  `Makefile`, Docker, or CI config.
- There are **no build / lint / test / run commands**. Nothing is runnable.
- Working here means reading and editing Markdown. Preview docs with any
  Markdown viewer; no server is required.
- When `server/` and `app/` are eventually added, revisit the update script and
  these notes to add the real install/build/run/test commands (and the package
  manager, which is not yet pinned).
