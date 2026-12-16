# Local AI Cheat Sheets

Plain-English guides for running AI models on your own PC with [llama.cpp](https://github.com/ggml-org/llama.cpp) and GGUF files. Written from real testing on a 12 GB RTX 4070 Ti.

[All Guides](https://renegade5357.gumroad.com/)

## Free reference

**[AI / LLM Acronym Cheat Sheet](ai-llm-acronym-cheat-sheet.md)**: plain-English meanings for the abbreviations you meet when running local AI (also on [Gumroad](https://renegade5357.gumroad.com/l/ai-llm-acronym-cheat-sheet) as PDF and EPUB).

## Guides

| Guide | What you get |
|---|---|
| [Understanding GGUF model filenames](articles/understanding-gguf-filenames.md) | What `Q4_K_M`, `IQ2`, `BF16`, `-it` and friends actually mean |
| [Local AI terminology for beginners](articles/local-ai-terminology.md) | Tokens, context, quantization, VRAM, KV cache and more, in one page |
| [Choosing models for 12 GB of VRAM](articles/choosing-models-for-12gb-vram.md) | What fits, what is fast, what to avoid |
| [Understanding llama.cpp context settings](articles/llama-cpp-context-settings.md) | Why a bigger context can cost 4x the speed, and how to avoid it |
| [Benchmarks on an RTX 4070 Ti](articles/rtx-4070-ti-benchmarks.md) | 39 models measured: speed, VRAM and load time |

Raw data: [`benchmarks/rtx-4070-ti-raw.csv`](benchmarks/rtx-4070-ti-raw.csv)

## Guides on Gumroad

| Price | Guide |
|---|---|
| Free | [AI & LLM Cheat Sheet: 140 Terms Explained in Plain English](https://renegade5357.gumroad.com/l/ai-llm-acronym-cheat-sheet) |
| £5 | [llama.cpp Server Cheat Sheet: Windows, NVIDIA, VRAM & Performance Optimisation](https://renegade5357.gumroad.com/l/llama-cpp-server-cheat-sheet) |
| £3 | [LM Studio Settings Guide](https://renegade5357.gumroad.com/l/zuxmsr) |
| £4 | [Ollama Commands Cheat-Sheet](https://renegade5357.gumroad.com/l/vdlewp) |
| £4 | [GPU VRAM & Model Selection Guide](https://renegade5357.gumroad.com/l/aagyqw) |
| £3 | [AI Quantisation Explained](https://renegade5357.gumroad.com/l/qshndo) |
| £5 | [Local AI Troubleshooting Handbook](https://renegade5357.gumroad.com/l/xdsyjo) |
| £5 | [Local AI for Windows Beginners](https://renegade5357.gumroad.com/l/egrff) |
| £19.99 | [**Local AI Reference Bundle**](https://renegade5357.gumroad.com/l/vohnd): all 8 guides in PDF, EPUB and Markdown |

## About the numbers

All benchmarks: Windows 11, NVIDIA RTX 4070 Ti (12 GB), llama.cpp `llama-server` (CUDA build), default KV cache (f16), model fully fitted on GPU unless noted. Speeds are tokens per second (t/s). Your results will differ with other hardware, drivers and llama.cpp versions. Treat them as a guide to relative speed, not a promise.
