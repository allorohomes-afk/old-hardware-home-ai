# 07. Which model should an 8 GB Mac mini run?

Measured 1–2 December 2026 on a 2023 Mac mini M2 with 8 GB of memory. **Every raw result is in [`bench/results/mini-challenge/`](../bench/results/mini-challenge/)**, so you can check any number here. **Short answer: IBM Granite 4.0 H-Tiny.** It
passed 4 of our 5 coding tasks and stayed quick on long prompts. Models bigger than the mini's memory did pass tasks,
but at 0.2–1.6 tokens per second, which is too slow to use.

## How we tested

- **Runtime:** llama.cpp `llama-server` build b12912 on macOS 26.4, using the Apple GPU (Metal). 20,480-token
  context, flash attention on, the conversation memory (KV cache) stored at 8 bits (`-ctk q8_0 -ctv q8_0`), one
  request at a time. "Thinking" off for every model that has it; gpt-oss on its lowest reasoning setting.
- **Speed:** three prompts: a short question, notes of about 2,300 tokens to summarize, and a 10,000-token code file
  to explain. We timed how long until the first word appeared and how fast the answer was written (a token is
  roughly ¾ of a word).
- **Five small coding tasks**, the same ones we use on our other machines: fix a bug, add a feature, refactor across
  files, answer a question about a 17,000-token file, and make one correct file-edit tool call. Each answer was
  checked automatically. A task passes only if the result works.
- **Each model ran alone**, with every other model unloaded first.
- **The numbers are noisy.** The mini always moved 3–6 GB into swap while a model was loaded, because macOS and its
  background services need memory too. The small models ran in two separate sessions, so their speeds are shown as
  the range across six runs. The two big models ran three times each.
- **One machine.** This is our mini, not a survey.

## Models that fit in 8 GB

| Model | File size | Writing speed, short question | First word, ~2,300-token prompt | First word, ~10,000-token prompt | Tasks passed | Swap used |
|---|---:|---:|---:|---:|---:|---:|
| **IBM Granite 4.0 H-Tiny** (Q4_K_M) | 4.2 GB | 13–32 tok/s | 7–31 s | 22–122 s | **4 of 5** | 4.2–4.3 GB |
| Liquid AI LFM2-8B-A1B (Q4_K_M) | 5.0 GB | 16–69 tok/s | 8–29 s | 32–120 s | 3 of 5 | 2.5–2.9 GB |
| Qwen3 4B Instruct (Q4_K_M) | 2.5 GB | 20–30 tok/s | 11–68 s | 60–224 s | 0 of 5 | 5.7–6.3 GB |

Granite missed only the 17,000-token file question. LFM2 was the fastest writer on short questions but also missed
the refactor, and its speed jumped around more on long prompts. Qwen3 4B, the small model we had been using for quick
answers, failed all five tasks and slowed down badly on long prompts.

In the better of the two sessions, Granite wrote 25–34 tok/s on the long prompts and showed its first word after 7–8 s
on the 2,300-token prompt and 22–25 s on the 10,000-token one. Those times show what the mini can do when little else
is competing for memory.

## Models bigger than 8 GB

| Model | File size | Writing speed | First word, ~2,300-token prompt | First word, ~10,000-token prompt | Tasks passed | Read from the SSD |
|---|---:|---:|---:|---:|---:|---:|
| OpenAI gpt-oss-20b (MXFP4) | 12.1 GB | 0.2–0.3 tok/s | 4.5–5.1 min | 16.5–17.6 min | 4 of 5 | about 4,000 GB |
| Qwen3 30B-A3B Instruct 2507 (Q2_K) | 11.3 GB | 0.6–1.6 tok/s | 1.8 min | 7.4–7.6 min | 4 of 5 | about 1,900 GB |

Both models load. llama.cpp maps the file and the operating system pages it in from the SSD as it's needed. Both gave
good answers, but slowly enough that a single coding task took 1–35 minutes. Over the whole test the mini read
about 4 terabytes from its SSD for gpt-oss and about 1.9 terabytes for Qwen3 30B. Reading doesn't wear an SSD the way
writing does, but the mini is busy for the whole time.

**A model has to fit in memory to be usable on a Mac.** On a PC with a graphics card, llama.cpp can split a large
model between the card and the CPU. On a Mac the CPU and GPU share the same memory, so there is nothing to split into.

## A model that wouldn't run: Strata Inkling-2-Mini

We also tried Strata's Inkling-2-Mini (SQ-10, 10.5 GB), because on our tower server Strata runs models much bigger
than the graphics card by streaming the model's experts from the SSD. On the Mac it loaded and then refused every
request. The Mac version of Strata's engine needs the whole model inside the memory the GPU is allowed to use, which
is about 5.3 GB on an 8 GB Mac. It can't stream from the SSD there. This doesn't mean Strata is bad on Macs. It means
it needs a Mac with enough memory for the whole model.

## What we'd tell someone with an 8 GB Mac

- **Use a small mixture-of-experts model.** Granite 4.0 H-Tiny (about 7B in size, about 1B working at a time) was the
  best mix of right answers and speed. LFM2-8B-A1B is a fast second choice.
- **Don't run models bigger than your memory.** They load and they can be right, but at under 2 tokens per second.
- **Close what you can.** The mini's speeds were best in the session where less was running beside the model.
- **Pick the model by testing it on your own tasks.** The model we'd been using for quick answers (Qwen3 4B Instruct)
  looked fine for chat, and it failed every coding task we gave it.
