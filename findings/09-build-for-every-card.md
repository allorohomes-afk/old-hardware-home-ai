# 09. Build llama.cpp for every graphics card you own

**Measured 2026-12-13 (night).** One of our llama.cpp builds had been compiled for a single card, a 2015 GTX Titan X.
Two other cards, a 2016 Quadro P6000 and a 2019 GTX 1650, ran that same build. They worked, but the P6000 read prompts at less
than half the speed it could, and the 1650 at less than a third. Rebuilding with all three cards' chip families fixed it, and a 27B coding
model on the P6000 started answering in half the time.

## What went wrong

NVIDIA cards come in families, and llama.cpp's graphics code is compiled for the families you list when you build it
(the `CMAKE_CUDA_ARCHITECTURES` setting). Our build listed only the Titan X's family (Maxwell, "52").

| Card | Year | Family | Code number |
|---|---|---|---|
| GTX Titan X, 12 GB | 2015 | Maxwell | 52 |
| Quadro P6000, 24 GB | 2016 | Pascal | 61 |
| GTX 1650, 4 GB | 2019 | Turing | 75 |

A card from a newer family can still run code made for an older one. The driver translates it when the program
starts, so nothing fails and nothing warns you. The translated code can't use the newer chip's faster instructions,
though. Our notes from an earlier check say the P6000 lost its fast instructions for packed 8-bit math this way, and
that math is what llama.cpp uses to read prompts with Q4 and Q8 models.

The fix was one build setting:

```
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release -DGGML_CUDA=ON -DCMAKE_CUDA_ARCHITECTURES="52;61;75" \
  -DGGML_NATIVE=OFF -DGGML_AVX2=ON -DGGML_FMA=ON -DGGML_F16C=ON -DGGML_BMI2=ON -DLLAMA_CURL=OFF
cmake --build build -j 12 --target llama-server llama-bench llama-cli
```

## Results: a small model on each card

Qwen3-4B-Instruct-2507, Q4_K_M, the whole model on one card, `llama-bench -t 4 -ngl 99 -p 256,2048 -n 96 -r 3`.
"Reading" is how fast the card takes in a prompt; "writing" is how fast it produces the answer. Both are in tokens
per second.

| Card | Reading 256 tokens: before → after | Reading 2,048 tokens: before → after | Writing: before → after |
|---|---:|---:|---:|
| Titan X | 467 → 462 | not kept → 510 | 48.5 → 46.3 |
| P6000 | 650 → **1,587** (2.4×) | 768 → **1,406** (1.8×) | 74.5 → 78.5 |
| GTX 1650 | 51 → **168** (3.3×) | not kept → 147 | 36.9 → 39.3 |

The Titan X barely moved, which is what you'd expect: its code was in the build all along. Writing changed little on
any card, because writing speed depends mostly on how fast the card's memory is, and the build can't change that.
Prompt reading is heavy math, and that's where the missing instructions hurt. The 1650 drew up to 68 W in this test.

## Results: a 27B coding model on the P6000

This is where it mattered day to day. We run a 27B coding model (Qwen3.8-27B, Q4_K_M, with its picture reader) on
the P6000 for a small family chat server, with one user slot and a 32,768-token window. When we moved it to the new
machine, it had lost the right build and two settings we had used before: an 8-bit memory cache for the conversation
(`q8_0`), and MTP, the model's built-in guesser that lets it write a few words per step (see
[findings/04](04-speculative-decoding.md)). Flash attention had also been left on its automatic setting, and we
now turn it on.

We timed three setups with the same three prompts, one request each.

| Setup | ~900-token prompt: first word / writing | ~6,700 tokens | ~13,400 tokens |
|---|---:|---:|---:|
| Old build (Titan-only), no MTP, normal cache | 8.1 s / 14.0 tok/s | 55 s / 13.5 | 115 s / 13.1 |
| New build + MTP + flash attention + 8-bit cache | 4.5 s / 19.7 | 29 s / 21.7 | 61 s / 20.4 |
| Same, plus `-b 2048 -ub 1024` | **4.1 s / 20.6** | **28 s / 22.0** | **60 s / 21.5** |

The wait for the first word was cut roughly in half at every prompt size, and writing went from about 13–14 to
20–22 tokens a second. The model's guesser had 50–63% of its guesses accepted. The model and its picture reader used
about 19.8 GB of the card's 24 GB.

The settings for llama-server were:

```
-c 32768 --parallel 1 -fa on -ctk q8_0 -ctv q8_0 --spec-type draft-mtp -b 2048 -ub 1024
```

## Limits of this test

- **The "before" numbers for the small model come from our notes.** We didn't keep the raw files from the
  December 12 runs, so they have no spread, and two cells are missing. The "after" numbers are each three runs, and
  the runs were very close to each other (the P6000's largest spread was about ±23 on 1,587).
- **The two builds were different versions of llama.cpp.** The old Titan-only build was version b052049 (November 22).
  The new one was 620d2225c (October 15), 957 changes older. So the speed-up came from the build setting even
  though the code itself was older. An earlier check in our notes, with the same version both ways, pointed the same
  way: a fine-tuned version of the 27B model read prompts at 268 tok/s with a Pascal build and 130 tok/s with the Titan-only one. We no
  longer have the raw files for that check.
- **The 27B rows change several things at once.** Between the first two rows, the build, the flash attention setting
  (automatic to on), the cache type and MTP all changed, so we can't say how much each one did. Only the last step (`-b 2048 -ub 1024`) changed a
  single thing, and it was a small gain. Each prompt size ran once, and the answers were short (59–73 tokens).
- **The cards were in two machines.** The Titan X and the P6000 were in a Ryzen 5 5600X3D desktop; the GTX 1650 was
  in our used Dell T20 tower ($60) with a Xeon E3-1241 v3. With the whole model on the card, the CPU matters little,
  but the 1650 row isn't a same-machine comparison.
- **The GTX 1650 may have more to give.** With the new build, llama.cpp printed a message suggesting that cards like
  the 1650, which have no tensor cores, can run faster with a build that uses the Pascal code
  (`CMAKE_CUDA_ARCHITECTURES=61-virtual;80-virtual` and `GGML_CUDA_FORCE_MMQ`). We haven't tried that on the 1650. On
  the P6000, forcing that code path measured the same as the normal build.

Software: llama.cpp 620d2225c (new) and b052049 (old), CUDA 12.8.1 for the new build, NVIDIA driver 580.196.07
(the proprietary one) on Ubuntu 24.04. In the small-model runs, flash attention was left on automatic. The small
model file's sha256 starts with `3605803b` and ends with `c67e597`.

## What to do

If you build llama.cpp yourself and have more than one NVIDIA card, or you move a build from one machine to another,
list every card's code number in `CMAKE_CUDA_ARCHITECTURES`. NVIDIA's "CUDA GPUs" page lists the number for each card
(a Titan X is 5.2, so you write 52). When you start llama.cpp, it prints each card's number as "compute capability",
which makes it easy to check. If you build on the machine itself with no list, llama.cpp picks the cards it can see,
so a card you add later won't be in it. Prebuilt releases already include code for many families.
