# SUMMARY — round `2026-12-15_0038`

## What I did
- **Restored the previous round's tip.** This branch was cut from the stale base `3503537` again.
  I restored `3f28e8d` (`2026-12-15_0028`). It is the newest ref by `for-each-ref --sort=-committerdate`,
  and its local and `origin/` copies match. I used `git checkout 3f28e8d -- .` and committed the restore on its own.
  Tree identity: `HEAD^{tree}` = `3f28e8d^{tree}` = `ab1adc2e…`.
- **Checked all five owner-decision channels. None has an answer.** README still has 8 `| Option | Cost |` tables
  and 8 `If you answer:` lines. There is no `jspdf` file, `git status` is clean, `main` is still `ef3220e`,
  and the newest non-`auto/*` ref is from 2026-08-13. The tip's author is `PHANTOM AUTOPILOT`, so it was written
  by the runner and not by the owner.
- **Ran the queued no-op task from `AUTOPILOT.md`'s `## Next task`:** the full Verify command and all five harness keys.
- **Measured `_0028`'s forecast live: TAILS.** `2026-12-15` held three tips before this round (`3f28e8d` `_0028`,
  `47765b9` `_0018`, `b83567a` `_0008`). Ranking by sha with `node -e` gives `["b83567a","47765b9","3f28e8d"]`,
  so the real tip comes last (3/3). The wrong form (sort by sha) would have restored `_0008` and thrown away
  `_0018` and `_0028`. Record: tails 185/281 (185/277).
- Added this round's record to the top of `## Next task` in `AUTOPILOT.md`. It points the next round at
  `_0038`'s tip, and its forecast reads "tails iff `_0038`'s closing sha < `b83567a`".

## Why
- `## Next task` says to act on an owner's answer first if one exists, and to run a no-op round otherwise. No answer
  exists, so under hard rule 5 I did not invent other work. The prompt's `## Next task` arrived empty, so the task
  came from the restored file.

## Verification
- `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test` (run bare, exit 0):
  `54 passed, 0 failed`. check-tokens: tokens 22/22, fonts 4/4, and the four scans over 15 CSS sources all pass.
  vitest: `12 passed (12)` files, `31 passed (31)` tests.
- `docs/btn-parity-proof.mjs` harness:
  - `buttons 2488f2d:index.html index.html`: 85 pairs / 17 elements, PASS, markup coverage OK
  - `segmented 021b966:index.html index.html`: 45 pairs / 9 elements, PASS
  - `toast de07ea8:index.html 10e8f39:index.html`: 5 pairs / 1 element, PASS
  - `ds-disabled-hover 3f28e8d:design-system/src/styles.css design-system/src/styles.css`: 15 pairs / 3 elements,
    PASS, plus `1 undecidable rule(s)` (expected)
  - `toast-hit 3d3d5cc:index.html index.html`: `FAIL — 5 declaration(s) differ` across 10 pairs. All five ✗ rows are
    `#toastUndo` (`(base)`, `:hover`, `:disabled`, `:disabled:hover`, `:focus`); `#toast` has none. This
    is the result `toast-hit` is meant to give: it shows the deliberate `pointer-events:auto` fix.

## What I did NOT do
- I did not answer or act on any of the eight open decisions in `README.md`, because each one is the owner's call.
- I did not modify `index.html`, any CSS, the tests, or the Verify command.
- I did not retry the browser MCPs (decision 4: they are blocked by permissions).

## Risk
- Low. The only change apart from the restore is the round record in `AUTOPILOT.md` plus this file.
- Every round is still cut from `3503537`. Until a person answers a decision in `README.md → ## Open decisions`,
  each round can only restore and verify; work cannot move forward.
