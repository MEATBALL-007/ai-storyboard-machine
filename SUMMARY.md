# SUMMARY — round 2026-12-03_0009

## What I did
- Restored the previous round's tip `3f8080e` (`2026-12-02_0039`) onto this branch's stale base
  (`3503537`) as its own commit (`e219f1e`). `HEAD^{tree}` and `3f8080e^{tree}` are both
  `5ec4714b…`, so the trees match on every path.
- Checked all five owner-answer channels. Nobody has answered (details under Verification).
- Ran the full three-stage Verify command and all five `docs/btn-parity-proof.mjs` keys.
- Ran the A/B tip-ranking check (result: TAILS) and added this round's block to `## Next task`
  in `AUTOPILOT.md` (commit `b54ce4b`).

## Why
- The prompt's "Next task" was **empty**, so I followed the one in the restored `AUTOPILOT.md`.
  It says that if no decision in README's `## Open decisions` has been answered, the round is a
  no-op: restore, check the channels, run Verify and the harness, write the summary, stop.
- No decision has been answered. All eight move pixels or add files, so they are the owner's to make.
- A/B result: this is the first round on 2026-12-03, and this branch's own ref still pointed at
  `3503537` when I read it, so the newest date with tips was `2026-12-02`, with four:
  `3f8080e` (`_0039`), `034613d` (`_0025`), `be634e8` (`_0015`) and `904b8f0` (`_0005`). The
  sha-sorted (wrong) formula picks `be634e8` first (`node -e` sort →
  `["be634e8","904b8f0","3f8080e","034613d"]`). The real tip sits at row 3/4, so that formula
  would have thrown away `_0025` and `_0039`. That makes it **TAILS**, matching `_0039`'s
  prediction. The record is now **tails 161/246 (161/242)**.
- Next round should be MASKED: if it runs on 12-03 and this round was pushed, 12-03 will hold only
  one tip.

## Verification
- Tip selection: `git for-each-ref --sort=-committerdate`. Row 1 was `3f8080e` `_0039` (local and
  `origin/` agree), then `034613d` `_0025`, `be634e8` `_0015` and `904b8f0` `_0005`.
- Restore: `git rev-parse "HEAD^{tree}" "3f8080e^{tree}"` printed
  `5ec4714beb10d312d075b6d753686ccb34d89c99` twice.
- Channels: `grep -c "| Option | Cost |" README.md` → 8. `grep -c "If you answer:"` → 8.
  `git ls-files | grep -i jspdf` → nothing, and there's no `jspdf*` file at the root.
  `git status --short --untracked-files=all` → clean. `main` / `origin/main` / `mac/main` →
  `ef3220e`. The newest non-auto ref is `design-system` / `origin/design-system` at 2026-08-13.
- Verify (`node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`):
  `54 passed, 0 failed`. check-tokens: tokens 22/22, fonts 4/4, and all four lint checks pass on
  15 CSS sources. vitest: `12 passed (12)` files, `31 passed (31)` tests.
- Harness:
  - `buttons` (`2488f2d:index.html` → live): 85 pairs across 17 elements, PASS (markup coverage OK).
  - `segmented` (`021b966:index.html` → live): 45 pairs across 9 elements, PASS.
  - `toast` (`de07ea8` → `10e8f39`): 5 pairs across 1 element, PASS.
  - `ds-disabled-hover` (`3f8080e:design-system/src/styles.css` → live): 15 pairs across 3 elements, PASS, plus 1 undecidable rule.
  - `toast-hit` (`3d3d5cc:index.html` → live): `FAIL — 5 declaration(s) differ` over 10 pairs. All five
    `✗` rows are `#toastUndo` (`(base)`, `:hover`, `:disabled`, `:disabled:hover`, `:focus`) and
    none is `#toast`. That FAIL is expected: it records the deliberate fix from 2026-08-24, not a
    regression.

## What I did NOT do
- I didn't answer, apply or work around any of the eight open decisions (jsPDF, chip padding,
  spacing scale, browser verification, segmented padding, input sizes, disabled-hover, design-parity.md).
- I didn't change `index.html`, any CSS, the tests or the tooling. Apart from the restore commit,
  this round touches only `AUTOPILOT.md` and `SUMMARY.md`.
- I didn't retry the browser MCPs, because they are permission-blocked (decision 4).
- I didn't tick any acceptance-criterion box, because none was completed this round.

## Risk
- Low. No product code changed. The restore commit's diff against `3503537` looks large, but its
  tree is byte-identical to `3f8080e`, which was already reviewed.
- The project has been stalled on owner decisions since August, and more rounds won't change that.
  Someone needs to answer the items in README `## Open decisions`.
