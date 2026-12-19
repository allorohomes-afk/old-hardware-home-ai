# Old Hardware, Home AI

**Run your own private AI at home on computers people are throwing away.**

This is a working notebook from a family home lab. We run local AI models (chat, coding help, homework help)
on a mix of old machines: a 2012 all-in-one desktop, a 2013 laptop, a used tower server, and a couple of newer
laptops for comparison. No cloud subscription, no data leaving the house, and nothing here needs a graphics card.

We publish what we measure, including what **didn't** work, so you can skip our mistakes. Everything here is
free and open source.

## Our mission

Powerful AI shouldn't depend on money for new hardware or monthly subscriptions. We want families at every income
level, in the US and around the world, to be able to run a private AI at home on computers they already have, or
can get for very little. So we test cheap and old machines, measure everything, and publish all of it, including
what fails.

## Who this is for

- You have an old PC or laptop (roughly 2012 or newer) and want a private AI assistant at home.
- You can't or don't want to pay for a new GPU, a cloud subscription, or a new computer.
- You're comfortable typing commands, or willing to learn.

## What we found so far

| Finding | Short version | Details |
|---|---|---|
| Old desktops are usable | A 2012 Intel i3 with 16 GB RAM wrote **6–11 tokens per second** (roughly 5–8 words) with small modern models: about reading speed. | [findings/01](findings/01-speeds-on-old-machines.md) |
| Pick the model before the hardware | IBM Granite 4.0 H-Tiny (7B in size, only ~1B working at a time) wrote about **1.7× faster** than Llama 3.2 3B on the same machines, and held its speed far better in long chats. It needs more RAM (about 7 GB). On a 2013 8 GB laptop, Granite and Liquid AI's LFM2-8B-A1B (same idea) wrote 4.6 and 5.1 tok/s against 1.0 for a regular 8B model; in long chats Granite held up better (2.5 vs 1.5 tok/s at 16k tokens). The old-desktop comparison is being rerun under identical conditions. | [findings/01](findings/01-speeds-on-old-machines.md) |
| Old AMD laptops have a RAM trap | Many 2012–2014 AMD laptops only see **half** of a modern 8 GB stick. Check the chip count before you buy. | [findings/02](findings/02-ram-trap-old-amd-laptops.md) |
| Cooling won't make a locked laptop faster | Our 2013 laptop's turbo boost is locked off in firmware; it holds 2.5 GHz under load at 82–85 °C either way. | [findings/03](findings/03-laptop-boost-locked.md) |
| Check speculative decoding is really on | Our first laptop test showed no gain, but the server wasn't actually guessing (a flag changed in llama.cpp). On a 2016 graphics card it now works: a 27B model with its own MTP guesser wrote **22–27 tok/s instead of 13–14.5**. The laptop rerun is still pending. | [findings/04](findings/04-speculative-decoding.md) |
| Used servers: RAM, battery, CPU | Our used tower server's RAM had come loose in shipping, its BIOS battery was dead, and its CPU turned out to be a Pentium with no AVX. Check all three. | [findings/05](findings/05-used-server-first-boot.md) |
| A used Xeon is a cheap, big upgrade | Swapping that Pentium for a used Xeon E3-1241 v3 made prompt reading on the CPU **18× faster** and one full request **21× faster** (314 s → 14.6 s). Writing only got 4× faster before it hit the memory's speed limit, and the old software had to be rebuilt to use the new chip. | [findings/08](findings/08-pentium-to-xeon-swap.md) |
| An 8 GB Mac needs a model that fits | On a 2023 Mac mini M2 with 8 GB, IBM Granite 4.0 H-Tiny passed **4 of 5** coding tasks and wrote 13–32 tok/s. Models bigger than memory (gpt-oss-20b, Qwen3 30B-A3B) passed tasks too, but at **0.2–1.6 tok/s**. | [findings/07](findings/07-8gb-mac-mini-challenge.md) |
| Power is cheap | An old tower server should idle around 25–35 W, about **$35–45 a year** (estimate, measurement pending). | [findings/06](findings/06-power-draw.md) |
| Build for every card you own | A llama.cpp build made for only one card ran on our other two cards at a fraction of their speed. Rebuilt for all three chip families, a 2016 Quadro P6000 read prompts **2.4× faster** and a GTX 1650 **3.3× faster**, and a 27B coding model started answering in half the time. | [findings/09](findings/09-build-for-every-card.md) |
| A Tesla M60 is two 8 GB cards | The M60 shows up as two separate 8 GB GPUs. Split across both halves, one model wrote **1.6–1.7× faster** than on one half, and a 4B chat model stayed usable for up to four people at once. It ran in our old T20 without Above 4G Decoding. | [findings/10](findings/10-tesla-m60-two-gpus-one-card.md) |
| One used server can answer a household | The used tower with a 2016 graphics card answered **four people at once in about 16 seconds** in total. An 8 GB Mac mini answered them one after another (the fourth waited ~29 s for the first word), and an old CPU-only desktop needed ~14 minutes for one answer. | [findings/11](findings/11-serving-a-household.md) |
| Pick the coding model for the card | On a P6000 alone, the official Qwen3.8-27B at Q4_K_M with MTP passed **all six** of our small coding tasks at 18–33 tok/s. The larger Q6_K also passed all six but needed a second card and wrote at a third to half the speed. | [findings/12](findings/12-coder-bake-off-p6000.md) |
| New card vs used card for pictures and video | An RTX 5060 Ti 16 GB made SDXL Turbo pictures **3–4.5× faster** than a used P6000 and Wan 2.1 video clips **15–17× faster** (85 s vs 24.5 min). For still pictures the P6000 is still quick enough for everyday use. | [findings/13](findings/13-rtx-5060-ti-vs-p6000.md) |

## Standing on shoulders

Everything here runs on other people's free and open-source work. [Projects we stand on](PROJECTS-WE-STAND-ON.md)
lists what we used, what it did for us, and how to support it.

## What's in here

- `findings/`: one page per thing we learned, with the numbers.
- `kits/headless-ubuntu-autoinstall/`: build a USB stick that installs Ubuntu Server on a spare PC with **no
  screen, keyboard or mouse**, ready for SSH. **Status: the install and first boot work; a bug we found at first
  boot is fixed, and the fix awaits a full reinstall test** (see [findings/05](findings/05-used-server-first-boot.md)).
- `kits/pascal-lifeline/`: keep NVIDIA's Pascal cards (GTX 10-series, Tesla P40/P100) running local AI after
  NVIDIA phases them out: a pinned 580 driver and CUDA 12.9 setup, plus a llama.cpp build that is checked for
  Pascal code. **Status: built and checked on a machine with no graphics card; not yet tested on a Pascal card.**
- `bench/`: the exact benchmark script and every raw result file behind our speed tables.
- `tools/`: small scripts we used to measure things (real CPU clock on old AMD chips, speculative-decoding test).
- `tools/session-deck/`: one window for all your Claude Code sessions on a Mac, with a read-only bridge so the Claude app can review them. Local only.
- `scripts/privacy-check.sh`: the scan we run before every push, so no addresses, names or serial numbers leak.

## The basic recipe

1. **Any 64-bit PC from about 2012 on, with 8–16 GB RAM.** RAM matters more than CPU speed: it decides how big
   a model you can load. 16 GB lets you run 7–8B models; 8 GB is comfortable for 3–4B models.
2. **Check for AVX** (`grep -o avx /proc/cpuinfo | head -1` on Linux). Every machine in our tables has it.
   CPUs without AVX (some Pentium and Celeron models) are much slower for AI: swapping ours for a used Xeon
   made prompt reading 18× faster ([findings/08](findings/08-pentium-to-xeon-swap.md)).
3. **Install Ubuntu Server** (free), then [llama.cpp](https://github.com/ggml-org/llama.cpp) or
   [Ollama](https://ollama.com) (both free).
4. **Start with a small model:** IBM Granite 4.0 H-Tiny, Qwen3 4B Instruct or Llama 3.2 3B, at the Q4_K_M
   size. Move up only if the speed is acceptable.
5. **Add a chat page** like [Open WebUI](https://github.com/open-webui/open-webui) so the whole family can use
   it from a phone or browser on your home network.

## Honesty rules for this repo

- Measured numbers say so, with the date and the machine. Estimates are labelled **ESTIMATE**.
- Failed experiments stay in. A "no gain" result saves the next person a weekend.
- No personal information: no addresses, names, serial numbers or network details. See
  `scripts/privacy-check.sh`.

## Add your machine

Ran something on your own old hardware? Run [`bench/bench.py`](bench/) and open a **Benchmark result** issue, or
just tell us the machine, RAM, CPU, model and the tokens per second you got. See [CONTRIBUTING](CONTRIBUTING.md). The more machines, the more useful this gets for everyone.

## License

MIT. Use it, copy it, teach with it.
