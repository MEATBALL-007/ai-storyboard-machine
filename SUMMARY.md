# SUMMARY — round `2026-12-22_0008`

## What I did
- Restored the previous round's tip `44ceef7` (`2026-12-21_0038`) as its own commit, because the
  runner cut this branch from `3503537` again. The trees match: `HEAD^{tree}` = `44ceef7^{tree}` =
  `aee9fcf5fa4e9c611e182a3de349b49aef68fdb6`.
- Checked all five owner-decision channels. None has an answer, so this is a no-op round, as the
  restored `## Next task` says it should be.
- Ran the three-stage Verify command and all five harness keys. Everything matches the established
  baseline.
- Added this round's record to `## Next task` in `AUTOPILOT.md` and pointed the next round at this
  round's tip.

## Why
- The prompt's "Next task" was empty. Under hard rule 5 I followed the `## Next task` in the
  restored `AUTOPILOT.md`, which says to do nothing until the owner answers. Every remaining
  acceptance criterion is blocked on one of the eight decisions in `README.md → ## Open decisions`.
  Each of those decisions moves pixels or adds a file, so the owner has to make them, not the agent.
- I restored before reading any project file. The stale `3503537` tree doesn't look broken. It looks
  finished, so reading it first leads to wrong conclusions.
- I picked the tip by commit date (`for-each-ref --sort=-committerdate`), not by sha order. Sorting by
  sha would have put `f4b08e9` (`_0018`) first. The real tip `44ceef7` came 4th of 4, so that order
  would have thrown away the work of `_0028` and `_0038`.

## Verification
- `git rev-parse "HEAD^{tree}" "44ceef7^{tree}"` printed the same sha twice (`aee9fcf5…`).
- Owner channels:
  - README `| Option | Cost |` = **8** and `If you answer:` = **8**. They agree, so no decision is answered.
  - `git ls-files | grep -i jspdf` printed nothing.
  - `git status --short --untracked-files=all` is empty.
  - `main` = `ef3220e`.
  - The newest non-`auto/*` ref (`design-system`) is dated 2026-08-13.
- `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`:
  - `54 passed, 0 failed`
  - tokens 22/22, fonts 4/4, and four more checks across 15 CSS sources, all passing
  - vitest `31 passed (31)` in 12 files
- Harness `docs/btn-parity-proof.mjs`:
  - `buttons 2488f2d:index.html index.html` → PASS
  - `segmented 021b966:index.html index.html` → PASS
  - `toast de07ea8:index.html 10e8f39:index.html` → PASS
  - `ds-disabled-hover 44ceef7:design-system/src/styles.css design-system/src/styles.css` → PASS, plus
    the same 1 undecidable rule as before (`.pui-menu__item:last-child`)
  - `toast-hit 3d3d5cc:index.html index.html` → `FAIL — 5 declaration(s) differ` over 10 pairs. All five
    `✗` rows are `#toastUndo` with `after : auto <- .toast-act`, and `#toast` shows no diff. This is
    the expected result: the key exists to show the deliberate 2026-08-24 Undo-button fix.

## What I did NOT do
- I answered none of the eight open decisions and applied none of decisions 2/5/6/7 on my own.
- I did not vendor jsPDF (decision 1). There is no copy on the machine and the network is blocked.
- I did not retry the browser MCPs (decision 4). They are blocked by permissions.
- I did not restore `docs/design-parity.md` (decision 8).

## Risk
- Low. The diff is a restore commit with an identical tree, plus text-only edits to `AUTOPILOT.md` and
  `SUMMARY.md`. No code, CSS or tests changed.
- The underlying problem is still there. Every `auto/*` branch is cut from `3503537`, so each round
  has to restore the previous round's work by hand. If a round ever skips the restore, all work since
  `3503537` silently disappears from that branch. Nothing has been merged into `main`. The project
  can't move forward until the owner replies in `README.md → ## Open decisions`.
