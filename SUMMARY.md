# SUMMARY — round 2026-12-01_0035

## What I did
- Restored the previous round's tip `9c56222` (`2026-12-01_0025`) onto this branch's stale base
  (`3503537`) as its own commit. `HEAD^{tree}` = `9c56222^{tree}` = `5bd2672d…`, so the two trees match on every path.
- Checked all five owner-answer channels. Nobody has answered (details under Verification).
- Ran the full three-stage Verify command and all five `docs/btn-parity-proof.mjs` keys.
- Added this round's block to `## Next task` in `AUTOPILOT.md`. It points the next round at this
  round's tip and records the A/B tip-ranking measurement.

## Why
- The prompt's "Next task" was **empty**, so I followed the one in the restored `AUTOPILOT.md`.
  It says that if no decision in README's `## Open decisions` has been answered, the round is a
  no-op: restore, check the channels, run Verify and the harness, write the summary, stop.
- No decision has been answered. All eight move pixels or add files, so they belong to the owner.
  Hard rule 5 says not to invent a substitute task.
- A/B measurement: `2026-12-01` held three tips (`a7cefe3` `_0005`, `366f807` `_0015`, `9c56222` `_0025`).
  The wrong formula (sha + `| sort -r`) would put `a7cefe3` first and discard `_0015` and `_0025`.
  `node -e` sorts them as `["a7cefe3","9c56222","366f807"]`, so the result is **tails**. The tally is now
  tails 159/242 (159/238).

## Verification
- `git for-each-ref --sort=-committerdate`: row 1 = `9c56222` `_0025` (local and `origin/` agree), row 3 = `366f807` `_0015`,
  row 5 = `a7cefe3` `_0005`. My own ref still pointed at `3503537` when I read it.
- Channels: README `| Option | Cost |` = 8 and `If you answer:` = 8 (both unchanged). `git ls-files | grep -ic jspdf`
  printed 0. `git status` was clean. `main` = `ef3220e`. The newest non-`auto/*` ref is dated 2026-08-13.
- `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test` → `54 passed, 0 failed`;
  tokens 22/22, fonts 4/4, and the four CSS checks across 15 sources all pass; vitest `31 passed (31)`.
- Harness: `buttons` (`2488f2d`→live) 85 pairs / 17 elements PASS; `segmented` (`021b966`→live) 45/9 PASS;
  `toast` (`de07ea8`→`10e8f39`) 5/1 PASS; `ds-disabled-hover` (`9c56222:design-system/src/styles.css`→live)
  15/3 PASS + 1 undecidable; `toast-hit` (`3d3d5cc`→live) `FAIL — 5 declaration(s) differ` over 10 pairs.
  All five `✗` rows are `#toastUndo`, which is the expected result of the deliberate `pointer-events:auto` fix.

## What I did NOT do
- I answered none of the eight open decisions. I did not vendor jsPDF, change chip/segmented/input
  padding, touch `:disabled:hover`, or restore `docs/design-parity.md`. All of those are owner calls.
- I did not try browser verification. The MCPs are permission-blocked (decision 4).
- No acceptance-criterion boxes changed.

## Risk
- Low. The only changes are the restore commit (tree-identical to `9c56222`) plus documentation in
  `AUTOPILOT.md` and this file.
- The project remains stalled on the eight owner decisions in README `## Open decisions`. More
  rounds will not move it until a person answers one.
- Next round (if still on 12-01): this is a live measurement. 12-01 will hold four tips, the comparand stays `a7cefe3`,
  and the result is tails iff this round's closing sha < `a7cefe3`.
