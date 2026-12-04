# Mac mini 8 GB challenge: raw results (1–2 Dec 2026)

`results.jsonl` holds every row behind [findings/07](../../../findings/07-8gb-mac-mini-challenge.md), one JSON object per
line, from a 2023 Mac mini M2 with 8 GB. llama.cpp `llama-server` b12912 on macOS 26.4.

- `model`: the contender. `task`: `speed-short`, `speed-2k`, `speed-8k` (timing runs, `run` 1–3), `1-bugfix` to
  `5-tool-call` (the coding tasks), or `machine` (memory, swap and SSD totals for that model's whole session).
- `ttft_s`: seconds to the first word. `tok_s`: writing speed. `prompt_n` and `prompt_tok_s`: prompt length and reading
  speed. `out_n`: tokens written. `wall`: seconds for the whole request. `ssd_read_gb`: SSD reads during the request.
- `ok`: whether a coding task passed (`null` where the run failed before grading). `at`: local time.
- `note`: what the grader saw. The coding tasks use our own project files, so their notes have been rewritten as plain
  descriptions ("the fixed code gave the wrong output"); file names and code are left out. Every number is unchanged.

The small models ran in two sessions, so they have six timing rows per prompt; the big models have three.
