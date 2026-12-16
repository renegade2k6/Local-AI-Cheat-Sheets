# AI and LLM Acronym Cheat-Sheet

A quick lookup for the abbreviations you meet when running local AI models. Plain-English meanings, grouped by topic. Unofficial guide. Not affiliated with or endorsed by any company, project or model publisher named here. Product names belong to their owners. Terms change quickly, so check the project's own documentation for current details.

---

## 1. Core ideas

| Term | Stands for | What it means |
|---|---|---|
| **AI** | Artificial Intelligence | Software that does tasks that normally need human judgement. |
| **ML** | Machine Learning | AI that learns patterns from data instead of following hand-written rules. |
| **DL** | Deep Learning | ML using many-layered neural networks. |
| **NN** | Neural Network | The layered maths structure that models are built from. |
| **LLM** | Large Language Model | A neural network trained on lots of text to predict and generate text. |
| **SLM** | Small Language Model | A smaller LLM (roughly a few billion parameters or fewer) that runs on modest hardware. |
| **GenAI** | Generative AI | AI that produces new text, images, audio or code. |
| **AGI** | Artificial General Intelligence | Hypothetical AI as capable as a human across most tasks. Not a product you can run today. |
| **NLP** | Natural Language Processing | The field of getting computers to work with human language. |
| **GPT** | Generative Pre-trained Transformer | A family of text-generating model designs. Often used loosely for any chatbot-style model. |
| **MoE** | Mixture of Experts | A model split into many "expert" blocks where only some run per token. Big total size, smaller active size. |
| **VLM** | Vision-Language Model | A model that understands images as well as text. |
| **MLLM** | Multimodal Large Language Model | An LLM that handles more than one input type (text, images, audio). |
| **TTS** | Text-to-Speech | Turns text into spoken audio. |
| **STT / ASR** | Speech-to-Text / Automatic Speech Recognition | Turns speech into text. |
| **OCR** | Optical Character Recognition | Reads text out of images. |

---

## 2. Model internals

| Term | Stands for | What it means |
|---|---|---|
| **Param / B / M** | Parameters, Billions, Millions | The learned numbers in a model. "8B" means about 8 billion. More parameters usually means more memory needed. |
| **Token** | (not an acronym) | A chunk of text, often a word piece, that the model reads and writes. |
| **Ctx / context window** | Context | How many tokens the model can consider at once (prompt plus reply). |
| **KV cache** | Key-Value cache | Stored attention data for the tokens so far. Grows with context length and uses VRAM. |
| **FFN** | Feed-Forward Network | A layer inside each transformer block. |
| **FA** | Flash Attention | A faster, more memory-efficient way to compute attention. |
| **GQA** | Grouped-Query Attention | Attention design that shares key/value heads to shrink the KV cache. |
| **MHA** | Multi-Head Attention | The original attention design with separate key/value heads. |
| **RoPE** | Rotary Position Embedding | A method for telling the model where each token sits in the sequence. |
| **YaRN** | Yet another RoPE extensioN | A method to stretch a model's context beyond its training length. |
| **SWA** | Sliding-Window Attention | Attention limited to recent tokens to save memory. |
| **BOS / EOS** | Beginning / End of Sequence | Special tokens that mark where text starts and stops. |
| **EOT** | End of Turn | Special token marking the end of one chat message. |
| **Logits** | (not an acronym) | The raw scores for each possible next token, before sampling. |

---

## 3. Training and tuning

| Term | Stands for | What it means |
|---|---|---|
| **SFT** | Supervised Fine-Tuning | Training a model further on example question-and-answer pairs. |
| **RLHF** | Reinforcement Learning from Human Feedback | Tuning a model using human preference ratings. |
| **DPO** | Direct Preference Optimization | A simpler preference-tuning method that skips a separate reward model. |
| **RL** | Reinforcement Learning | Learning by trial and reward. |
| **LoRA** | Low-Rank Adaptation | A small add-on file that tweaks a big model, so you don't retrain everything. |
| **QLoRA** | Quantized LoRA | LoRA training on a quantised base model to save memory. |
| **PEFT** | Parameter-Efficient Fine-Tuning | Family of methods (including LoRA) that train only a small part of a model. |
| **CPT** | Continued Pre-Training | Training a base model further on extra raw text. |
| **Distillation** | (not an acronym) | Training a smaller model to copy a larger one's behaviour. |
| **Base / Instruct / Chat** | (labels) | Base models continue text. Instruct and chat versions are tuned to follow requests. |
| **Abliterated / Uncensored** | (labels) | Community-modified models with refusal behaviour reduced. Check the licence and your own responsibility for use. |
| **Merge** | (not an acronym) | A community model made by blending the weights of other models. |

---

## 4. Running models: quantisation and file formats

| Term | Stands for | What it means |
|---|---|---|
| **GGML** | Named for its author's initials (GG) plus ML | The original tensor library behind llama.cpp. |
| **GGUF** | GGML file format (successor) | The single-file model format used by llama.cpp and many local tools. |
| **Quant** | Quantisation | Storing weights with fewer bits to save memory and gain speed, with some quality loss. |
| **FP32 / FP16 / BF16** | Floating Point 32 / 16 bit, Brain Float 16 | Full or half precision number formats. BF16 keeps FP32's range. |
| **F16 / F32** | Same as above | How these appear in GGUF names. |
| **Q8_0** | 8-bit quant | Near-original quality, about half the size of FP16. |
| **Q4_K_M** | 4-bit K-quant, Medium | A very common balance of size and quality. |
| **Q5_K_M** | 5-bit K-quant, Medium | Slightly larger and better than Q4. |
| **Q6_K** | 6-bit K-quant | Close to Q8 quality, smaller. |
| **Q2_K / Q3_K** | 2-bit / 3-bit K-quant | Small but noticeably lower quality. |
| **K-quant** | (the `K` in names) | A llama.cpp quantisation scheme that mixes bit sizes across layers. |
| **_S / _M / _L** | Small, Medium, Large | Size variant within a K-quant. |
| **IQ (e.g. IQ4_XS)** | i-quant | Newer quant types that often use an importance matrix for better quality at small sizes. |
| **imatrix** | Importance Matrix | Data used during quantisation to protect the most important weights. |
| **Q1_0** | 1-bit quant | Extreme compression used by some 1-bit models. |
| **BPW** | Bits Per Weight | Average bits stored per parameter. Lower is smaller. |
| **GPTQ** | Generative Pre-trained Transformer Quantization | A GPU-oriented quantisation method (not GGUF). |
| **AWQ** | Activation-aware Weight Quantization | Another GPU-oriented quantisation method (not GGUF). |
| **EXL2 / EXL3** | ExLlama formats | The native quant format of the ExLlamaV2 library, which runs models on NVIDIA GPUs. Supports mixed bit sizes. Not GGUF. |
| **Safetensors** | (not an acronym) | A safe, common file format for full-precision model weights. |
| **mmproj** | Multimodal projector | Extra file a vision model needs to understand images. |
| **KV quant** | KV cache quantisation | Storing the KV cache in fewer bits to save VRAM. |

---

## 5. Hardware and speed

| Term | Stands for | What it means |
|---|---|---|
| **GPU** | Graphics Processing Unit | The graphics card. Runs models much faster than a CPU. |
| **CPU** | Central Processing Unit | The main processor. Slower for models but always available. |
| **NPU** | Neural Processing Unit | A small AI accelerator built into some newer chips. |
| **VRAM** | Video RAM | The graphics card's own memory. Usually the main limit for local models. |
| **RAM** | Random Access Memory | System memory. Can hold layers that don't fit in VRAM, at lower speed. |
| **CUDA** | Compute Unified Device Architecture | NVIDIA's GPU computing platform. |
| **ROCm** | Originally "Radeon Open Compute" (no longer treated as an acronym) | AMD's open-source GPU computing platform. |
| **Vulkan** | (not an acronym) | A cross-vendor graphics and compute API that llama.cpp can use. |
| **Metal** | (Apple's API) | Apple's GPU API, used on Mac. |
| **SYCL** | Originally "SYstem-wide Compute Language" (now just a name) | A cross-platform GPU programming standard. llama.cpp uses it for Intel GPU support. |
| **BLAS** | Basic Linear Algebra Subprograms | Maths libraries for fast matrix work on CPU. |
| **AVX / AVX2 / AVX-512** | Advanced Vector Extensions | CPU instruction sets that speed up maths. |
| **TDP** | Thermal Design Power | Rough power and heat rating of a chip. |
| **PCIe** | Peripheral Component Interconnect Express | The slot connecting a GPU to the motherboard. Matters for multi-GPU and offloading. |
| **NVLink** | (NVIDIA's name) | A fast direct link between some NVIDIA GPUs. |
| **ngl** | Number of GPU Layers | llama.cpp setting for how many layers go on the GPU. |
| **pp / tg** | Prompt Processing / Token Generation | The two speed numbers `llama-bench` reports. |
| **t/s, tok/s** | Tokens per second | Generation speed. |
| **TTFT** | Time To First Token | Delay before the reply starts appearing. |
| **TPOT** | Time Per Output Token | Average time for each token after the first. |
| **TFLOPS** | Trillion Floating-point Operations Per Second | A raw compute-speed rating. |
| **MoE offload** | (llama.cpp term) | Keeping expert weights in system RAM while the rest uses the GPU. |
| **Spec decoding** | Speculative decoding | A small draft model proposes tokens and the main model verifies them, for faster output. |
| **MTP** | Multi-Token Prediction | Predicting several tokens at once to speed generation. |

---

## 6. Prompting and sampling

| Term | Stands for | What it means |
|---|---|---|
| **Prompt** | (not an acronym) | The text you send to the model. |
| **System prompt** | (not an acronym) | Standing instructions given before the conversation. |
| **Zero-shot / few-shot** | (not acronyms) | Asking with no examples, or with a few examples included. |
| **CoT** | Chain of Thought | Having the model reason step by step before answering. |
| **Temp** | Temperature | Higher means more random output, lower means more predictable. |
| **top-k / top-p** | (sampling settings) | Limit which candidate tokens the model may pick from. |
| **min-p** | Minimum probability | Drops tokens far less likely than the best one. |
| **DRY** | Don't Repeat Yourself | A sampler that discourages repeating text. |
| **XTC** | Exclude Top Choices | A sampler that sometimes skips the most likely token for variety. |
| **Mirostat** | (sampler name) | A sampler that targets a steady level of surprise. |
| **Seed** | (not an acronym) | A number that makes random output repeatable. |
| **Grammar / GBNF** | GGML BNF (Backus-Naur Form) | llama.cpp's format for rules that force output into a fixed shape. |
| **JSON schema** | (format) | A description of valid JSON, used to force structured output. |
| **Jinja** | (template language) | The template system used to format chat messages for a model. |
| **Hallucination** | (not an acronym) | The model stating something false with confidence. |
| **Jailbreak** | (not an acronym) | A prompt that tries to bypass a model's safety rules. |
| **Prompt injection** | (not an acronym) | Hidden instructions in content that try to hijack an AI agent. A real risk when agents read untrusted text. |

---

## 7. Agents, retrieval and protocols

| Term | Stands for | What it means |
|---|---|---|
| **Agent** | (not an acronym) | An LLM set up to plan, call tools and act, not just chat. |
| **Tool calling / function calling** | (not acronyms) | The model asks the program to run a function and uses the result. |
| **RAG** | Retrieval-Augmented Generation | Fetching relevant documents and putting them in the prompt so the model can use them. |
| **Embedding** | (not an acronym) | A list of numbers that represents the meaning of text, used for search. |
| **Vector DB** | Vector Database | A store that finds text by meaning using embeddings. |
| **Rerank** | Reranking | A second pass that re-orders search results by relevance. |
| **Chunking** | (not an acronym) | Splitting documents into pieces before embedding them. |
| **MCP** | Model Context Protocol | A standard way for AI apps to connect to tools and data sources. |
| **API** | Application Programming Interface | How one program talks to another. |
| **REST** | Representational State Transfer | A common style of web API. |
| **SSE** | Server-Sent Events | How servers stream tokens to your screen as they are generated. |
| **JSON / JSONL** | JavaScript Object Notation / JSON Lines | Common text data formats. JSONL has one object per line. |
| **OpenAI-compatible** | (label) | A server that copies the OpenAI-style API so existing tools work with it. |
| **CORS** | Cross-Origin Resource Sharing | Browser rules about which websites may call a server. |
| **TLS / SSL** | Transport Layer Security / Secure Sockets Layer | Encryption for network traffic (HTTPS). |
| **CLI** | Command-Line Interface | Using a program by typing commands. |
| **UI / WebUI** | (User Interface) | A graphical page for using the model. |
| **IDE** | Integrated Development Environment | A code editor with extra tools. |
| **FIM** | Fill-in-the-Middle | A code-completion mode where the model fills a gap between before and after text. |
| **Sandbox** | (not an acronym) | An isolated space (such as a container) that limits what an agent can touch. |
| **Docker / Podman** | (container tools) | Run software in isolated containers. |
| **SSH** | Secure Shell | Encrypted remote command access. |

---

## 8. Evaluation and licences

| Term | Stands for | What it means |
|---|---|---|
| **Benchmark** | (not an acronym) | A fixed test used to compare models. |
| **MMLU** | Massive Multitask Language Understanding | A broad knowledge test. |
| **GSM8K** | Grade School Math 8K | A set of school-level maths word problems. |
| **HumanEval** | (coding test name) | A set of small programming problems. |
| **Perplexity (PPL)** | (not an acronym) | A score of how well a model predicts text. Lower is better, and it's often used to compare quantisations. |
| **KLD** | Kullback-Leibler Divergence | A measure of how much a quantised model's output drifts from the original. |
| **Arena / Elo** | (rating style) | Rankings built from head-to-head human votes. |
| **MIT / Apache-2.0** | Open-source licences | Permissive licences that allow wide use, including commercial. |
| **Open weights** | (not an acronym) | The model files are downloadable, but the licence may still limit use. |
| **Open source** | (not an acronym) | Strictly, code and terms that meet an open-source definition. Many "open" models are only open weights. |
| **EULA / ToS** | End-User Licence Agreement / Terms of Service | The legal terms for using a product or model. |
| **HF** | Hugging Face | A site where most models and datasets are shared. |
| **GH** | GitHub | Where most open-source AI code lives. |

---

## 9. Reading a model file name

Example: `Qwen3.5-9B-Q4_K_M.gguf`

| Part | Meaning |
|---|---|
| `Qwen3.5` | Model family and version |
| `9B` | About 9 billion parameters |
| `Q4_K_M` | 4-bit K-quant, Medium size variant |
| `.gguf` | File format for llama.cpp |

Other common pieces you will see: `-Instruct` (tuned to follow requests), `-it` (instruction-tuned), `-Thinking` (reasoning model), `-VL` (vision-language), `-A3B` (MoE with about 3B active parameters per token), `-abliterated` (refusals reduced), `-MTP` (multi-token prediction support).

---

## 10. Rules of thumb

- **Bigger B, more VRAM.** File size on disk is a good first guess for memory needed, plus room for the KV cache.
- **Lower Q number, smaller and faster, but less accurate.** Q4_K_M is the usual starting point.
- **Longer context uses more VRAM** because the KV cache grows.
- **MoE models list two sizes** (total and active). Memory follows the total size, speed follows the active size.
- **"Open weights" is not the same as "free to use for anything".** Read the licence.

---

*Version 1.0. Terms and tools change quickly, so verify against current documentation.*
