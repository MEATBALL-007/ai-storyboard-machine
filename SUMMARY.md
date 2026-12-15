# SUMMARY — round `2026-12-16_0028`

## What I did
- Restored the previous round's tip `4a22644` (`2026-12-16_0018`) as its own commit, because the
  runner again cut this branch from `3503537`. Tree identity confirmed:
  `HEAD^{tree}` = `4a22644^{tree}` = `3b930bd23d9048cc93d6da7badc1dad950881402`.
- Checked all five owner-answer channels. None has an answer (details under Verification).
- Ran the three-stage Verify and all five `docs/btn-parity-proof.mjs` keys. All match the baseline.
- Appended this round's record to `## Next task` in `AUTOPILOT.md` and pointed the restore line at
  `2026-12-16_0028`.

## Why
- The prompt's `## Next task` was **empty**. Per hard rule 5, I followed the Next task in the restored
  `AUTOPILOT.md` and did not invent one. That task says: if no owner decision in
  `README.md → ## Open decisions` has been answered, the round is a no-op (restore, check the five
  channels, verify, write SUMMARY, stop).
- Ranking: `2026-12-16` held 2 tips (`4a22644` `_0018` and `ffa9a4d` `_0008`), and my own ref still
  pointed at `3503537`, so there was nothing of mine to drop. This was a **live** A/B, as `_0018` had
  predicted. `node -e` sorted the shas the way the known-bad `| sort -r` form does and got
  `["ffa9a4d","4a22644"]`. That form would restore the older `ffa9a4d` and throw away `_0018`.
  Result: **TAILS**. Tally: tails 187/283 (187/279).
  `--sort=-committerdate` picked the right tip (`4a22644`, row 1).

## Verification
- `git for-each-ref --sort=-committerdate`: row 1 = `4a22644` `auto/…/2026-12-16_0018` (local and `origin/` agree).
- Channel 1: `grep -c "| Option | Cost |" README.md` → `8`, and `grep -c "If you answer:" README.md` → `8`.
  The two counters agree, so nothing was answered.
- Channel 2: `git ls-files | grep -ic jspdf` → `0`.
- Channel 3: `main` = `ef3220e` (unchanged).
- Channel 4: `git status --short --untracked-files=all` → clean.
- Channel 5: the newest non-`auto/*` ref is `design-system` / `origin/design-system`, dated 2026-08-13.
- `node tools/test.mjs` → `54 passed, 0 failed`.
- `node tools/check-tokens.mjs`:
  - tokens 22/22
  - fonts 4/4
  - derived colours / font weights / radius / font-family: all clean across 15 CSS sources
- `npm --prefix design-system test` → `12 passed (12)` files, `31 passed (31)` tests.
- Harness:
  - `buttons 2488f2d:index.html index.html` → PASS, 85 pairs / 17 elements
  - `segmented 021b966:index.html index.html` → PASS, 45 / 9
  - `toast de07ea8:index.html 10e8f39:index.html` → PASS, 5 / 1
  - `ds-disabled-hover 4a22644:design-system/src/styles.css design-system/src/styles.css` → PASS, 15 / 3, plus 1 undecidable rule
  - `toast-hit 3d3d5cc:index.html index.html` → `FAIL — 5 declaration(s) differ` across 10 pairs. This is the expected result.
    All five `✗` rows are `#toastUndo` (`(base)`, `:hover`, `:disabled`, `:disabled:hover`, `:focus`),
    and none is `#toast`.

## What I did NOT do
- I did not answer any of the eight open decisions, did not touch any CSS, and did not pick up fallback work.
  The restored contract says that work is exhausted and every remaining gap needs the owner.
- I did not retry the browser MCPs (decision 4: they are permission-blocked).

## Risk
- None introduced. The only changes are documentation: this SUMMARY and a status block in `AUTOPILOT.md`.
- The stall continues. Every acceptance criterion still open is blocked on owner decisions 1–7 in
  `README.md`. More rounds cannot unblock them; a person has to answer.
- The runner bug persists: branches are still cut from `3503537`. The next round on 12-16 will face 3
  tips, with `ffa9a4d` as the comparand.
