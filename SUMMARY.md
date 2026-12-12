# SUMMARY — round `2026-12-13_0038`

## What I did
- **Restored the previous round's tip.** This branch was cut from the stale base `3503537` again.
  I restored `367dd85` (`2026-12-13_0028`), which is the newest ref by `for-each-ref --sort=-committerdate`,
  and its local and `origin/` copies match. I used `git checkout 367dd85 -- .` and committed it on its own.
  Tree identity: `HEAD^{tree}` = `367dd85^{tree}` = `4519bed2…`.
- **Checked all five owner-decision channels. None has an answer.** README still has 8 `| Option | Cost |` tables
  and 8 `If you answer:` lines. There is no `jspdf` file, `git status` is clean, `main` is still `ef3220e`,
  and the newest non-`auto/*` ref is from 2026-08-13.
- **Ran the queued no-op task from `AUTOPILOT.md`'s `## Next task`:** the full Verify command and all five harness keys.
- **Measured the stale-sort A/B that `_0028` predicted. The result is TAILS.** `2026-12-13` has 3 tips.
  The wrong form (`| sort -r` on the sha) puts `eceaf7b` in row 1, while the real tip `367dd85` is in row 3/3.
  Running total for the wrong form: **tails 180/275 (180/271)**.
- Added this round's record to the top of `## Next task` in `AUTOPILOT.md` and pointed the
  "tip to restore" line at `2026-12-13_0038`.

## Why
- Every remaining acceptance criterion is blocked on the 8 owner decisions in `README.md → ## Open decisions`.
  The repo's Next task says that a round with no owner answer is a no-op: restore, check, verify, record, stop.
  Following hard rule 1 and the Next task text, I did not invent substitute work.
- The `## Next task` in the prompt arrived empty. The real task is in the restored `AUTOPILOT.md`.

## Verification
- `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test` passed all three stages:
  - `54 passed, 0 failed`
  - `tokens in sync: 22/22` and `fonts in sync: 4/4`. The other 4 checks each scanned `15 CSS source(s)` and found nothing.
  - vitest: `Tests 31 passed (31)`, `Test Files 12 passed (12)`
- `docs/btn-parity-proof.mjs`:
  - `buttons 2488f2d:index.html index.html`: 85 pairs / 17 elements, PASS
  - `segmented 021b966:index.html index.html`: 45 / 9, PASS
  - `toast de07ea8:index.html 10e8f39:index.html`: 5 / 1, PASS
  - `ds-disabled-hover 367dd85:design-system/src/styles.css design-system/src/styles.css`: 15 / 3, PASS, with
    `1 undecidable rule(s)`
  - `toast-hit 3d3d5cc:index.html index.html`: `FAIL — 5 declaration(s) differ` across 10 pairs. This is the
    expected result. All five ✗ rows are `#toastUndo` (`(base)`, `:hover`, `:disabled`, `:disabled:hover`, `:focus`),
    and none is `#toast`.
- A/B check: the descending sort in `node -e` printed `["eceaf7b","5900672","367dd85"]`.

## What I did NOT do
- I did not answer or act on any of the 8 open decisions (jsPDF, chip/segmented/input padding, the spacing scale,
  browser verification, disabled-hover, `docs/design-parity.md`). Each one moves pixels or adds files, so each
  is the owner's call.
- I did not open a browser. Decision 4 is still unanswered, and the browser MCPs are permission-blocked.
- I changed no CSS, HTML, JS or tests.

## Risk
- Low. The diff is the restore commit (tree-identical to `367dd85`) plus documentation in `AUTOPILOT.md` and `SUMMARY.md`.
- The stall continues. The work cannot move until an owner answers a decision in `README.md`,
  and running more rounds will not change that.
