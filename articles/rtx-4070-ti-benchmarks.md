# Local AI Performance Benchmarks on an RTX 4070 Ti

How fast do popular GGUF models run on a 12 GB RTX 4070 Ti? These are 39 models, all loaded at **context 16,384** with the KV cache on GPU, using llama.cpp's `llama-server` (CUDA build).

## How to read the table

- **Prompt t/s**: how fast the model reads your input.
- **Generation t/s**: how fast it writes. This is the "feel" number.
- **VRAM**: GPU memory in use after load, in MiB.
- **Load**: seconds to start the model.

Sorted by generation speed, fastest first. Where a model was run more than once, the latest run is shown.

| Model | VRAM (MiB) | Prompt t/s | Generation t/s | Load (s) |
|---|---:|---:|---:|---:|
| LFM2.5-8B-A1B-Q3.8-TBrilliance-NEO-MAX-IQ4_XS | 5,129 | 11,132 | 239.4 | 4.6 |
| Bonsai-8B-Q1_0 | 3,681 | 5,226 | 225.1 | 2.1 |
| Ling-3.0-tiny-Q6_K_L | 6,862 | 4,566 | 159.0 | 6.2 |
| Ling-3.0-tiny-Q4_K_M | 5,019 | 4,364 | 156.2 | 5.6 |
| LFM3-Omni-2B-BF16 | 3,740 | 10,189 | 112.3 | 3.6 |
| LFM3-1.7B-F16 | 3,789 | 10,640 | 110.0 | 3.6 |
| LFM3-VL-2B-BF16 | 4,541 | 9,815 | 109.9 | 4.1 |
| gemma-4-E4B-it-Q4_K_M | 4,270 | 6,327 | 103.6 | 5.6 |
| Nemotron-3.5-Bolt-E4B-unlocked-Q4_K_M | 3,616 | 6,107 | 102.4 | 4.6 |
| gemma-4-E4B-it-Q5_K_M | 4,761 | 6,337 | 93.8 | 5.1 |
| NVIDIA-Nemotron-3.5-Bolt-E4B-UD-Q4_K_XL | 3,992 | 5,320 | 92.9 | 4.6 |
| qwen2.5-7b-instruct.Q4_K_M | 5,428 | 6,404 | 88.7 | 4.6 |
| MiniCPM5-2B-bf16 | 5,237 | 10,772 | 88.6 | 4.6 |
| onoai-basalt-2.5-pro.Q4_K_M | 5,468 | 6,322 | 86.0 | 4.6 |
| hermes-2-pro-llama-3-8b.Q4_K_M | 6,778 | 6,044 | 84.6 | 4.6 |
| Meta-Llama-3.1-8B-Instruct-Q4_K_M | 6,822 | 6,060 | 83.7 | 4.6 |
| Hy-MT2-7B-Q4_K_M | 6,803 | 5,967 | 83.5 | 4.6 |
| Saathimed_AxonMed-7B-Flash-Q4_K_M | 5,524 | 6,437 | 83.2 | 4.6 |
| OpenCoder-8B-Instruct-Q4_K_M | 6,693 | 5,554 | 82.1 | 4.1 |
| Qwen3VL-8B-Instruct-Q4_K_M | 8,695 | 5,892 | 81.0 | 9.2 |
| Dolphin3.0-Llama3.1-8B-abliterated.Q4_K_M | 6,785 | 5,313 | 80.3 | 4.1 |
| Tenet-8B-Llama3.1-Unslop-v1-cka-q4_k_m | 7,185 | 6,031 | 77.1 | 5.1 |
| granite-8b-code-base-4k-Q4_K_M | 7,294 | 4,374 | 76.1 | 4.1 |
| Qwen3.5-9B.Q4_K_M | 5,847 | 3,630 | 74.5 | 5.1 |
| Qwen3.5-9B-Q4_K_M | 5,919 | 3,545 | 73.6 | 5.1 |
| TwIL-8B-Q4_K_M-balanced | 7,756 | 4,794 | 73.6 | 5.6 |
| Qwythos-9B-v2-Q4_K_M | 5,961 | 2,975 | 73.5 | 5.6 |
| granite-4.2-8b-Q4_K_M | 7,936 | 5,151 | 72.7 | 5.1 |
| MiMo-V2.6-Distill-Qwen-9B-Q4_K_M | 6,111 | 3,663 | 70.9 | 5.6 |
| Qwen3.5-9B-The-Defiant-Fable-Uncnr-Heretic-NEO-MAX-MTP-Q4_K_M | 7,130 | 3,663 | 61.9 | 6.6 |
| Ornith-1.5-9B-CodeAlpaca-NormFix-Q6_K | 7,254 | 3,317 | 60.3 | 6.2 |
| gemma4-coding-Q4_K_M | 9,061 | 1,620 | 50.5 | 7.1 |
| Qwen3.5-9B-The-Defiant-Fable-Uncnr-Heretic-NEO-MAX-MTP-Q6_K | 8,365 | 2,859 | 45.2 | 9.1 |
| Ternary-Bonsai-2.5-27B-Q2_0 | 9,015 | 1,152 | 44.4 | 8.1 |
| Meta-Llama-3-8B-Instruct-abliterated-v3-Q8_0 | 9,556 | 5,457 | 42.0 | 9.1 |
| qwen2.5-coder-14b-instruct-q3_k_m | 9,949 | 2,060 | 41.7 | 10.7 |
| Qwen3-8B-Q8_0 | 9,901 | 3,373 | 24.0 | 8.2 |
| Underdog-Saluki-27B-1.0-IQ2-mix | 9,947 | 532 | 21.9 | 13.8 |
| Qwen3-VL-4B-Thinking-BF16 | 9,971 | 3,633 | 20.5 | 8.2 |

## What stands out

- **Mixture-of-Experts wins on speed.** The 8B-A1B MoE reached 239 t/s and Ling-3.0-tiny about 156-159 t/s, because only a fraction of the weights work on each token.
- **1-bit Bonsai-8B reached 225 t/s in about 3.7 GB.** Great for speed tests; judge its answers yourself.
- **Normal 7-9B Q4_K_M models cluster at 70-90 t/s** and use 5.5-8 GB.
- **Q8_0 and BF16 on bigger models are slow.** Qwen3-8B Q8_0 managed 24 t/s and a 4B BF16 model 20 t/s.
- **Bigger quant, lower speed.** The same 9B model went from about 62 t/s at Q4_K_M to about 45 t/s at Q6_K.
- **Vision models cost extra VRAM** for the projector file on top of the weights.
- **27B at 2-bit fits in 12 GB** but is slow to read prompts (532-1,152 t/s) and generates at 22-44 t/s.

## Caveats

- Single runs, not averages. Some models were run several times and varied. Background GPU load made a few early runs look slower (for example, one Q4_K_M 8B run at 9 t/s versus 80 t/s on a clean run), so the table uses clean later runs.
- Speed is not quality. A fast model that answers badly is not a win.
- Different llama.cpp builds and drivers will shift the numbers.

## Raw data

All 68 runs, including context-size and thread experiments: [`../benchmarks/rtx-4070-ti-raw.csv`](../benchmarks/rtx-4070-ti-raw.csv)

See also: [Choosing models for 12 GB of VRAM](choosing-models-for-12gb-vram.md) and [llama.cpp context settings](llama-cpp-context-settings.md).
