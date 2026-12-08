# Raw results: Pentium G3220 → Xeon E3-1241 v3 (2026-12-07)

Behind [findings/08](../../../findings/08-pentium-to-xeon-swap.md). Dell PowerEdge T20, 32 GB DDR3-1600, Ubuntu 24.04.

- `*--llama-3.2-1b-q8--*.md`: `llama-bench` output, llama.cpp b052049, CPU only (graphics cards hidden, `ngl 0`; the
  backend column says CUDA only because the binary was built with CUDA support), `-p 512 -n 128 -r 1`.
  `avx2-build` = compiled on the Xeon; `pentium-build` = the older build compiled on the Pentium, run on the Xeon.
  `t2`/`t4`/`t8` = threads.
- `*--titan-x--*.md`: the graphics-card control, whole model on the GPU (`ngl 99`).
- `*--colibri-olmoe--*.json`: one Colibri request (OLMoE-1B-7B-0125-Instruct Q4_K_M, CPU only, temperature 0,
  523-token prompt, 128 tokens out); the answer text is removed. The Pentium run (about 314 s total) hit our
  10-minute logging cap before the reading/writing split was saved, so it has no file here.
