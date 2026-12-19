# 10. A Tesla M60 in an old tower: two 8 GB GPUs on one card

Measured 14 and 18 December 2026. The NVIDIA Tesla M60 is an older data-center card from the Maxwell generation. It
carries two GM204 chips, each with its own 8 GB of memory, joined by a PCIe switch on the card. The computer sees it
as two separate graphics cards. We wanted to know two things: how well one AI model can run across both halves, and
whether the card works in our used Dell PowerEdge T20 (the $60 tower from [findings/05](05-used-server-first-boot.md)).

With llama.cpp's tensor split, both halves together wrote 1.6–1.7 times faster than the usual
layer split and read prompts about 1.9 times faster. In the T20, each half is a useful small GPU of its own. One half
serves a 4B chat model to four people at once at 15 tok/s each, and the other half makes pictures.

## Test 1: one model across both halves

This ran in a newer desktop (Ryzen 5 5600X3D, B550 board, 46 GB RAM), with the M60 in the top slot. That slot runs
PCIe 3.0 x16 to the card's own switch.

- **Software:** NVIDIA driver 580.196.07, CUDA 12.8, llama.cpp build 620d2225c compiled for Maxwell, Pascal and Turing
  (sm_52, sm_61, sm_75).
- **Command:** `llama-bench -m <model> -ngl 99 -p 512 -n 128 -r 3 -t 6` with `-sm none` (one half), `-sm layer`,
  `-sm row` or `-sm tensor`. Everything else was left at the defaults (f16 KV cache, flash attention on auto).
- **Direct card-to-card copies (P2P) were off.** The two halves can reach each other directly, but this computer's
  IOMMU was in a mode that can slow or break those copies, so we left them off for this round.
- **Models:** Qwen3-8B Q4_K_M (5.2 GB) and Qwen3-14B Q4_K_M (9.0 GB). The 14B is too big for one 8 GB half.
- "pp512" is how fast it reads a 512-token prompt; "tg128" is how fast it writes 128 tokens. Each number is the
  average of 3 runs.

| Model | How it was split | pp512 (tok/s) | tg128 (tok/s) |
| --- | --- | ---: | ---: |
| Qwen3-8B Q4_K_M | one half alone (half A) | 199.6 | 19.0 |
| Qwen3-8B Q4_K_M | one half alone (half B) | 200.1 | 18.9 |
| Qwen3-8B Q4_K_M | both halves, layer split | 193.2 | 19.3 |
| Qwen3-8B Q4_K_M | both halves, **tensor split** | **369.3** | **30.5** |
| Qwen3-14B Q4_K_M | both halves, layer split | 99.6 | 11.2 |
| Qwen3-14B Q4_K_M | both halves, **tensor split** | **191.1** | **18.9** |
| both | both halves, row split | failed to load | failed to load |

**Layer split** gives each half some of the model's layers, and the halves take turns. It lets a model bigger than
one half fit, but it runs at about the speed of one half.

**Tensor split** (marked experimental in llama.cpp) makes both halves work on every layer at the same time. On the
8B it wrote 1.58 times faster than layer split and read prompts 1.85 times faster than one half alone. On the 14B it
wrote 1.69 times faster and read 1.92 times faster than layer split. With tensor split, the 14B ran on both halves
at the speed the 8B ran on one.

**Row split** stopped at load with the error `device CUDA0 does not support split buffers`, for both models, in this
build.

During these runs the hottest half reached 59 °C and the highest draw was 152 W per half. The default limit is 150 W.

## Test 2: the M60 in the T20

On 18 December the M60 replaced the GTX Titan X in our T20 (Xeon E3-1241 v3, 31 GB DDR3, with a Quadro P6000 in the
x16 slot). The M60 went into the x4 slot the Titan had used.

**It works without "Above 4G Decoding".** The T20's BIOS doesn't have that setting, which many data-center cards need.
Our M60 is set to graphics mode, where each half asks for only 256 MiB of address space (BAR1), and both halves came
up. M60s can also be switched to compute mode, where each half asks for 8 GiB, and that usually needs the BIOS
setting. Check which mode a used M60 is in with `nvidia-smi -q -d MEMORY` and look at BAR1.

**Speed on one half.** A quick check with Qwen3-4B Q4 read prompts at about 345 tok/s and wrote at about 30 tok/s on
each half. We didn't save the settings for that check, so treat it as rough.

**Several users at once.** Half A now runs a small family chat server: Qwen3-4B-Instruct-2507 Q4_K_M in
`llama-server` (same 620d2225c build, `--parallel 4`, `-c 32768`, `-fa on`). In one load test, each user saw:

| Users chatting at once | Writing speed each user saw (tok/s) |
| ---: | ---: |
| 1 | 27 |
| 2 | 25 |
| 3 | 19–20 |
| 4 | 15 |

With four people at once that is about 60 tok/s in total. The Titan X it replaced served one user at 45 tok/s with the same model, so one half of the M60 is slower than
the Titan. What the M60 adds is a second 8 GB GPU in the same slot.

**Pictures on half B.** The other half runs a picture generator. SDXL Turbo made a 1024-pixel picture in 15.8 s once
the model was loaded, against about 9 s on the P6000 and about 2 s on a new RTX 5060 Ti. The first load took about
2.5 minutes from the T20's hard drive.

**8 GB per half is the limit to plan around.** One picture-reading model ran out of memory on a half: its picture step
wanted about 4.9 GB on top of the 2.3 GB model, and the 8 GB half couldn't hold both. Pick models and settings that fit
one half, or use tensor split for one bigger model.

## Heat and power

The M60 was built for servers with strong front-to-back airflow, so it has no fan of its own. Ours has a fan blowing
through it. In the T20, under load, it reached 51 °C after a few minutes at about 140 W, with no throttling,
and it idles at about 27 °C. Each half's power limit can be set anywhere from 112.5 W to 162 W with
`nvidia-smi -pl`.

## Limits of this test

- Each split test is one session of 3 runs. The P2P-on runs are still to do, after we switch the IOMMU off in the
  desktop's BIOS.
- The multi-user numbers come from one load test, and the 4B check wasn't saved with its settings.
- The raw files for Test 1 are on our desktop and aren't in this repo yet. The T20 numbers come from our lab notes.
- All of this comes from one card in two machines.

## What we'd tell someone looking at a used M60

- **Plan for cooling first.** Without a fan blowing through it, the card will overheat.
- **Check the BAR1 size** before putting it in an older board. Graphics mode (256 MiB) worked in our T20
  without Above 4G Decoding.
- **Use it as two 8 GB cards** for small models, chat for several people, or pictures. For one model bigger than
  8 GB, use llama.cpp's `-sm tensor`, which was much faster than layer split in our test.
- **Mind the driver.** The M60 needs NVIDIA's proprietary driver, so it can't share a machine with an RTX 50-series
  card, which needs the open driver.

If you follow the open-source driver work for Maxwell cards, we posted an M60 test result on nvdriver PR 1599:
https://github.com/nvdriver/nvdriver/pull/1599#issuecomment-7869415171
