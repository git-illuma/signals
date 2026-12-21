# Contributing to @illuma/signals

## Local checks

Use [Bun](https://bun.sh/) 1.4.5, the version pinned in `package.json`. Run these
commands from the repository root.

```sh
bun install --frozen-lockfile
bun run format:check
bun run typecheck
bun run test
bun run build
```

Run `bun run format` to apply formatting. Both formatting commands use `bun fmt`
with the settings in `bunfig.toml`. TypeScript checks the source and tests separately
from formatting. There is no separate linter.

## Tests

Write tests next to the code in `*.spec.ts` files and import helpers such as
`describe`, `it`, `expect`, `mock` and `spyOn` from `bun:test`. The test script runs
`bun test --isolate` so each file gets a fresh global environment. To focus on one
file, run `bun test ./src/computed/computed.spec.ts`. Add `--watch` to rerun tests as you edit.

Run `bun test --coverage` for a local report. `bun run test:badges` writes
`artifacts/coverage/lcov.info` and regenerates `badges/coverage.svg` from line
coverage of the source files loaded during the run. CI refreshes the badge on
`main` after source changes.
