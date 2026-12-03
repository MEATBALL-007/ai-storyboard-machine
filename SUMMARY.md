# SUMMARY — round 2026-12-04_0029

## What I did
- Restored the previous round's tip `3e235bf` (`2026-12-04_0019`) onto this branch's stale base
  (`3503537`) as its own commit (`bbcb64b`). `HEAD^{tree}` and `3e235bf^{tree}` print the same
  sha (`a58668b4…`), so the trees match on every path.
- Checked all five owner-answer channels. Nobody has answered (details under Verification).
- Ran the full three-stage Verify command and all five `docs/btn-parity-proof.mjs` keys.
- Added this round's block to `## Next task` in `AUTOPILOT.md` and pointed it at this round's
  tip (commit `63cc143`).

## Why
- The prompt's "Next task" was **empty**, so I followed the one in the restored `AUTOPILOT.md`.
  It says that when no decision in README's `## Open decisions` has an answer, the round is a
  no-op: restore, check the channels, run Verify and the harness, write the summary, stop.
  Hard rule 5 forbids inventing a substitute task, so I didn't make one up.
- I picked the tip to restore with `for-each-ref --sort=-committerdate`, not by sorting shas.
  `2026-12-04` held two tips. Sorting by sha would have put `c6142cc` (`_0009`) first and restored
  it, which would have thrown away `_0019`'s work. The real tip is `3e235bf`. That makes this
  round a **TAILS** for the A/B record: tails 162 of 250 (162/246).

## Verification
- `git for-each-ref --sort=-committerdate …`: row 1 = `3e235bf` `_0019`, and row 3 = `c6142cc`
  `_0009`. Local and `origin/` agree for both. This branch's own ref still pointed at `3503537`.
- `node -e` sorted the two shas as `["c6142cc","3e235bf"]`, so the trap form picks the wrong tip.
- `git rev-parse HEAD^{tree} 3e235bf^{tree}` printed `a58668b4160bd9d9b1f709684b75fa36e1b397b1` twice.
- Owner channels:
  - `grep -c "| Option | Cost |" README.md` printed 8, and `grep -c "If you answer:"` printed 8.
  - No tracked file matches `jspdf`.
  - `git status --short --untracked-files=all` printed nothing.
  - `main`, `origin/main` and `mac/main` are all still `ef3220e`.
  - No non-`auto/*` ref is newer than 2026-08-13 (`design-system` = `3503537`).
- Verify (`node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`)
  passed:
  - `54 passed, 0 failed`.
  - Tokens 22/22, fonts 4/4, and all four scans clean across 15 CSS sources.
  - Vitest: 12 of 12 files and 31 of 31 tests passed.
- Harness:
  - `buttons 2488f2d:index.html index.html`: PASS, 85 pairs across 17 elements.
  - `segmented 021b966:index.html index.html`: PASS, 45/9.
  - `toast de07ea8:index.html 10e8f39:index.html`: PASS, 5/1.
  - `ds-disabled-hover 3e235bf:design-system/src/styles.css design-system/src/styles.css`: PASS,
    15/3, plus 1 undecidable rule.
  - `toast-hit 3d3d5cc:index.html index.html`: `FAIL — 5 declaration(s) differ` across 10 pairs,
    exit 1. That is the expected result. All five ✗ rows are `#toastUndo` (`(base)`, `:hover`,
    `:disabled`, `:disabled:hover`, `:focus`), and none is `#toast`.

## What I did NOT do
- I didn't answer any of the eight open decisions in README. They move pixels, add files or
  concern git history, so the owner has to make them.
- I didn't try the browser MCPs (decision 4). Permissions block them, not just the headless
  setup.
- I didn't change any CSS, JS, tests or the Verify command, and I ticked no acceptance boxes.

## Risk
- This round's own changes carry little risk: a restore plus documentation. The tree matched
  the previous tip exactly before the docs commits.
- The project is still stalled. Every round since late August has been a no-op because nobody has
  answered the eight decisions in `README.md → ## Open decisions`. More rounds won't unblock it;
  a person has to answer.
- The runner still cuts every branch from `3503537` instead of from the previous round's tip.
  A round that skips the restore will see a stale tree that looks finished, and work will be
  lost. This round shows the ranking matters too: sorting by sha would have restored the wrong
  tip and dropped `_0019`.
