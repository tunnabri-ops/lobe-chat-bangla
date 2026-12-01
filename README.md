# 💬 Lobe Chat Bangla

**A self-hosted Bangla AI chat — 6 ready Bangla assistants, running on your own machine with Docker.**

## ✨ Features

- `docker-compose.bangla.yml` — runs the chat on http://localhost:3210.
- `bangla-assistants.json` — 3 ready assistants: **বাংলা শিক্ষক** (tutor), **বাংলা লেখক** (writing helper), **কোড বন্ধু** (coding helper that explains in Bangla).
- `bangla-assistants-extra.json` — 3 more: **খবর সারাংশ** (news summarizer), **পরীক্ষা প্রস্তুতি** (SSC/HSC exam prep), **স্বাস্থ্য গাইড** (health guide).

## 🚀 How to use

```bash
docker compose -f docker-compose.bangla.yml up -d
```

Open http://localhost:3210. Add a provider key (for example OpenAI) in Settings — or point it at a local Ollama model instead, no key needed. Then create a new assistant and paste one `systemRole` from `bangla-assistants.json`.

## ⚠️ Honest limits

- You need a provider key or a local model — the chat UI alone does not answer without a model behind it.
- Your chats live in the container unless you add your own volume — the compose file does not invent a storage path for you.
- The assistants are starter prompts: they guide the model, they do not add new knowledge to it.

## 🇧🇩 বাংলা

**লোব চ্যাট বাংলা — নিজের কম্পিউটারে চলা বাংলা এআই চ্যাট।**

- ডকার দিয়ে এক কমান্ডে চালু হয় — http://localhost:3210
- ৬টা তৈরি বাংলা অ্যাসিস্ট্যান্ট: শিক্ষক, লেখক, কোড বন্ধু, খবর সারাংশ, পরীক্ষা প্রস্তুতি, স্বাস্থ্য গাইড
- চাবি (API key) থাকলে সেটা দিয়ে, না থাকলে লোকাল Ollama মডেল দিয়ে চলবে

## 🔗 Related repos

Most repos in this cluster are lightweight wrappers and guides around existing local-LLM tools — they add Bangla prompts, configs and start scripts, not a new model or app. Each one covers a different tool, so pick the one that matches how you want to run a local model.

**Run a model:**

- [jan-bangla](https://github.com/tunnabri-ops/jan-bangla) — Offline Bangla AI chat (Jan) — small-model presets in `models.json` and Bangla prompts
- [textgen-bangla](https://github.com/tunnabri-ops/textgen-bangla) — Bangla assistant character and start scripts for the text-generation-webui chat app
- [llama-cpp-bangla](https://github.com/tunnabri-ops/llama-cpp-bangla) — Bangla terminal chat and a local OpenAI-compatible API server with llama.cpp
- [ollama-bangla](https://github.com/tunnabri-ops/ollama-bangla) — Bangla model (`Modelfile` from `qwen2.5:7b`) and terminal chat for Ollama
- [vllm-bangla](https://github.com/tunnabri-ops/vllm-bangla) — GPU vLLM server (`serve-bangla.sh`) and a stdlib-only Python client for Bangla Q&A
- [open-webui-bangla](https://github.com/tunnabri-ops/open-webui-bangla) — Bangla web chat (Open WebUI) on Docker with Ollama and 3 starter Bangla prompts
- [libre-webui-bangla](https://github.com/tunnabri-ops/libre-webui-bangla) — Bangla web chat (Libre WebUI) with local Ollama plus Groq, OpenRouter, Gemini, Mistral and DeepSeek
- [anythingllm-bangla](https://github.com/tunnabri-ops/anythingllm-bangla) — Chat with your own documents in Bangla (AnythingLLM + local Ollama)
- [continue-bangla](https://github.com/tunnabri-ops/continue-bangla) — Bangla-first AI coding assistant config, prompts and rules for VS Code (Continue)
- [aider-bangla](https://github.com/tunnabri-ops/aider-bangla) — Bangla terminal pair-programming config (Aider + local Ollama coder model, auto-commit off)
- [cline-bangla](https://github.com/tunnabri-ops/cline-bangla) — Bangla project rules (`.clinerules`) for the Cline AI coding assistant
- [langchain-bangla](https://github.com/tunnabri-ops/langchain-bangla) — Bangla chat app with conversation memory and a Bangla summariser (LangChain + Ollama)

**The original Bangla LLM work in this org:**

- [llm-bd](https://github.com/tunnabri-ops/llm-bd) — a Bangla language model built from scratch (64M parameters, PyTorch), with its own pretraining and fine-tuning data — the model-building work behind this cluster of guides and wrappers.
## 📄 License

MIT — use it however you like.
