# Local AI Terminology for Beginners

Short definitions, in the order you will meet them.

**LLM** (Large Language Model): the AI that predicts text. ChatGPT-style models are LLMs.

**Local AI**: running the model on your own computer instead of a company's servers. No subscription, and your prompts stay on your machine.

**Parameters** (the "8B" in a model name): the learned numbers inside the model. More usually means smarter, bigger and slower.

**Token**: a chunk of text, roughly three-quarters of an English word. Models read and write tokens, not letters.

**Context window / context size**: how many tokens the model can hold in its head at once: your prompt, the chat history and its reply. When it is full, old text falls out.

**Inference**: using a trained model to produce output (as opposed to training it).

**Prompt processing (prefill)**: the model reading your input. Fast, measured in tokens per second.

**Generation (decode)**: the model writing its answer one token at a time. Slower, and the speed number people quote.

**t/s**: tokens per second. Around 10 t/s is readable as it streams; 40+ feels instant.

**GGUF**: the file format llama.cpp uses. One file holds the model and its settings. See [Understanding GGUF filenames](understanding-gguf-filenames.md).

**Quantization**: storing the model's numbers in fewer bits to shrink it. `Q4_K_M` is the common choice.

**llama.cpp**: the open-source engine that runs GGUF models on CPUs and GPUs. `llama-server` is its built-in web server with a chat UI and an OpenAI-compatible API.

**VRAM**: your graphics card's memory. If the model plus context fits in VRAM it runs fast; if not, it spills into slower system RAM.

**Offloading** (`-ngl`): how many of the model's layers go onto the GPU. All layers on GPU = fastest.

**KV cache**: the model's short-term memory of the conversation. It grows with context size and lives in VRAM, which is why a huge context eats memory.

**Flash attention** (`-fa`): a faster, lower-memory way to do attention. Usually worth leaving on.

**Instruct / chat model**: tuned to follow instructions. **Base model**: raw text predictor.

**MoE** (Mixture of Experts): a model with many specialist sub-networks where only a few activate per token. Big knowledge, small compute cost.

**Vision / multimodal**: the model can read images. In llama.cpp this needs a separate `mmproj` file.

**Temperature**: randomness. Low (0-0.3) = focused, high (0.8+) = creative.

**RAG**: feeding the model your own documents at question time so it can answer from them.

**Fine-tune**: further training of a model on specific data. **Abliterated / uncensored**: community variants with refusal behaviour removed. Behaviour and quality vary, so test before relying on them.

**Jinja template** (`--jinja`): the chat-format recipe stored in the model. Turn it on so the model sees the conversation the way it was trained.
