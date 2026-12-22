# CC Dev Team

## Developing the orchestrator

- Run `bun dev` to start the orchestrator and `bun run test:run` for one Vitest pass. The broker needs Node 22+ for `node:sqlite`.
- Edit `agents/*/.claude/settings.template.json`. Keep `__ORCHESTRATOR_DIR__` and `__HOME_DIR__` in paths. Startup runs `scripts/generate-settings.sh` to resolve them into ignored, machine-specific `settings.json` files. Regenerate after moving the checkout or if hooks point at stale paths.
- `scripts/install.sh` also installs skills in `~/.claude/commands/` and creates `~/.cc-dev-team/worktrees/`.
- `broker/server.js` starts `tools/claude-wrapper.js`. The wrapper recursively expands standalone `@path` lines relative to each including file in `agents/*/system-prompt.md` and passes the result via `--append-system-prompt`. Keep personas and shared docs in the repo.
- For missing messages, check broker connections, `hooks/check-messages.js` and the idle poller in `tools/wait-for-messages.js`. See `docs/team-communication.md` for the protocol.

## Orchestrated team workflow

1. Route all handoffs through PM via `send-msg <from> <to> <type> "<content>"`. PM coordinates and never implements. For bugs, PM routes diagnosis to the relevant specialist before assignment.
2. For features, PM clarifies the story with `/new-feature`, collects architecture, QA and applicable UI/UX input, and writes `.claude/plans/<issue>-<name>.md`. Obtain human approval before assigning the plan to the engineer.
3. The engineer implements the assigned plan in a worktree. Run `/worktree create feature/<name>`, then `sync-workspace engineer switch <path>`. Run baseline tests and write failing tests before implementation.
4. Send `HANDOFF` to PM for QA, UI/UX on user-facing changes, code audit, docs audit, and the human checkpoint. Follow the gate matrix in `agents/pm/system-prompt.md` for small fixes.
5. Only after PM sends `GO_AHEAD`, use `/smart-commit` and `/worktree merge`. Never work directly on main.
