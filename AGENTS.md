## Cursor Cloud specific instructions

This is a TypeScript CLI tool (`add-skill`) that installs agent skills onto coding agents from git repositories. There is no server, database, or Docker dependency — it is a pure CLI.

### Key commands

| Task | Command |
|------|---------|
| Install deps | `npm install` |
| Type check | `npx tsc --noEmit` |
| Build | `npm run build` (uses tsup) |
| Dev run | `npm run dev -- <args>` or `npx tsx src/index.ts <args>` |
| Tests | `npx tsx tests/source-parser.test.ts` and `npx tsx tests/skill-path.test.ts` |

There is no dedicated test script in `package.json`; tests use a custom minimal runner with `node:assert` and must be invoked individually via `npx tsx tests/<file>.test.ts`.

### Non-obvious notes

- The repo contains lockfiles for npm, pnpm, and bun. **npm** is the canonical package manager (used in CI and `prepublishOnly`).
- The CLI makes network calls (git clone) by default. Use `DISABLE_TELEMETRY=1` to suppress anonymous telemetry when testing.
- The `--list` flag is useful for non-interactive testing: `npx tsx src/index.ts vercel-labs/agent-skills --list`.
- For a full non-interactive install test, use: `npx tsx src/index.ts <source> --skill <name> --agent <agent> --yes` in a temp directory.
