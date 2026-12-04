# SUMMARY — round 2026-12-05_0019

## What I did
- Restored the previous round's tip `2007127` (`2026-12-05_0009`) onto this branch's stale base
  (`3503537`) in a separate commit (`6a82dea`). `HEAD^{tree}` and `2007127^{tree}` both print
  `cb4ac3db…`, so every path matches.
- Checked all five owner-answer channels. None has an answer (details under Verification).
- Ran the three-stage Verify command and all five `docs/btn-parity-proof.mjs` keys.
- Added this round's block to `## Next task` in `AUTOPILOT.md` and pointed it at this round's tip.

## Why
- The prompt's "Next task" was **empty**, so I followed the one in the restored `AUTOPILOT.md`.
  It says that when no decision under README's `## Open decisions` has an answer, the round is a
  no-op: restore, check the channels, run Verify and the harness, write the summary, then stop.
- All remaining acceptance-criteria work depends on the eight owner decisions in `README.md`.
  Answering any of them would move pixels or add files, and that call belongs to the owner.
- I picked the tip with `for-each-ref --sort=-committerdate`. `2026-12-05` held only one tip
  (`2007127`), so the sha-sorted form could not have picked differently. As `_0009` forecast, this
  round is **MASKED**: I ran no A/B and the wrong-formula record stays at 164/252.

## Verification
- `git for-each-ref --sort=-committerdate` before restore: row 1 is `2007127` `_0009`, the same
  locally and on `origin/`. This round's own ref still pointed at `3503537`.
  `git merge-base --is-ancestor 3503537 2007127` → `ancestor-ok`.
- Channels: `grep -c "| Option | Cost |" README.md` = 8, `grep -c "If you answer:"` = 8; no `jspdf`
  file is tracked or present; `git status --short --untracked-files=all` is empty; `main` = `ef3220e`;
  the newest non-`auto/*` refs are `design-system` and `origin/design-system` @ `3503537` (2026-08-13).
- Verify (`node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`),
  exit 0: `54 passed, 0 failed`; tokens 22/22, fonts 4/4, and the colour, weight, radius and
  font-family checks all clean across 15 CSS sources; vitest `12 passed` files / `31 passed` tests.
- Harness:
  - `buttons` (`2488f2d:index.html` → live) compared 85 / 17 elements: PASS
  - `segmented` (`021b966:index.html` → live) compared 45 / 9: PASS
  - `toast` (`de07ea8:index.html` → `10e8f39:index.html`) compared 5 / 1: PASS
  - `ds-disabled-hover` (`2007127:design-system/src/styles.css` → live) compared 15 / 3: PASS, with 1 undecidable rule
  - `toast-hit` (`3d3d5cc:index.html` → live) over 10 pairs gives `FAIL — 5 declaration(s) differ`, which is the expected
    result. All five ✗ rows are `#toastUndo` (`(base)`, `:hover`, `:disabled`, `:disabled:hover`,
    `:focus`) and none is `#toast`.

## What I did NOT do
- I did not answer or act on any open decision (jsPDF, chip/segmented/input padding, the spacing
  scale, browser verification, disabled-hover, `docs/design-parity.md`).
- I did not take on other work. Hard rule 1 and the queued task both rule it out.

## Risk
- Low. This round changed only `AUTOPILOT.md` and `SUMMARY.md` on top of an exact restore.
- The runner still cuts each branch from `3503537`, so every PR shows the full restored diff and
  not just this round's two docs. Use `git diff 2007127 HEAD` to review only this round.
- The project has stalled. No criterion can move until the owner answers a decision in
  `README.md → ## Open decisions`.
