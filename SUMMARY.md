# SUMMARY — round `2026-12-15_0008`

## What I did
- **Restored the previous round's tip.** This branch was cut from the stale base `3503537` again.
  I restored `f7e2b79` (`2026-12-14_0038`). It is the newest ref by `for-each-ref --sort=-committerdate`,
  and its local and `origin/` copies match. I used `git checkout f7e2b79 -- .` and committed the restore on its own.
  Tree identity: `HEAD^{tree}` = `f7e2b79^{tree}` = `2badf6ba…`.
- **Checked all five owner-decision channels. None has an answer.** README still has 8 `| Option | Cost |` tables
  and 8 `If you answer:` lines. There is no `jspdf` file, `git status` is clean, `main` is still `ef3220e`,
  and the newest non-`auto/*` ref is from 2026-08-13.
- **Ran the queued no-op task from `AUTOPILOT.md`'s `## Next task`:** the full Verify command and all five harness keys.
- **Measured `_0038`'s forecast live: TAILS.** `2026-12-14` held 4 tips. `node -e` sorts them
  `["fad2858","f7e2b79","eeb35d3","e574d46"]`, so the wrong ranking form (sha + `| sort -r`) would have restored
  `fad2858` and dropped the work of `_0028` and `_0038`. The real tip is in row 2 of 4. Record: tails 183/279 (183/275).
- Added this round's record to the top of `## Next task` in `AUTOPILOT.md` and pointed the
  "tip to restore" line at `2026-12-15_0008`.

## Why
- All remaining acceptance criteria are blocked on the eight owner decisions in `README.md → ## Open decisions`.
  The repo's Next task says: without an answer, do a no-op round and don't invent other work (hard rules 1 and 5).
- The prompt's `## Next task` was empty, so I followed the one in the restored `AUTOPILOT.md`.

## Verification
- `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`, run bare and exit 0:
  - `54 passed, 0 failed`
  - check-tokens: 22/22 tokens and 4/4 fonts in sync. The colour-literal, font-weight, radius and font-family checks
    each scanned 15 CSS sources and passed.
  - vitest: `Test Files 12 passed (12)`, `Tests 31 passed (31)`
- Harness (`docs/btn-parity-proof.mjs`):
  - `buttons 2488f2d:index.html index.html` → 85 pairs / 17 elements, PASS, markup coverage OK
  - `segmented 021b966:index.html index.html` → 45 pairs / 9 elements, PASS
  - `toast de07ea8:index.html 10e8f39:index.html` → 5 pairs / 1 element, PASS
  - `ds-disabled-hover f7e2b79:design-system/src/styles.css design-system/src/styles.css` → 15 pairs / 3 elements, PASS + 1 undecidable rule
  - `toast-hit 3d3d5cc:index.html index.html` → `FAIL — 5 declaration(s) differ` across 10 pairs. This is the expected result.
    All five ✗ rows are `#toastUndo`, `pointer-events (unset)→auto <- .toast-act`, and none is `#toast`.

## What I did NOT do
- I did not answer or act on any of the eight open decisions. They move pixels or add files, so they are the owner's call.
- I didn't touch `index.html`, any CSS, tests, the Verify command, or `storyboard-simulator.html`.
- I didn't try the browser MCPs. They are permission-blocked (decision 4).

## Risk
- Low. The round changed only `AUTOPILOT.md` and `SUMMARY.md` beyond the restore commit, and the restore is
  tree-identical to `f7e2b79`.
- The real problem is unchanged. The runner keeps cutting each round from `3503537` instead of the previous tip, and
  the work has stalled on owner decisions for months. More rounds will not move it forward. A person needs to answer
  `README.md → ## Open decisions` or merge a branch.
