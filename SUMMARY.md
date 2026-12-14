# SUMMARY — round `2026-12-14_0038`

## What I did
- **Restored the previous round's tip.** This branch was cut from the stale base `3503537` again.
  I restored `e574d46` (`2026-12-14_0028`). It is the newest ref by `for-each-ref --sort=-committerdate`,
  and its local and `origin/` copies match. I used `git checkout e574d46 -- .` and committed the restore on its own.
  Tree identity: `HEAD^{tree}` = `e574d46^{tree}` = `9da4a443…`.
- **Checked all five owner-decision channels. None has an answer.** README still has 8 `| Option | Cost |` tables
  and 8 `If you answer:` lines. There is no `jspdf` file, `git status` is clean, `main` is still `ef3220e`,
  and the newest non-`auto/*` ref is from 2026-08-13.
- **Ran the queued no-op task from `AUTOPILOT.md`'s `## Next task`:** the full Verify command and all five harness keys.
- **Measured `_0028`'s forecast live: TAILS.** `2026-12-14` held 3 tips. `node -e` sorts them
  `["fad2858","eeb35d3","e574d46"]`, so the wrong ranking form (sha + `| sort -r`) would have restored `fad2858`
  and dropped `_0028`'s work. The real tip sits at row 3/3. Record: tails 182/278 (182/274).
- Added this round's record to the top of `## Next task` in `AUTOPILOT.md` and pointed the
  "tip to restore" line at `2026-12-14_0038`.

## Why
- The prompt's `## Next task` arrived empty. The task lives in the restored `AUTOPILOT.md`. It says to check
  `README.md → ## Open decisions` first, and to run a no-op round if nothing has been answered.
  Hard rule 5 forbids inventing a substitute task, so I did not invent one.
- All remaining acceptance-criterion work is blocked on eight owner decisions (jsPDF vendoring, chip/segmented/input
  padding, spacing scale, browser verification, disabled-hover, `docs/design-parity.md`). Each one moves pixels or
  adds a file, so each is the owner's call.

## Verification
- `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test` passed on all three stages:
  - `54 passed, 0 failed`
  - check-tokens: `tokens in sync: 22/22`, `fonts in sync: 4/4`, and all four scan checks passed across 15 CSS sources
  - vitest: `Test Files 12 passed (12)`, `Tests 31 passed (31)`
- Harness `docs/btn-parity-proof.mjs`. All five keys match the established baseline:
  - `buttons 2488f2d:index.html index.html` → compared 85 pairs / 17 elements, PASS
  - `segmented 021b966:index.html index.html` → 45 / 9, PASS
  - `toast de07ea8:index.html 10e8f39:index.html` → 5 / 1, PASS
  - `ds-disabled-hover e574d46:design-system/src/styles.css design-system/src/styles.css` → 15 / 3, PASS + `1 undecidable rule(s)`
  - `toast-hit 3d3d5cc:index.html index.html` → `FAIL — 5 declaration(s) differ` over 10 pairs. All five `✗` rows are
    `#toastUndo` (`(base)`, `:hover`, `:disabled`, `:disabled:hover`, `:focus`) and none are `#toast`.
    This FAIL is the intended result: it documents the deliberate 2026-08-24 `pointer-events:auto` fix.

## What I did NOT do
- I did not answer any of the eight open decisions or apply decisions 2/5/6/7. They are the owner's call.
- I did not restore `docs/design-parity.md`. That is decision 8.
- I did not retry the browser MCPs. They are permission-blocked (decision 4).
- I did not change any CSS, HTML, JS, or test.

## Risk
- Low. This round changed only `AUTOPILOT.md` and `SUMMARY.md` on top of an exact restore (tree-sha identity verified).
- The project has been stalled on owner input for months. It will not move until someone answers
  `README.md → ## Open decisions`. Every round from here costs runner time and produces no product change.
- The runner still cuts every branch from `3503537`. If one round ever skips the restore, the next tree will look
  "done" while silently missing work.
