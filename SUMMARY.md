# SUMMARY — round `2026-12-10_0005`

## What I did
- Restored the previous round's tip `5c9d4a9` (`2026-12-09_0035`) onto this branch, which the runner
  again cut from the stale base `3503537`. The restore is its own commit. Tree identity checks out:
  `HEAD^{tree}` = `5c9d4a9^{tree}` = `4c266176…`.
- Checked all five owner-answer channels. **None of the 8 open decisions has been answered.**
- Ran the full Verify command and all 5 parity-harness keys. Every result matches the previous rounds.
- Added this round's entry to the `## Next task` block in `AUTOPILOT.md`, including the A/B
  measurement of the wrong tip-ranking formula (TAILS).

## Why
- The prompt's `## Next task` arrived **empty**. The task in the restored `AUTOPILOT.md` says that if no
  owner decision is answered, the round is a no-op: restore, check channels, verify, write SUMMARY, stop.
  That's what this round did. I invented no other work (hard rule 1 / 5).
- The A/B: `2026-12-09` holds 4 tips. Ranking by sha with `| sort -r` puts `eea3419` (`_0015`) first,
  while the real tip `5c9d4a9` (`_0035`) lands at row 3/4. Restoring by that formula would have thrown away
  `_0025`+`_0035`. Running count for the wrong formula: **tails 173 of 267 (173/263)**.

## Verification
- `git rev-parse HEAD^{tree} 5c9d4a9^{tree}` → both `4c266176fbd8838febc809189aa54828afea8ea4`
- Channels: `grep -c "| Option | Cost |" README.md` → 8, `grep -c "If you answer:"` → 8;
  `git ls-files | grep -i jspdf` → nothing; `git status --short --untracked-files=all` → clean;
  `main`/`origin/main` = `ef3220e`; newest non-`auto/*` ref is 2026-08-13 (`design-system` `3503537`).
- `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test` →
  `54 passed, 0 failed`; tokens 22/22, fonts 4/4, plus 4 checks over 15 CSS sources all clean;
  vitest `12 passed (12)` files, `31 passed (31)` tests. Exit 0.
- Harness `docs/btn-parity-proof.mjs`:
  - `buttons 2488f2d:index.html index.html` → 85 pairs / 17 elements, PASS
  - `segmented 021b966:index.html index.html` → 45 / 9, PASS
  - `toast de07ea8:index.html 10e8f39:index.html` → 5 / 1, PASS
  - `ds-disabled-hover 5c9d4a9:design-system/src/styles.css design-system/src/styles.css` → 15 / 3, PASS
    plus `1 undecidable rule(s)`
  - `toast-hit 3d3d5cc:index.html index.html` → 10 pairs, `FAIL — 5 declaration(s) differ`. All five ✗
    rows are `#toastUndo` (`(base)`, `:hover`, `:disabled`, `:disabled:hover`, `:focus`). This is the
    expected, deliberate result of the 2026-08-24 `pointer-events:auto` fix.

## What I did NOT do
- Did not answer or act on any of the 8 open decisions in `README.md` (jsPDF, chip padding, spacing scale,
  browser verification, segmented padding, input sizes, disabled-hover, `docs/design-parity.md`).
  Each one moves pixels or adds files, so each is the owner's call.
- Did not touch any CSS, JS, tests, the Verify command, or the out-of-scope files.
- Ticked no acceptance criterion, because none changed state this round.

## Risk
- Low. Apart from the restore commit, this round changed only docs (`AUTOPILOT.md`, `SUMMARY.md`).
- The project is still **stalled on owner input**. Rounds like this one can't unblock any remaining
  criterion. Someone has to answer `README.md → ## Open decisions`.
- The runner bug persists: every `auto/*` branch is cut from `3503537` instead of the previous tip.
  If a future round skips the restore, it will see a tree that looks finished and silently lose work.
- Never verified in a real browser. Decision 4 is still unanswered.
