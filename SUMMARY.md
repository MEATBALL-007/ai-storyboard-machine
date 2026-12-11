# SUMMARY — round `2026-12-12_0028`

## What I did
- Restored the previous round's tip `2aa6f96` (`2026-12-12_0018`) onto this branch. The runner cut this
  branch from the stale base `3503537` again. The restore is its own commit, and the trees match:
  `HEAD^{tree}` = `2aa6f96^{tree}` = `0e01a13f…`.
- Checked all five channels where an owner answer could show up. **None of the 8 open decisions has been answered.**
- Ran the full 3-stage Verify command and all 5 parity-harness keys. Every result matches the previous rounds.
- Added this round's entry to the `## Next task` block in `AUTOPILOT.md` and pointed the "tip to restore"
  line at `2026-12-12_0028`. Measured `_0018`'s A/B forecast live: **TAILS**. Sorting by sha would have put
  `b4c67a9` first and dropped `_0018`. The tally is now 176/271 (176/267).

## Why
- **The prompt's `## Next task` was empty.** The real task is in the restored `AUTOPILOT.md`. It says that if no
  owner decision has been answered, the round is a no-op: restore, check the channels, verify, write the summary,
  and invent nothing. Hard rule 5 applies.
- I picked the tip with `for-each-ref --sort=-committerdate`, not by sorting shas. On 12-12 the sha-sort puts
  `b4c67a9` (`_0008`) ahead of the real newest tip `2aa6f96` (`_0018`). Restoring that one would have silently
  dropped `_0018`.

## Verification
- `git rev-parse HEAD^{tree} 2aa6f96^{tree}` → both `0e01a13fdbdd963fe85f6cce82d51d736384ee5a`
- Channels: `grep -c "| Option | Cost |" README.md` = 8, `grep -c "If you answer:"` = 8; no `jspdf` file tracked;
  `git status --short --untracked-files=all` was empty; `main` = `ef3220e` (2026-06-27); the newest non-`auto/*` ref
  is `design-system`/`origin/design-system` = `3503537` (2026-08-13).
- `node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test` → exit 0:
  `54 passed, 0 failed`; tokens 22/22, fonts 4/4, and four checks across 15 CSS sources all clean; vitest `31 passed (31)`.
- Harness `docs/btn-parity-proof.mjs`:
  - `buttons 2488f2d:index.html index.html`: 85 pairs / 17 elements, PASS, markup coverage OK
  - `segmented 021b966:index.html index.html`: 45 / 9, PASS
  - `toast de07ea8:index.html 10e8f39:index.html`: 5 / 1, PASS
  - `ds-disabled-hover 2aa6f96:design-system/src/styles.css design-system/src/styles.css`: 15 / 3, PASS + 1 undecidable
  - `toast-hit 3d3d5cc:index.html index.html`: 10 pairs, `FAIL — 5`. All five `✗` rows are `#toastUndo`
    (`(base)`, `:hover`, `:disabled`, `:disabled:hover`, `:focus`), as expected.
- A/B: `node -e` sorted `["b4c67a9","2aa6f96"]` and confirmed `'2aa6f96' < 'b4c67a9'`, so the result is TAILS.

## What I did NOT do
- I did not answer or act on any of the 8 open decisions in `README.md`. Each one is the owner's call.
- I did not change any CSS, JS, test, or design-system file. This round's diff beyond the restore touches only
  `AUTOPILOT.md` and `SUMMARY.md`.
- I did not retry the browser MCPs (decision 4). They are blocked by permissions.
- I left the acceptance-criteria checkboxes alone. Nothing new was completed.

## Risk
- Low. The only non-restore changes are documentation.
- **The stall needs a person.** Every remaining criterion is blocked on the 8 decisions in `README.md → ## Open decisions`.
  Another round will not unblock anything. The runner still cuts every branch from `3503537`, which is why each
  round has to start with a restore.
- The next round's A/B result depends on this round's closing sha compared with `b4c67a9`. It is written as a
  conditional in `AUTOPILOT.md`. The next round should work it out from `for-each-ref` and not trust any sha
  copied from here.
