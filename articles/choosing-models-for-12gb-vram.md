# Choosing Models for 12 GB of VRAM

A 12 GB card (RTX 3060 12GB, 4070, 4070 Ti, and similar) sits in a sweet spot: big enough for strong 7-9B models with long context, not big enough for 30B+ without compromises. Numbers below come from [real benchmarks on an RTX 4070 Ti](rtx-4070-ti-benchmarks.md).

## The budget

```
12 GB card  =  ~12,000 MiB
 - Windows desktop + other apps   ~ 1,000-1,500 MiB
 - Model file (weights)           varies
 - KV cache (context)             varies
 - Safety margin                  ~ 500 MiB
```

Practical target: **weights + context under about 10,000 MiB** so nothing spills into system RAM.

## What fits, measured (ctx 16,384)

| Model class | Quant | VRAM used | Generation speed |
|---|---|---:|---:|
| 2B | BF16 / F16 | ~3.7-5.2 GB | 88-112 t/s |
| 4B "E4B" class | Q4_K_M | ~3.6-4.3 GB | ~100 t/s |
| 7-8B | Q4_K_M | ~5.4-7.9 GB | 73-89 t/s |
| 9B | Q4_K_M | ~5.8-7.1 GB | 62-75 t/s |
| 9B | Q6_K | ~7.3-8.4 GB | 45-60 t/s |
| 8B | Q8_0 | ~9.6-9.9 GB | 24-42 t/s |
| 14B | Q3_K_M | ~9.9 GB | ~42 t/s |
| 27B | 2-bit (IQ2 / Q2) | ~9.0-9.9 GB | 22-44 t/s |

## Recommendations

1. **Everyday default: a 7-9B model at Q4_K_M.** 70-90 t/s, 6-7 GB, leaves several GB for long context.
2. **Want more quality from the same size: Q5_K_M or Q6_K.** Costs speed and VRAM for a modest gain.
3. **Want a smarter model: a 14B at Q3-Q4**, if the file is under ~9 GB. Slower, but it fits.
4. **Avoid Q8_0 and BF16 on 8B+ models.** They nearly fill the card and run at a third to half the speed of Q4 for little visible gain.
5. **27B at 2-bit fits, but quality drops a lot.** A good 9B at Q4 is often the better answer.
6. **Mixture-of-Experts models are the speed outliers.** An 8B-A1B MoE hit 239 t/s because only ~1B parameters are active per token.

## Quick fit check

File size + (context cost) < ~10 GB. If you are unsure, load it and read the VRAM figure in `nvidia-smi` or the llama-server startup log before you rely on it. See [context settings](llama-cpp-context-settings.md) for what the context costs.
