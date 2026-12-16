# Understanding GGUF Model Filenames

You download `gemma-4-E4B-it-Q4_K_M.gguf` and wonder what all of it means. A GGUF filename is a label on the box: it tells you the model, its size, its type and how much it has been squeezed.

## Anatomy of a filename

```
gemma-4-E4B-it-Q4_K_M.gguf
 |      |   |  |
 |      |   |  +-- quantization (how compressed)
 |      |   +----- variant: "it" = instruction-tuned
 |      +--------- size / architecture tag
 +---------------- model family and version
```

Not every uploader follows this order, but the same pieces turn up everywhere.

## Size: 4B, 8B, 27B, A1B, E4B

- **8B** = about 8 billion parameters. More parameters usually means smarter but bigger and slower.
- **A1B** (as in `8B-A1B`) = a Mixture-of-Experts model: 8B total, but only ~1B active per token. These run much faster than their file size suggests.
- **E4B** and similar = "effective" size tags used by some families. Read the model card.

## Variant tags

| Tag | Meaning |
|---|---|
| `it`, `instruct`, `chat` | Tuned to follow instructions. Use these for chatting. |
| `base` | Raw text-completion model. Not good at chat. |
| `coder`, `code` | Tuned for programming. |
| `VL`, `vision` | Can look at images (needs an extra `mmproj` file in llama.cpp). |
| `thinking` | Writes out its reasoning first. Slower, sometimes smarter. |

## Quantization: the part everyone asks about

A model's numbers are normally 16-bit. Quantization stores them in fewer bits so the file is smaller and faster, at a small quality cost.

| Tag | Roughly | Notes |
|---|---|---|
| `F16`, `BF16` | 16 bits | Full quality, biggest. Small models only. |
| `Q8_0` | 8 bits | Near-lossless. About half the size of F16. |
| `Q6_K` | 6 bits | Very close to Q8. |
| `Q5_K_M` | 5 bits | Great quality. |
| **`Q4_K_M`** | 4 bits | **The usual sweet spot.** |
| `Q3_K_M` | 3 bits | Noticeable loss. Use to squeeze a bigger model in. |
| `IQ2`, `Q2_K` | ~2 bits | Heavy loss. Last resort for very large models. |
| `IQ4_XS`, `IQ3_XS` | "i-quants" | Smarter packing: smaller than the plain Q equivalent at similar quality. |

Reading `Q4_K_M`:
- **Q4**: about 4 bits per weight
- **K**: the "k-quant" method (groups weights in blocks)
- **S / M / L**: small, medium, large. Bigger letter keeps more important layers at higher precision.

`UD-` prefixes (for example `UD-Q4_K_XL`) are "Unsloth Dynamic" quants: different layers get different bit widths.

## Rule of thumb for file size

File size in GB is roughly `parameters in billions x bits / 8`. An 8B model at Q4_K_M is about 5 GB. You also need VRAM for the context (see the [context settings guide](llama-cpp-context-settings.md)), so leave 1-3 GB spare.

## Which one should I download?

1. Pick the biggest model whose **Q4_K_M** fits in your VRAM with room to spare.
2. If it fits easily, step up to Q5_K_M or Q6_K.
3. If it does not fit, drop to a smaller model before dropping below Q4.
