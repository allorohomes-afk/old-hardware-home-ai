# 11. How many people can a used home server answer at once?

Measured 3 December 2026. We wanted to know whether our small home setup could be the everyday AI for a whole
household, including the moments when several people ask something at the same time. We sent the same kind of
request to three machines, first from one person, then from two and four people at the same moment, and timed every
answer.

The used tower server with a 2016 graphics card answered four people at once in about 16 seconds in total. The 8 GB
Mac mini answered them one after another, so the fourth person waited about 29 seconds for the first word. The old
desktop running on its CPU alone needed about 14 minutes for a single answer, and we stopped sending anything to it.

## How we tested

- **The request:** the real system prompt of our family chat assistant (its rules and tool descriptions, about
  2,760–2,910 tokens depending on the model's tokenizer), followed by one of four everyday questions: an easy dinner
  with chicken, rice and broccoli; photosynthesis in simple words; three ideas for a rainy Saturday; how to tell a
  coworker politely that they keep interrupting. Up to 300 tokens per answer. "Thinking" was off.
- **People at once:** a small Python script started 1, then 2, then 4 streaming requests at the same instant, one
  question per person, and recorded the time to the first word, the total time and the writing speed for each.
- **The three machines:**

| Machine | Software | Model |
|---|---|---|
| Used Dell PowerEdge T20 tower ($60 used), Pentium G3220 at the time (since swapped, see [findings/08](08-pentium-to-xeon-swap.md)), NVIDIA Quadro P6000 24 GB, driver 580.178.04 | llama.cpp `llama-server` b052049 (CUDA 12.6, built for sm_61) in router mode, 16,384-token context, flash attention on, `--parallel` left at its automatic setting | Qwen3.6-35B-A3B, UD-Q4_K_M, entirely on the graphics card |
| 2023 Mac mini M2, 8 GB | Ollama | Qwen3 4B Instruct (`qwen3:4b-instruct`) |
| 2012 desktop, Intel i3-3240, 16 GB DDR3, no graphics card | Ollama, CPU only | Qwen3 8B (`qwen3:8b`) |

- **Each round ran once.** These are single runs on our own machines. The script asked the same questions in the
  same order every round, so a person whose question had just been asked in the previous round got the server's
  saved copy of the prompt (prompt caching) and started almost at once. We point those rows out below. In real use
  the questions differ, so those rows are a best case.

## The used tower with a graphics card

| People at once | First word (each person) | All answers done | Writing speed per person |
|---:|---|---:|---|
| 1 | 2.7 s | 7.1 s | 55.9 tok/s |
| 2 | 0.1 s (cached prompt), 2.9 s | 9.2 s | 33.2 and 47.7 tok/s |
| 4 | 6.9 s and 6.1 s (cached prompts), 7.2 s, 7.1 s | 16.4 s | 29.3–32.3 tok/s |

With four people, all four answers were written at the same time, at about 30 tok/s each, which adds up to about
125 tok/s for the card. That is more than twice what one person gets alone. The first word took about 7 seconds
because the card was reading two full prompts (at 581 and 415 tok/s) while it started writing the others. One person
alone saw the prompt read at 1,154 tok/s.

We didn't set the number of parallel slots. In this llama.cpp build, leaving `--parallel` on automatic gives four
slots and turns on a unified KV cache, so the four slots share one 16,384-token pool. One long conversation can use
the whole context, but all the conversations running at the same time have to fit in it together. If you set
`--parallel` yourself without `--kv-unified`, the context is split evenly instead, and four slots would get 4,096
tokens each. We read this in the llama.cpp source at that commit; we didn't save the server's startup log from the
test day to confirm it. A bigger context uses more of the card's memory (see the slot warning in
[findings/04](04-speculative-decoding.md)).

## The 8 GB Mac mini

| People at once | First word (each person) | Last answer done | Writing speed |
|---:|---|---:|---:|
| 1 (model not loaded yet) | 14.4 s | 24.7 s | 29.0 tok/s |
| 2 | 0.1 s (cached prompt), 10.7 s | 18.5 s | 28.8–29.0 tok/s |
| 4 | 0.2 s (cached prompt), 10.7 s, 18.2 s, 28.7 s | 38.5 s | 28.2–28.9 tok/s |

The mini answered one person at a time. We didn't check or change Ollama's parallel setting on it. Each person's first word came only after the previous person's answer was
finished, so the wait grew by about 10 seconds per person in line. Writing stayed near 29 tok/s for whoever was being
answered. On the first, cold request, loading the model took 4.7 s and reading the 2,762-token prompt ran at
287 tok/s.

That is fine for one or two people, and the fourth person's half-minute wait is noticeable. The model also matters.
In [findings/07](07-8gb-mac-mini-challenge.md) this same 4B model failed all five of our coding tasks, so we only use
it for quick everyday questions.

## The old desktop on its CPU alone

| People at once | First word | Done | Prompt reading | Writing speed |
|---:|---:|---:|---:|---:|
| 1 (model not loaded yet) | 614 s | 835 s | 5 tok/s | 1.4 tok/s |
| 2 | 0.7 s (cached prompt) and 206 s | 190 s and 254 s | | 1.4 tok/s |

Almost all of the wait was reading the long system prompt at 5 tokens per second. Loading the model took 52 s of
it. In the two-person round the second answer stopped after 69 tokens. We didn't look into why.

An 8B model on this CPU is usable for a short question with a short prompt (see
[findings/01](01-speeds-on-old-machines.md)), but an assistant with a long system prompt is too slow to use, even
for one person.

## What we changed afterwards

The same day, we moved every request that had gone to the old desktop to the tower's graphics card, and soon after
that the adults' everyday questions as well. The Mac mini now answers only when the tower is switched off, plus a
few small models of its own. Nothing goes to the old desktop any more.

## What we'd tell someone serving a household

- **One graphics card that holds the whole model can serve several people at once.** llama.cpp's `llama-server`
  answered four people together, and each one still got about 30 tok/s. A mixture-of-experts model (here 35B in
  size, about 3B working per word) keeps that fast on a 2016 card.
- **Check how your server handles a queue.** Our Mac mini answered one person at a time, so each extra person
  waited for everyone ahead of them. Ollama has its own setting for parallel requests (`OLLAMA_NUM_PARALLEL`), which
  we haven't tested on the mini.
- **A long system prompt is the real cost on a CPU.** Our assistant's prompt is about 2,800 tokens. At 5 tokens per
  second that is over 9 minutes before the first word. Prompt caching helps when the same prompt comes back, as the
  cached rows above show.
- **Size the context for everyone at once.** Whether the slots share one pool or split it evenly, the total context
  has to cover all the conversations you expect to run at the same time.
