# 08. Swapping a Pentium for a used Xeon: what got faster, and what didn't

**Measured 2026-12-07** on our used Dell PowerEdge T20 (see [findings/05](05-used-server-first-boot.md)). Same board,
same 32 GB of DDR3-1600 memory, same graphics cards and disks; only the CPU changed. Every test below ran on the CPU
alone (graphics cards hidden), except the one marked as a graphics-card control.

| | Before | After |
|---|---|---|
| CPU | Intel Pentium G3220 (2013) | Intel Xeon E3-1241 v3 (2014), bought used |
| Cores / threads | 2 / 2 | 4 / 8 (Hyper-Threading) |
| Clock | 3.0 GHz | 3.5 GHz, 3.9 GHz turbo |
| Vector instructions | no AVX at all | AVX, AVX2 and FMA |

Both chips fit the same LGA1150 socket. Our T20 was already on its last BIOS (A20) when we swapped.

## The results

| Test | Pentium, 2 threads | Xeon, 4 threads | Xeon, 8 threads |
|---|---:|---:|---:|
| llama.cpp, Llama 3.2 1B Q8_0, **reading** a 512-token prompt (tok/s) | 6.09 | 100.36 | **108.35** (17.8×) |
| llama.cpp, same model, **writing** 128 tokens (tok/s) | 4.02 | **16.82** (4.2×) | 16.37 |
| Same test, but the llama.cpp build compiled on the Pentium, run on the Xeon (reading / writing) | – | 18.10 / 12.51 | 18.30 / 12.50 |
| Colibri, OLMoE-1B-7B Q4_K_M, one request: 523-token prompt + 128-token answer, total time | about 314 s | 29.5 s (first run, cold disk cache) | **14.6 s** (21.5×) |
| Graphics-card control: Titan X, Llama 3.1 8B Q4_K_M, reading / writing (tok/s) | 317.8 / 32.2 (Nov 22) | – | 321.0 / 31.98 |
| CPU temperature, idle / peak | 25 / 38 °C | 28 / 62 °C (peak while compiling) | |

llama.cpp build b052049, `llama-bench -p 512 -n 128 -r 1` (one repetition per test, so treat small differences as
noise). Colibri 1d465c8, `make olmoe` with `-march=native`, temperature 0. Raw files:
[bench/results/xeon-swap](../bench/results/xeon-swap/).

## What it means

**Reading a prompt is the CPU's job, and it got about 18 times faster.** The model can look at every token of your
prompt at once, so reading is a big block of math that spreads across cores, and AVX2 lets each core do many of those
multiplications in one instruction. The Pentium had neither the cores nor the instructions.

**Writing is the memory's job, and it got about 4 times faster, then hit a wall.** To write each token, the model
reads all of its weights from memory once. 16.8 tokens a second × 1.3 GB is about 22 GB/s, close to the 25.6 GB/s
ceiling of dual-channel DDR3-1600. That's why 4 threads and 8 threads wrote at the same speed: the CPU is waiting on
memory either way. A faster CPU in this board can't make writing much faster; faster memory or a graphics card can.

**The software has to be rebuilt for the new CPU.** Our existing llama.cpp build was compiled on the Pentium, so it
contained no AVX2 code at all. On the Xeon it read prompts at only 18 tok/s. Rebuilt on the Xeon (`GGML_NATIVE=ON`,
the default when you compile on the machine itself), it read at 108: about 6 times faster on the same hardware.
If you upgrade a CPU, rebuild llama.cpp (or update to a build made for AVX2).

**The graphics card didn't care.** With the whole model on the Titan X, the numbers before and after were the same
within noise. A CPU upgrade helps CPU-only setups, model loading and prompt reading for whatever spills off the card,
but it won't speed up a model that already fits on a graphics card.

**About the "21×":** that's the Pentium against the Xeon with all 8 threads, on Colibri's full request (prompt +
answer). It's not 4 threads against 8. The Xeon has 4 physical cores; Hyper-Threading shows each one as two. The
4-thread Colibri run was the very first one after the swap, with a cold disk cache, so it isn't a fair 4-vs-8
comparison. In llama.cpp, 8 threads read about 8% faster than 4 and wrote at the same speed.

## After the swap: check the BIOS

After the swap our T20's BIOS had **Hyper-Threading off** and **Turbo off**, so Linux saw 4 threads at 3.5 GHz.
Turn both on in setup (F2): *Processor Settings → Hyperthread Control* and *Performance → Intel TurboBoost*. On Linux,
`lscpu` should then show 8 CPUs and a 3900 MHz maximum, and
`cat /sys/devices/system/cpu/intel_pstate/no_turbo` should print `0`.

The first boot after a CPU change can also stop at a "press F1" hardware-change message, and on a server with no
screen that looks like a dead machine. See [findings/05](05-used-server-first-boot.md) for the setting that stops it
waiting.

## Takeaway

If an old tower or desktop has a Pentium or Celeron without AVX, a used Xeon or Core i5/i7 from the same family is
one of the cheapest upgrades there is for local AI: prompts get read many times faster, and models with long inputs
become practical on the CPU. Writing speed will still be limited by the memory, so for chat speed a graphics card is
the bigger step. And rebuild your AI software after the swap.
