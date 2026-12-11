# SUMMARY — round `2026-12-12_0008`

## What I did
- Restored the previous round's tip `dfd8d8d` (`2026-12-10_0035`) onto this branch. The runner cut this
  branch from the stale base `3503537` again. The restore is its own commit, and the trees match:
  `HEAD^{tree}` = `dfd8d8d^{tree}` = `dc99dcb8…`.
- Checked all five channels where an owner answer could show up. **None of the 8 open decisions has been answered.**
- Ran the full 3-stage Verify command and all 5 parity-harness keys. Every result matches the previous rounds.
- Added this round's entry to the `## Next task` block in `AUTOPILOT.md` and pointed the "tip to restore"
  line at `2026-12-12_0008`. There were no rounds on 12-11. Before the restore, the newest date (12-10) held 4 tips,
  so this round was a live A/B. The trap ranking (sha + `| sort -r`) also puts `dfd8d8d` first. Result: **HEADS** (by luck).
  The tally is now 175/270 (175/266).

## Why
- **The prompt contract was the original `3503537` one, not the current one.** It describes a 3,756-line `index.html`,
  a 2-stage Verify, and asks for the first token pass. That task was finished on 2026-08-21: the restored tree has
  22/22 tokens in sync, and `check-tokens.mjs` enforces it. Doing the token pass again on the stale tree would
  repeat finished work and throw away about four months of later commits. Following hard rule 5, I used the
  `## Next task` in the restored `AUTOPILOT.md`. For the case where no owner decision has been answered, it calls
  for a no-op: restore, check the channels, verify, write SUMMARY, stop.
- The restore is needed because the branch starts at `3503537`, which lacks all work since 2026-08-13.
  Skipping it would make the PR look like it deletes every later change.

## Verification
- `git rev-parse HEAD^{tree} dfd8d8d^{tree}` → both `dc99dcb8d6d23e6971ed28762fb7511857899a57`.
- Owner channels: `README.md` still has `## Open decisions` with 8 `| Option | Cost |` tables; no `jspdf*` file on disk;
  `git status --short --untracked-files=all` → clean; `main` / `origin/main` = `ef3220e` (2026-06-27);
  `design-system` / `origin/design-system` = `3503537` (2026-08-13); `origin/hardening-pass` = `592e7c3` (2026-07-20).
  Nothing newer than 2026-08-13.
- Verify (`node tools/test.mjs && node tools/check-tokens.mjs && npm --prefix design-system test`), run bare, all green:
  `54 passed, 0 failed`; tokens 22/22, fonts 4/4, and the 4 scan checks across 15 CSS sources all pass;
  vitest `12 passed (12)` files, `31 passed (31)` tests. The prompt's 2-stage Verify is a subset of this, so it passes too.
- Harness `docs/btn-parity-proof.mjs`:
  - `buttons 2488f2d:index.html index.html` → 85 pairs / 17 elements, PASS
  - `segmented 021b966:index.html index.html` → 45 / 9, PASS
  - `toast de07ea8:index.html 10e8f39:index.html` → 5 / 1, PASS
  - `ds-disabled-hover dfd8d8d:design-system/src/styles.css design-system/src/styles.css` → 15 / 3, PASS + 1 undecidable
  - `toast-hit 3d3d5cc:index.html index.html` → 10 pairs, `FAIL — 5` (the expected result). All five `✗` rows are `#toastUndo`.
- A/B: `node -e` sorted the 12-10 shas descending as `["dfd8d8d","73bf331","51c6664","26314ca"]`. Row 1 is the real tip, so HEADS.

## What I did NOT do
- I didn't redo the prompt's token-mapping task. It is already done, as described above.
- I didn't answer any of the 8 open decisions (chip/segmented/input padding, jsPDF vendoring, browser verification,
  disabled-hover, spacing scale, `docs/design-parity.md`). Each one moves pixels or changes the repo's contents,
  so the owner has to make those calls.
- No browser check. Decision 4 (Playwright/DevTools permission) is still open.

## Risk
- None from code: this round changes only `AUTOPILOT.md` and `SUMMARY.md` on top of an exact restore.
- Process risk, unchanged: the runner keeps cutting branches from `3503537` and sending the original contract in the
  prompt. A future round that trusts the prompt over the restored file would redo finished work on a stale tree.
  The integration is blocked on the owner. Answering any entry in `README.md → ## Open decisions` is the only thing that moves it forward.
