# SUMMARY — round 2026-12-06_0025

## What I did
- Restored the previous round's tip `99ac77f` (`2026-12-06_0015`) onto this branch's stale base
  (`3503537`) in its own commit. `HEAD^{tree}` and `99ac77f^{tree}` both print `19f44baf…`, so
  every path matches.
- Checked all five owner-answer channels. None has an answer (details under Verification).
- Ran the three-stage Verify command and all five `docs/btn-parity-proof.mjs` keys.
- Added this round's entry to `## Next task` in `AUTOPILOT.md` and pointed it at this round's tip.

## Why
- The prompt's "Next task" was **empty**, so I followed the one in the restored `AUTOPILOT.md`.
  None of the decisions under README's `## Open decisions` has an answer, so that task makes this
  round a no-op: restore, check the channels, run Verify and the harness, write the summary, stop.
- Every remaining acceptance criterion waits on one of the eight owner decisions in `README.md`.
  Answering one myself would mean moving pixels or adding files on the owner's behalf.
- Tip selection used `git for-each-ref --sort=-committerdate` and read the refname, not a row
  number. 12-06 held two tips before this round (`99ac77f` `_0015`, `1fdbb6c` `_0005`). The
  wrong sha-sort method would also have picked `99ac77f` this time (`node -e` sort:
  `["99ac77f","1fdbb6c"]`), so it got lucky. Tally for the wrong method: tails 165/256.

## Verification
- Tree identity: `git rev-parse HEAD^{tree} 99ac77f^{tree}` printed
  `19f44bafa80476e12811d92ac54bd4039ff5f8a3` twice.
- Owner channels:
  1. `grep -c "| Option | Cost |" README.md` printed 8 and `grep -c "If you answer:" README.md` printed 8, so nothing has been answered.
  2. No `jspdf*` file is tracked or present at the repo root.
  3. `main` = `ef3220e` (2026-06-27), unchanged.
  4. `git status --short --untracked-files=all` was empty.
  5. The newest non-`auto/*` ref is `design-system` / `origin/design-system` at 2026-08-13.
- Verify (`node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`), run bare, exited 0:
  - `54 passed, 0 failed`
  - check-tokens: `tokens in sync: 22/22`, `fonts in sync: 4/4`, plus the four 15-source checks
    (derived colours, font weights, radius, font-family), all passing
  - vitest: `Test Files 12 passed (12)`, `Tests 31 passed (31)`
- Harness keys:
  - `buttons 2488f2d:index.html index.html`: compared 85 pairs / 17 elements, PASS
  - `segmented 021b966:index.html index.html`: compared 45 / 9, PASS
  - `toast de07ea8:index.html 10e8f39:index.html`: compared 5 / 1, PASS
  - `ds-disabled-hover 99ac77f:design-system/src/styles.css design-system/src/styles.css`:
    compared 15 / 3, PASS, with `1 undecidable rule(s)` (expected)
  - `toast-hit 3d3d5cc:index.html index.html`: compared 10, `FAIL — 5 declaration(s) differ`.
    This is the expected, deliberate result. All five `✗` rows are `#toastUndo` (base, `:hover`,
    `:disabled`, `:disabled:hover`, `:focus`), and none are `#toast`.

## What I did NOT do
- I didn't answer any open decision, change any CSS, or touch `index.html`, `design-system/` or
  `storyboard-simulator.html`.
- I didn't retry the browser MCPs (decision 4: they're blocked by permissions).
- I didn't restore `docs/design-parity.md` (decision 8).

## Risk
- Low. The diff is one restore commit (identical tree to `99ac77f`) plus documentation edits to
  `AUTOPILOT.md` and this file.
- The stall continues. Nothing moves until the owner answers a decision in `README.md → ## Open decisions`.
  The runner still cuts every round from `3503537`. That is a runner bug, and it's why each round
  begins with a restore commit.
