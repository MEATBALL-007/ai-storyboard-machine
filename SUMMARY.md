# SUMMARY — round `2026-12-14_0008`

## What I did
- **Restored the previous round's tip.** This branch was cut from the stale base `3503537` again.
  I restored `85e76a3` (`2026-12-13_0038`). It is the newest ref by `for-each-ref --sort=-committerdate`,
  and its local and `origin/` copies match. I used `git checkout 85e76a3 -- .` and committed the restore on its own.
  Tree identity: `HEAD^{tree}` = `85e76a3^{tree}` = `b5929e3b…`.
- **Checked all five owner-decision channels. None has an answer.** README still has 8 `| Option | Cost |` tables
  and 8 `If you answer:` lines. There is no `jspdf` file, `git status` is clean, `main` is still `ef3220e`,
  and the newest non-`auto/*` ref is from 2026-08-13.
- **Ran the queued no-op task from `AUTOPILOT.md`'s `## Next task`:** the full Verify command and all five harness keys.
- **Measured the stale-sort A/B that `_0038` predicted. The result is TAILS.** `2026-12-13` has 4 tips.
  The wrong form (`| sort -r` on the sha) puts `eceaf7b` in row 1, and the real tip `85e76a3` lands in row 2/4.
  Running total for the wrong form: **tails 181/276 (181/272)**.
- Added this round's record to the top of `## Next task` in `AUTOPILOT.md` and pointed the
  "tip to restore" line at `2026-12-14_0008`.

## Why
- The prompt's `## Next task` was empty. Per hard rule 5 and the restored `AUTOPILOT.md`, the real task is
  the one in the repo: if no owner answer exists, do a no-op round. Every remaining acceptance criterion is
  blocked on README `## Open decisions` 1–7. Any work that looks available would move pixels, and that is the owner's call.
- I restored before reading anything. On the stale tree the token work looks finished, and that is the known failure mode.

## Verification
- `git rev-parse HEAD^{tree} 85e76a3^{tree}` printed `b5929e3ba0c46e0548ba02ec3c57061953254e57` twice.
- `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test` exited 0:
  - `54 passed, 0 failed`
  - check-tokens: tokens 22/22 in sync, fonts 4/4 byte-identical, and all four literal checks clean across 15 CSS sources
  - vitest: `Test Files 12 passed (12)`, `Tests 31 passed (31)`
- `docs/btn-parity-proof.mjs`:
  - `buttons 2488f2d:index.html index.html` → 85 pairs / 17 elements, markup OK, PASS
  - `segmented 021b966:index.html index.html` → 45 / 9, markup OK, PASS
  - `toast de07ea8:index.html 10e8f39:index.html` → 5 / 1, markup OK, PASS
  - `ds-disabled-hover 85e76a3:design-system/src/styles.css design-system/src/styles.css` → 15 / 3, PASS + `1 undecidable rule(s)`
  - `toast-hit 3d3d5cc:index.html index.html` → `FAIL — 5 declaration(s) differ`, 10 pairs. All five `✗` rows are
    `#toastUndo` (`(base)`, `:hover`, `:disabled`, `:disabled:hover`, `:focus`) and none is `#toast`. This is the expected, intended result.
- `node -e` sorted `['85e76a3','367dd85','5900672','eceaf7b']` descending as `eceaf7b, 85e76a3, 5900672, 367dd85`,
  and `'85e76a3' < 'eceaf7b'` printed `true`, so the result is TAILS.

## What I did NOT do
- I did not answer any README open decision or apply decisions 2/5/6/7 unilaterally. I added no new checks and
  did not touch any CSS, HTML or JS.
- I did not retry the browser MCPs (decision 4). They are permission-blocked.
- I did not restore `docs/design-parity.md` (decision 8).

## Risk
- Low. The round changed only `AUTOPILOT.md` and `SUMMARY.md` on top of an exact-tree restore.
- The stall continues: the integration needs an owner answer in README `## Open decisions`. More rounds will not unblock it.
- **Next round is MASKED** if it is still on 12-14, because `2026-12-14` holds only this round's tip after dropping its own ref.
  If this round wasn't pushed, the newest date reverts to 12-13 (4 tips, comparand `eceaf7b`).
