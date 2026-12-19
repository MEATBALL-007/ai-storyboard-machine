# SUMMARY — round `2026-12-20_0008`

## What I did
- Restored the previous round's tip `7d257fa` (`2026-12-19_0043`) in a commit of its own, because the runner
  cut this branch from `3503537` again. The tree identity matches: `HEAD^{tree}` = `7d257fa^{tree}` =
  `5de32b2f45900796ec485bc05b0ba480bb0beaa8`.
- Checked all five owner-answer channels. None of them has an answer, so this is a no-op round, which is what
  the restored `## Next task` says to do.
- Ran Verify (three stages) and all five `docs/btn-parity-proof.mjs` keys. Every result matches the previous
  round's.
- Added this round's record to `## Next task` in `AUTOPILOT.md` and moved the "tip to restore" pointer
  to `2026-12-20_0008`.

## Why
- The prompt's `## Next task` was empty. Per the contract, I followed the `## Next task` in the restored
  `AUTOPILOT.md`. It says: if no owner decision is answered, restore, check, verify, write SUMMARY, and stop.
  I did not invent a substitute task.
- I picked the restore target with `for-each-ref --sort=-committerdate`, not by sorting shas. Sorting the four
  12-19 shas with `node -e` gave `['b44c57f','8d2276a','7d257fa','01bedd5']`, so the sha-sort ("trap") form
  would have restored `b44c57f` and thrown away rounds `_0033` and `_0043`. The previous round predicted this.
  Trap record is now **tails 196/294 (196/290)**.

## Verification
- `git rev-parse "HEAD^{tree}" "7d257fa^{tree}"` printed the same sha twice: `5de32b2f…`.
- Owner channels:
  - `grep -c "| Option | Cost |" README.md` → 8
  - `grep -c "If you answer:" README.md` → 8
  - `git ls-files | grep -i jspdf` → nothing
  - `git status --short --untracked-files=all` → clean
  - `main` / `origin/main` / `mac/main` → `ef3220e`
  - newest non-`auto/*` ref is `design-system` at 2026-08-13
- Verify: `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`
  - `54 passed, 0 failed`
  - tokens 22/22, fonts 4/4, and four lint checks over 15 CSS sources, all clean
  - vitest: 12 files, `31 passed (31)`
- Harness (`docs/btn-parity-proof.mjs`):
  - `buttons 2488f2d:index.html index.html` → 85 pairs / 17 elements, PASS
  - `segmented 021b966:index.html index.html` → 45 / 9, PASS
  - `toast de07ea8:index.html 10e8f39:index.html` → 5 / 1, PASS
  - `ds-disabled-hover 7d257fa:design-system/src/styles.css design-system/src/styles.css` → 15 / 3, PASS
    plus 1 undecidable rule (as before)
  - `toast-hit 3d3d5cc:index.html index.html` → `FAIL — 5 declaration(s) differ` over 10 pairs. All five `✗`
    rows are `#toastUndo` (`pointer-events` `(unset)`→`auto`). `#toast` shows no diff. This FAIL is the
    expected result: the key exists to show the deliberate 2026-08-24 fix. It is not a regression.

## What I did NOT do
- I did not answer or act on any of the eight open decisions in `README.md`. Each one moves pixels or adds a
  file, so each is the owner's call.
- No code, CSS or test changes, and I did not edit the Verify command.
- I did not retry the browser MCPs (decision 4: they are blocked by permissions).

## Risk
- Low. The only changes are the restore commit (proved byte-identical by tree sha) plus text in
  `AUTOPILOT.md` and this file.
- The project is still stalled on the owner. No acceptance criterion can move until someone answers a
  decision in `README.md → ## Open decisions`, and these rounds just repeat the same check.
- The runner still cuts each branch from `3503537`. If one round skips the restore, the work is lost again.
