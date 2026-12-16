# Understanding llama.cpp Context Settings

The context window is the single setting most likely to quietly wreck your speed. Here is what it does and how to choose it.

## What `-c` does

```bash
llama-server -m model.gguf -c 16384 --jinja --port 8080
```

`-c 16384` sets the context to 16,384 tokens (about 12,000 words) shared by your prompt, the chat history and the reply.

## Why bigger is not free

The model keeps a **KV cache**: a memory of every token in the context. Double the context and the KV cache roughly doubles. It lives in VRAM next to the model, so a big context competes with the model for space.

## What happens when it does not fit

Real measurements, `gemma-4-E4B-it-Q4_K_M`, RTX 4070 Ti 12 GB:

| Context | KV cache location | VRAM | Generation |
|---|---|---:|---:|
| 16,384 | GPU | 4,270 MiB | 103.6 t/s |
| 32,768 | GPU | 4,522 MiB | 101.4 t/s |
| 65,536 | RAM (`-nkvo`) | 4,994 MiB | 27.1 t/s |
| 131,072 | RAM (`-nkvo`) | 6,123 MiB | 26.7 t/s |

Same model, same card. Moving the KV cache out of VRAM into system RAM cut generation to about a quarter of the speed. Context itself did not slow it; where the cache lived did.

Prompt processing (reading your input) stayed fast in all runs (3,600-6,300 t/s). The slowdown shows up while the model is **writing**.

## Settings that matter

| Flag | What it does | Advice |
|---|---|---|
| `-c N` | Context size in tokens | Start at 8-16k. Raise only when you need it. |
| `-ngl N` / `-ngl 99` | Layers on GPU | All layers on GPU if they fit. |
| `-fa` | Flash attention | Leave on / auto. Saves memory and time. |
| `-ctk q8_0 -ctv q8_0` | Quantize the KV cache | About halves cache size, usually small quality cost. Lets you fit more context. Needs flash attention. |
| `-nkvo` / `--no-kv-offload` | Keep KV cache in RAM | Frees VRAM but is slow. Last resort. |
| `-np N` | Parallel slots | The context is split across slots, so 4 slots at `-c 16384` = 4,096 each. |
| `--jinja` | Use the model's chat template | Turn on for chat and tool use. |

## A sensible recipe

1. Pick the model first.
2. Set `-c 16384` and confirm it loads fully on GPU with a few GB spare.
3. Raise to 32k or 64k only if you have the headroom. Check generation speed after each change.
4. Still short of VRAM? Try `-ctk q8_0 -ctv q8_0` before `-nkvo`.
5. If speed suddenly falls to around a quarter, something has spilled out of VRAM. Lower the context or pick a smaller quant.

## Note on model limits

A model has a maximum context it was trained for. Setting `-c` above that can produce poor output even if it fits in memory. Check the model card.
