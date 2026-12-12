# omp-session-prs

The extension only runs inside omp. Unit tests cover `core.ts` and prove nothing
about `index.ts` wiring, so test a change to `index.ts` in a live omp session
before you push it.

## Commands

- `npm run check` — types and lint.
- `npm test` — unit tests.
- `npm run dev` — run omp with this checkout loaded. Never edits `~/.omp/plugins`.

## Rules

- Keep host imports out of `core.ts` so the unit tests stay runnable.
- Never switch branches in this checkout. Create a worktree under `_worktrees/`.
