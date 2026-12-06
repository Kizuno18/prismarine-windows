---
name: prismarine-windows-workflow
description: Develop, test, lint, and submit clean upstream PRs for PrismarineJS/prismarine-windows. Use when editing Window slot ranges, inventory search helpers, click/shift-click simulation, window definitions, TypeScript typings, or Mocha tests in prismarine-windows.
---

# Prismarine-Windows Development & PR Workflow

`prismarine-windows` models Minecraft inventory and container windows, slot indexing, item lookup helpers, and client-side click/shift-click transaction simulation.

## Key Entrypoints & Layout

- `index.js`, `index.d.ts`: Window factory (`createWindow`) and TypeScript declarations.
- `lib/Window.js`: `Window` class implementing slot ranges (`inventoryStart`, `inventoryEnd`, `hotbarStart`, `craftingResultSlot`), search helpers (`findInventoryItem`, `firstEmptySlotRange`, `lastEmptySlotRange`), and `acceptClick` / shift-click handling.
- `API.md`, `HISTORY.md`: Public API reference and changelog.
- `test/test.js`: Mocha test suite (using Node `assert`).

## Test & Lint Commands

Run lint and Mocha tests before committing:

```bash
npm run lint
npm run fix
npm run mocha_test
npm test
```

- `npm test` triggers `pretest` (`npm run lint`, running `standard`) before `npm run mocha_test` (`mocha --reporter spec --exit`).
- Filter individual suites with `npx mocha test/test.js -g "<pattern>" --exit`.

## Upstream Sync & PR Branch Workflow

1. Branch from upstream `master`:

```bash
git fetch upstream
git checkout -b fix/<short-slug> upstream/master
```

2. Keep changes small, well-tested, and focused on one window method or click-mode bug.
3. Update `API.md` and `index.d.ts` whenever method semantics or parameters change.
4. Push to `origin` (`Kizuno18/prismarine-windows`) and open a PR against `PrismarineJS/prismarine-windows` `master`.

## Repo-Specific Gotchas

- **Half-open `[start, end)` slot range convention**: All `*SlotRange(start, end)` helpers (`firstEmptySlotRange`, `lastEmptySlotRange`, etc.) treat `start` as inclusive and `end` as exclusive. In `lastEmptySlotRange`, iterate from `end - 1` down to `start` (not from `end`).
- **Off-hand slot collision on 1.9+ inventories**: On 1.9+ `minecraft:inventory` windows, `win.inventoryEnd` equals `win.slots.length - 1`, which is the off-hand slot index. An off-by-one inclusive `end` in `lastEmptySlotRange` causes shift-clicking the crafting result slot (`mode: 1`) to dump crafted items into the off-hand slot instead of the last hotbar slot (`inventoryEnd - 1`).
- **Off-hand inclusion in `findInventoryItem`**: `findInventoryItem` intentionally includes the off-hand slot on 1.9+ player inventories; preserve this behavior and test both player inventory and container windows.
- **Registry-driven instantiation**: Instantiate windows via `require('prismarine-registry')('<version>')` passed to `require('..')(registry)` and `require('prismarine-item')(registry)` so tests stay version-accurate across 1.8.8 and 1.9+.
