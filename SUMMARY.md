# SUMMARY — round `2026-12-13_0008`

## What I did
- Restored the previous round's tip `2a58c89` (`2026-12-12_0038`) onto this branch. The runner cut this
  branch from the stale base `3503537` again. The restore is its own commit, and the trees match:
  `HEAD^{tree}` = `2a58c89^{tree}` = `2cccd5d2…`.
- Checked all five channels where an owner answer could show up. **None of the 8 open decisions has been answered.**
- Ran the full 3-stage Verify command and all 5 parity-harness keys. Every result matches the previous rounds.
- Added this round's entry to the `## Next task` block in `AUTOPILOT.md` and pointed the "tip to restore"
  line at `2026-12-13_0008`. Measured `_0038`'s A/B forecast live: **TAILS**. Sorting by sha would have put
  `b4c67a9` first and the real tip `2a58c89` third of four, dropping `_0018`, `_0028` and `_0038`.
  The tally is now 178/273 (178/269).

## Why
- **The prompt's `## Next task` was empty.** The real task is in the restored `AUTOPILOT.md`. It says that if no
  owner decision has been answered, the round is a no-op: restore, check the channels, verify, write the summary,
  stop. Hard rule 5 forbids making up a substitute task, so I didn't.
- I picked the tip with `git for-each-ref --sort=-committerdate`, not by sorting shas. This is the first round on
  12-13, so the newest date with other tips is 12-12, which has four. Ranked by sha, the wrong tip comes first.

## Verification
- `git rev-parse HEAD^{tree} 2a58c89^{tree}` printed the same sha twice: `2cccd5d25a7cd7bdd474929694e8fc63f7876094`.
- Owner channels:
  - `README.md`: `grep -c "| Option | Cost |"` = 8 and `grep -c "If you answer:"` = 8. Both counts agree.
  - No `jspdf` file in `git ls-files`.
  - `git status --short --untracked-files=all` printed nothing.
  - `main` = `ef3220e`.
  - Newest non-`auto/*` ref is dated 2026-08-13 (`design-system`, `origin/design-system`).
- Verify: `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test` passed.
  - App tests: `54 passed, 0 failed`.
  - check-tokens: tokens 22/22 and fonts 4/4. The colour, weight, radius and font-family checks each scanned 15 CSS sources with no hits.
  - Design-system tests: `Tests 31 passed (31)`.
- Harness (`docs/btn-parity-proof.mjs`):
  - `buttons 2488f2d:index.html index.html`: 85 pairs / 17 elements, PASS.
  - `segmented 021b966:index.html index.html`: 45 / 9, PASS.
  - `toast de07ea8:index.html 10e8f39:index.html`: 5 / 1, PASS.
  - `ds-disabled-hover 2a58c89:design-system/src/styles.css design-system/src/styles.css`: 15 / 3, PASS, plus `1 undecidable rule(s)`.
  - `toast-hit 3d3d5cc:index.html index.html`: `FAIL — 5 declaration(s) differ` across 10 pairs, which is the expected result.
    All five `✗` rows are `#toastUndo` (`(base)`, `:hover`, `:disabled`, `:disabled:hover`, `:focus`). None is `#toast`.

## What I did NOT do
- I did not answer any of the 8 open decisions in `README.md`. Each one moves pixels or adds a file, so the owner has to decide.
- I didn't touch any `.css`, `.html`, `.mjs` or test file. This round changed only `AUTOPILOT.md` and `SUMMARY.md`
  (plus the restore commit).
- I didn't retry the Playwright or Chrome DevTools MCPs. They are blocked by permissions (decision 4).

## Risk
- Low. This round added no code. The restore is proven by tree-sha identity.
- **The project is still stalled on the owner.** Every remaining acceptance criterion waits on one of the 8 decisions
  in `README.md → ## Open decisions`. More rounds won't move it forward until someone answers one.
- **The runner bug is unchanged.** Every `auto/*` branch is still cut from `3503537` instead of the previous tip,
  and the prompt's Next task arrives empty or out of date. A round that skips the restore will see a tree that looks
  finished but isn't.
