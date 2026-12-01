# SUMMARY — round 2026-12-02_0015

## What I did
- Restored the previous round's tip `904b8f0` (`2026-12-02_0005`) onto this branch's stale base
  (`3503537`) as its own commit (`ecbd0f9`). `HEAD^{tree}` = `904b8f0^{tree}` = `a8f63888…`, so the
  two trees match on every path.
- Checked all five owner-answer channels. Nobody has answered (details under Verification).
- Ran the full three-stage Verify command and all five `docs/btn-parity-proof.mjs` keys.
- Added this round's block to `## Next task` in `AUTOPILOT.md`. It points the next round at this
  round's tip and records the forecast for the next round's A/B tip-ranking measurement.

## Why
- The prompt's "Next task" was **empty**, so I followed the one in the restored `AUTOPILOT.md`.
  It says that if no decision in README's `## Open decisions` has been answered, the round is a
  no-op: restore, check the channels, run Verify and the harness, write the summary, stop.
- No decision has been answered. All eight move pixels or add files, so they belong to the owner.
- No A/B measurement this round. When I read the refs, `2026-12-02` held one tip (`904b8f0`) and
  this branch's own ref still pointed at `3503537`, so the commit-date ranking and the sha-sorted
  ranking can't disagree. As the previous round predicted, this round is MASKED and isn't counted.
  The record stays at tails 159/243.

## Verification
- Tip selection: `git for-each-ref --sort=-committerdate`. Row 1 was `904b8f0` `_0005` (local and
  `origin/` agree). Next came `decfa78` `_0035` (12-01), then `9c56222` and `366f807`.
- Channels: `grep -c "| Option | Cost |" README.md` → 8. `grep -c "If you answer:"` → 8.
  `ls jspdf*` → no such file. `git status --short --untracked-files=all` → clean.
  `main` / `origin/main` / `mac/main` → `ef3220e`. Newest non-auto ref is `design-system` /
  `origin/design-system` at 2026-08-13.
- Verify (`node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`,
  run bare, not piped): `54 passed, 0 failed`. check-tokens: tokens 22/22, fonts 4/4, and all four
  lint checks pass on 15 CSS sources. vitest: `12 passed (12)` files, `31 passed (31)` tests.
- Harness:
  - `buttons` (`2488f2d:index.html` → live): 85 pairs / 17 elements, PASS (markup coverage OK).
  - `segmented` (`021b966:index.html` → live): 45 / 9, PASS.
  - `toast` (`de07ea8` → `10e8f39`): 5 / 1, PASS.
  - `ds-disabled-hover` (`904b8f0:design-system/src/styles.css` → live): 15 / 3, PASS, plus 1 undecidable rule.
  - `toast-hit` (`3d3d5cc:index.html` → live): `FAIL — 5 declaration(s) differ` over 10 pairs. All five
    `✗` rows are `#toastUndo` (`(base)`, `:hover`, `:disabled`, `:disabled:hover`, `:focus`), and none
    are `#toast`. This is the expected result: it records the deliberate fix from 2026-08-24 and is
    not a regression.

## What I did NOT do
- I didn't answer, apply or work around any of the eight open decisions (jsPDF, chip padding,
  spacing scale, browser verification, segmented padding, input sizes, disabled-hover, design-parity.md).
- I didn't change `index.html`, any CSS, tests or tooling. This round changes `AUTOPILOT.md` and
  `SUMMARY.md` only, on top of the restore commit.
- I didn't retry the browser MCPs, because they are permission-blocked (decision 4).

## Risk
- Low. No product code changed. The restore commit's diff against `3503537` looks large, but its
  tree is byte-identical to `904b8f0`, which was already reviewed.
- The project has been stalled on owner decisions since August. Repeating rounds won't move it
  forward. Someone needs to answer the items in README `## Open decisions`.
