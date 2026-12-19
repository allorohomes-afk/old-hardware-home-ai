# 12. Picking a coding model for a 2016 graphics card

Measured 9 and 10 December 2026 on our used Dell PowerEdge T20 tower server (bought for $60), with a follow-up on
15 and 16 December. **The official Qwen3.8-27B at Q4_K_M, with its built-in MTP guesser on, passed all six of our
coding tasks on a Quadro P6000 alone and wrote 18–33 tokens per second.** The bigger Q6_K version of the
same model also passed all six, but it needed a second card and wrote at a third to a half of the speed. Our six tasks are
a very small test, so read the pass counts as a rough sign and the speeds as the firmer result.

## The machine

- Dell PowerEdge T20 with a used Intel Xeon E3-1241 v3 (see [findings/08](08-pentium-to-xeon-swap.md)), 31 GB of
  DDR3 usable, Ubuntu 24.04, NVIDIA driver 580.196.07, CUDA 12.6.
- **Quadro P6000** (Pascal, sm_61, 24 GB), power-capped at 200 W for these runs.
- **GTX Titan X** (Maxwell, sm_52, 12 GB) as a second card for the models that did not fit on the P6000.
- The model files loaded from a hard drive, which matters for one of the results below.

## How we tested

- **llama.cpp `llama-server`, commit b052049**, in two builds: one for the P6000 only (sm_61), and one with sm_52 added
  and AVX2 on, so the Titan X could take part in the two-card runs.
- Flags shared by every run: `-c 65536 -np 1 -fa on -ctk q8_0 -ctv q8_0 --jinja --reasoning-budget 0`. Thinking was off
  for every model. The three Qwen3.8 runs also used a custom agent chat template and the model's f16
  vision file (`--mmproj`). The MTP runs added `--spec-type draft-mtp`.
- **Speed:** three prompts (a short question, about 2,000 tokens, about 8,000 tokens), each sent three times. We report
  how fast the answer was written, and how fast the prompt was read on the first send only. On the second and third
  sends llama.cpp reused the prompt it had already read, so those reading numbers mean nothing.
- **Six small coding tasks**, the same set behind [findings/07](07-8gb-mac-mini-challenge.md) plus one picture task:
  fix a bug in a JavaScript file (checked by running it with Node), add a feature to a Python file (checked with
  hidden tests), refactor across two files, answer a question about a file of about 17,000 tokens, make one correct
  file-edit tool call, and describe a picture (scored by how many expected details it names). Each answer was checked
  by a script. A task passes only if the result works.
- **Each model ran once, alone,** with our other jobs on both cards paused first (about 600 MiB stayed in use on the
  P6000). One run per model is thin. A model
  that fails one task here might pass it on another day, and the other way round.

## Results: six coding tasks

| Model | Quant | Cards | MTP | Tasks passed | What failed |
|---|---|---|---|---:|---|
| Qwen3.8-27B, official (bartowski GGUF) | Q4_K_M | P6000 alone | on | **6 of 6** | none (picture: 7 details) |
| Qwen3.8-27B, official (bartowski GGUF) | Q6_K | P6000 + Titan X | off | **6 of 6** | none (picture: 7 details) |
| Qwen3.8-27B community uncensored fine-tune (TBrill NEO-CODER-MAX MTP) | Q4_K_M | P6000 alone | on | 5 of 6 | refactor (picture: 6 details) |
| Qwen3-Coder-Next 80B-A3B | Q4_K_M | P6000 + Titan X + system RAM | off | 4 of 5 | tool call (no vision, so no picture task) |

The fine-tune was the coding model we were already running. Its refactor failed because the grader found no file
blocks in its answer. In an earlier run of the same tasks on 27 November, this model passed the refactor after we made
the grader accept its output format, so this one failure may be about format rather than code. We did not re-grade it
by hand. Qwen3-Coder-Next read the file again with `read_file` when the task asked for one edit call.

## Results: speed

| Model | Writing, speed prompts (tok/s) | Writing, during the six tasks (tok/s) | Reading, first send, ~2k / ~8k prompt (tok/s) | P6000 memory used (MiB) |
|---|---:|---:|---:|---:|
| Qwen3.8-27B Q4_K_M, P6000 alone, MTP | 18.1–20.6 | **22.2–32.9** | 257 / 233 | 21,644 |
| Fine-tune Q4_K_M, P6000 alone, MTP | 15.5–21.3 | 23.3–32.8 | 254 / 230 | 21,208 |
| Qwen3.8-27B Q6_K, two cards, MTP off | 9.3–10.1 | 8.9–10.0 | 215 / 245 | |
| Qwen3.8-27B Q6_K, two cards, MTP on (speed only) | 11.9–15.2 | not run | 198 / 203 | |
| Qwen3-Coder-Next Q4_K_M, two cards + RAM | 13.2–23.3 | 18.1–23.7 | 23 / 143 | |

Three things stand out.

1. **The Q4_K_M on one card matched the Q6_K on two cards on every task, at about twice the speed or more.** The
   Q6_K splits across both cards, and the older Titan X holds the whole model back. Turning on MTP for the Q6_K helped
   (9.3–10.1 rose to 11.9–15.2 tok/s), but it stayed well behind the Q4_K_M on the P6000 alone.
2. **MTP gave more on the coding tasks than on the speed prompts.** Both MTP models wrote 22–33 tok/s while answering
   the tasks, against 15–21 tok/s on the speed prompts. Our guess is that code edits repeat a lot of the text they were
   given, so the built-in guesser is right more often; we did not log the accepted-guess counts in this run. The Q6_K
   without MTP wrote at the same speed in both cases.
3. **Qwen3-Coder-Next's reading numbers are unreliable.** Part of the model sat in system RAM and was paged in from
   the hard drive while it ran, so prompt reading fell to 23 tok/s on the 2k prompt. Its first short answer was written
   at 3.9 tok/s for the same reason, which is why that run is left out of the table. On a fast SSD it would likely do
   better, but we have not measured that.

## Follow-up: a 35B MoE model as the coder

A week later we compared the Q4_K_M 27B against a general chat model, **Qwen3.6-35B-A3B (Unsloth UD-Q4_K_M)**, as the
coding model behind Claude Code on the same P6000 alone. A mixture-of-experts model like this one only uses about 3B of
its weights for each token, so it can be much faster than a dense 27B model. These runs used a later llama.cpp build
than the tables above (sm_52, sm_61 and sm_75), and we did not record its commit.

| Model on the P6000 alone | Context | Reading (tok/s) | Writing (tok/s) | One small fix through Claude Code |
|---|---:|---:|---:|---|
| Qwen3.8-27B Q4_K_M, MTP | not recorded | 230 | 28 | 3 of 3 passed |
| Qwen3.6-35B-A3B UD-Q4_K_M | 32k | about 900 | 55 | 3 of 3 passed, 14–32 s each |

The 27B's time on the small fix was 196 s, but that included swapping the model in from the hard drive, so it isn't
comparable with the 35B's 14–32 s. With prompts of about 2,000 and 8,700 tokens and a 300-token answer, the 35B read at 965–999 tok/s and wrote at
51–52 tok/s. At a 128k context with the KV cache at 8 bits it still fit on the P6000 alone (23.4 GB) and read at 825
and wrote at 54 tok/s. The 27B slows more as its context fills: after reading a 24,000-token prompt it wrote at 17.8
tok/s at a 32k context and 15.9 tok/s at a 64k context.

In the 27 November run of the same six tasks, the 35B MoE also passed 6 of 6, writing at about 56 tok/s. That was one
run on the P6000 alone, with llama.cpp's sm_61 build, a 32k context, an 8-bit KV cache, flash attention and thinking
off. So on our small test the two models passed the
same tasks, and the 35B was about twice as fast at writing and about four times as fast at reading. We now use the 35B
as our everyday coding model and keep the 27B for comparison.

## What we'd tell someone with a similar card

- On a single 24 GB Pascal card, try **Q4_K_M with MTP** before reaching for a bigger quant on two cards. On our tasks
  it lost nothing, and the speed difference was large.
- If your model ships with an MTP head, turn it on and check that the server reports accepted guesses (see
  [findings/04](04-speculative-decoding.md)). Keep `-np 1` at long contexts.
- A 35B mixture-of-experts model that fits on the card can beat a dense 27B coder on speed by a wide margin, and on our
  six tasks it matched it.
- Keep model files on an SSD if you can. Every model swap from our hard drive took minutes, and a model that spills
  into system RAM reads prompts very slowly from a hard drive.

## Limits

Six tasks, one run per model, one machine. The 27B results come from 9 and 10 December and the 35B speeds from 15 and
16 December, on different llama.cpp builds. The raw logs for the 9–10 December runs are kept; the per-task output
files from those runs were on a drive we have since rebuilt, so only the summary logs remain. The 35B numbers come from
our lab notes, where the raw files were not kept.
