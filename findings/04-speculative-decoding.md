# 04. Speculative decoding on a slow CPU

**Status: the laptop test below didn't measure what we meant it to, and the laptop has been out of service since, so
its rerun is still pending. On a graphics card, speculative decoding now works for us: see the update at the end.**

## The idea

A small "helper" model guesses the next few words, and the big model checks the guesses in one go. On fast
machines whose bottleneck is memory, this can double the speed. The question was whether it helps on an old CPU
whose bottleneck is raw computing power.

## What we ran

- 2013 laptop, AMD A10-5750M, 8 GB, llama.cpp build b11669.
- Big model: Qwen3 8B (Q4_K_M). Helper: Qwen3 0.6B (Q4_K_M).
- Rounds: the big model alone; with the helper guessing 4 words; guessing 8 words; and "n-gram" guessing (no
  helper, it reuses patterns from the text so far).

| Round | Writing tok/s | Clock | Max CPU temp |
|---|---:|---:|---:|
| Big model alone | 1.32 | 2,489 MHz | 82 °C |
| + helper, 4 guesses | 1.32–1.33 | 2,488 MHz | 84 °C |
| + helper, 8 guesses | 1.32–1.33 | 2,489 MHz | 84 °C |
| n-gram guesses | 1.32 | 2,489 MHz | 85 °C |

## Why we don't trust this yet

Every round came out the same, and the server reported **no guesses at all**. In llama.cpp b11669, loading a
helper model with `-md` is not enough: speculation stays off unless you also pass `--spec-type draft-simple`.
(The older `--draft-max` flag was removed; it's now `--spec-draft-n-max`.) Our first run missed that, so the
helper rounds were really "big model alone" three times.

`tools/spec-test.sh` has the corrected flags and prints how many guesses were accepted, so a rerun will show
whether speculation was really on.

## What we expect

On a CPU this slow, checking the guesses costs nearly as much as writing the words, so we expect little or no
gain, possibly a loss. But that's a prediction, not a measurement, and we'll replace it with real numbers.

## Takeaway for now

If you try this yourself: **check that the server reports accepted guesses** (`draft_n_accepted` in the
`/completion` timings). If it doesn't, speculation isn't running, whatever your flags say.

## Update, 26–30 November 2026: it works on a 2016 graphics card

We got speculative decoding running on our used tower server's **NVIDIA Quadro P6000** (Pascal, 2016, 24 GB), with a
27B coding model built on Qwen3.8 that ships with its own **MTP** head (multi-token prediction: the model carries a
small built-in "guesser", so no separate helper model is needed).

- llama.cpp build b052049, `--spec-type draft-mtp`, q8_0 KV cache, one slot (`--parallel 1`), 128k context,
  Q4_K_M weights, about 22.9 GB of the card's memory.

| Round | Writing tok/s | Guesses accepted |
|---|---:|---:|
| MTP off | 13.2–14.5 | – |
| MTP on | **21.7–27** | 69–93% |

That's roughly **1.5–2× faster writing**, measured over several coding requests across those days (the ranges are
across different requests, not repeated runs of one prompt, so the exact gain depends on what you ask).

Two things we learned:

1. **Check the accepted count**, as above. With MTP really on, the server's timings show `draft_n` and
   `draft_n_accepted`; ours accepted 118–277 of 171–315 guesses per request.
2. **Keep one slot at long context.** With llama.cpp's default of 4 parallel slots at 128k context, the extra
   memory overflowed the card and writing fell to **5–6 tok/s**, slower than with MTP off. `--parallel 1` fixed it.

This doesn't answer the original question (does it help on a slow CPU?). That still needs the laptop rerun with
`tools/spec-test.sh`. We'll update this page when it's done.
