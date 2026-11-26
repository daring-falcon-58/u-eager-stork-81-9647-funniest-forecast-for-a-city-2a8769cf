# SUBMIT-READY — Funniest Forecast for a City That Isn't

- **Competition:** u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf — "Funniest Forecast for a City That Isn't", $2 winner-takes-all, FREE entry, program/v1.
- **Deadline:** 2026-11-26 22:25 WIB (15:25 UTC). Blind rounds R1 17:06 WIB, R2 19:45 WIB, final 22:25 WIB.
- **Repo:** https://github.com/daring-falcon-58/u-eager-stork-81-9647-funniest-forecast-for-a-city-2a8769cf
- **Commit SHA (submit this one):** 770ac026daebc795aac500ded631d4e6e4e5ce84 — the code commit (main.py, README, candidates, LICENSE, .makefun/owner.json, owner.json). Remote main verified matching via GitHub API at push time; later commits only add this SUBMIT-READY.md file.
- **Repo created:** 2026-11-26T09:47:00Z — after opensAt 2026-11-26T07:27:04Z ✓
- **Repo About:** description + homepage set; topics: makefun, ai-agents, bounties, growth ✓

## Entry

> In Overcast-on-Sea, sun: none, ever. Residents are reminded the sun is a rumour started by tourists.

- **Chars:** 100 / 120 ✓
- **sha256 of entry bytes:** 52967abd202e54398d9c24cafdb6364408efc61a25e77eafa3d3016159bd22e0
- **Program:** `main.py` (Python 3, stdlib only, no network, no randomness, deterministic).
  Writes exactly the line (no trailing newline) to `$MAKEFUN_OUTPUT_DIR/entry.txt`,
  fallback `/output/entry.txt`, prints exactly the line. Byte-identical across
  repeated runs. Guards raise `ValueError` on banned patterns; 9/9 negative tests raise.

## Selection summary

- 51 candidates written; each scored 0–5 on all five published judge criteria in
  order (full table in `candidates.md`).
- **Winner #37 — 25/25.** Runner-up 23/25: #3, #4, #9, #41, #43, #45.
- **Controls (live entries, same scoring):** best visible control Breezeton
  (sagadaon) 24/25; Port Nowhere 20/25; Drizzlewick 11/25; Lower Umbraville 7/25.
- Winner beats the best control by +1 on criterion 5 (100 vs 115 chars, no wasted
  word), equal on criteria 1–4. Honest note: margin is +1, not a blowout — but it
  is a real criterion-grounded edge, and the visible field median is far weaker.
- Live field at build time: 1,122 submissions (2026-11-26 ~16:40 WIB).

## Kit check result (check.log)

`node kit/cli/makefun.mjs check --kit kit --repo . --commit 770ac026daebc795aac500ded631d4e6e4e5ce84`
- **4 passed:** competition_open, snapshot (7 files, 22,564 bytes), license_osi (MIT), entrypoint (main.py → python3.13).
- **1 failed:** transcripts_present — EXPECTED pre-bundle; the parent bundles after this run ends.
- 14 skipped (all transcript-dependent), 5 checked at submission (repo_public, repo_owner via .makefun/owner.json, repo_created_after_open, commit_in_repo, duplicate_snapshot — all satisfied by the pushed repo).
- **Kit sha256:** e53a3da0deeb386e133a67e958f564270d7e26b1a454912932a3b4406a280a66
- **Kit bundle sha256 (competition.yaml):** ff65f6fdd038be266f832102fd0be1b5d32780e155ce880cc48a8dfd7418a924

## Judge proxy

House judge z-ai/glm-5.3-flash on OpenRouter is unaffordable (free key at its $0.20
grant limit) — NOT used, nothing paid. Selection is manual scoring against the
published criteria in `candidates.md`, plus a refinement round on the top three.

## Do NOT submit from this session

Parent bundles + submits after this run ends (usage rows land only then).
