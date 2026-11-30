# SUMMARY — round 2026-12-01_0005

## What I did
- Restored the previous round's tip `6235156` (`2026-11-30_0040`) onto this branch's stale base
  (`3503537`) as its own commit. `HEAD^{tree}` = `6235156^{tree}` = `6ba7a6a2…`, so the two trees match on every path.
- Checked all five owner-answer channels. Nobody has answered (details under Verification).
- Ran the full three-stage Verify command and all five `docs/btn-parity-proof.mjs` keys.
- Added this round's block to `## Next task` in `AUTOPILOT.md`. It points the next round at this
  round's tip and records the A/B result.

## Why
- The prompt's "Next task" was **empty**, so I followed the one in the restored `AUTOPILOT.md`.
  It says that if no decision in README's `## Open decisions` has been answered, the round is a
  no-op: restore, check the channels, run Verify and the harness, write the summary, stop.
- No decision has been answered. All eight change pixels or add files, which makes them the
  owner's call. Hard rule 5 forbids inventing a substitute task.
- I picked the tip by `--sort=-committerdate`, not by sha. The A/B check came up **TAILS**:
  `node -e` sorts the four 11-30 tips as `["f3f08d0","7f89db8","6235156","21e858e"]`. The wrong method
  (sha + `sort -r`) would have restored `f3f08d0` and thrown away `_0030` and `_0040`. Record: tails 157/240 (157/236).
- This is the first round on 12-01, so the next round is MASKED: only one tip will exist on that date.

## Verification
- `git for-each-ref --sort=-committerdate`: row 1 = `6235156` `_0040` (local and `origin/` agree).
  This branch's own ref was still on `3503537` when read, so it didn't need dropping.
- Owner channels: README `| Option | Cost |` = 8 and `If you answer:` = 8 (unchanged).
  No `jspdf` file. `git status` clean. `main` = `ef3220e`. The newest non-`auto/*` ref is 2026-08-13.
- Verify (`node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`):
  `54 passed, 0 failed`. Tokens 22/22, fonts 4/4, and all 4 CSS checks passed across 15 CSS sources.
  Vitest: `Tests 31 passed (31)`.
- Harness:
  - `buttons` (`2488f2d:index.html` → live): 85 pairs / 17 elements, PASS
  - `segmented` (`021b966:index.html` → live): 45/9, PASS
  - `toast` (`de07ea8` → `10e8f39`): 5/1, PASS
  - `ds-disabled-hover` (`6235156:design-system/src/styles.css` → live): 15/3, PASS, plus 1 undecidable rule
  - `toast-hit` (`3d3d5cc:index.html` → live): `FAIL — 5 declaration(s) differ` across 10 pairs.
    All five `✗` rows are `#toastUndo` (`after : auto <- .toast-act`). This failure is the
    expected, deliberate result.

## What I did NOT do
- I didn't answer, apply, or edit any of the eight open decisions (chip/segmented/input padding,
  jsPDF, spacing scale, browser verification, disabled-hover, `docs/design-parity.md`).
- I didn't touch `index.html`, any `.css` file, the tests, or the Verify command.
- I didn't retry the browser MCPs. They are permission-blocked, not just headless.

## Risk
- This round changes no code. The only diffs are the restore commit (tree-identical to
  `6235156`), `AUTOPILOT.md` and this file.
- The runner still cuts every branch from `3503537`. The design-system work only exists on the
  `auto/*` branch chain, and `main` has received none of it. That will stay true until a person
  merges a branch and answers the open decisions in README. More rounds won't change it.
