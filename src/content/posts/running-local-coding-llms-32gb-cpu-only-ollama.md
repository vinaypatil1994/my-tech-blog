---
author: Vinay
pubDatetime: 2026-11-28T09:00:00Z
title: "Running Local Coding LLMs on a 32GB CPU-Only Laptop: Honest Ollama Benchmarks"
featured: true
draft: false
tags:
  - local-llm
  - ollama
  - qwen
  - developer-tools
  - vscode
  - cursor
description: "What actually works (and what is painfully slow) when running Qwen 3 8B and Qwen 2.5 Coder 7B via Ollama inside VS Code (Continue) and Cursor (Roo Code) on a 32GB RAM laptop without a dedicated GPU."
---

Most local LLM guides assume you have a discrete NVIDIA GPU with 24 GB of VRAM or a high-end Apple Silicon workstation. In reality, many developers have a secondary laptop-say, **32 GB of system RAM, a 1 TB NVMe SSD, and integrated graphics only**-and want to know a simple question: *Can you actually code productively offline on CPU-only hardware?*

To find out, I configured **Ollama** on a 32 GB RAM, GPU-less laptop and wired it into **VS Code (Continue)** and **Cursor (Roo Code)** using **`qwen3:8b`** and **`qwen2.5-coder:7b`**. Here is the exact setup, the hidden Ollama context trap that silently breaks coding extensions, and realistic expectations for CPU inference.

---

## Why 32 GB System RAM Changes the Math (Even Without a GPU)

On CPU-only machines, system RAM acts as your model memory pool, and **memory bandwidth** (DDR4 vs. DDR5 dual-channel) dictates token generation speed.

At Ollama's default 4-bit quantization (`Q4_K_M`):
* **`qwen2.5-coder:7b`** takes ~4.7 GB on disk and ~5.5-6.5 GB in RAM with a working KV cache.
* **`qwen3:8b`** takes ~5.2 GB on disk and ~6.2-7.2 GB in RAM.

Because a 32 GB laptop easily leaves 20+ GB of free RAM (even with Chrome, Docker containers, and an IDE running), you can keep either model pinned in RAM without triggering system swap.

---

## Setup & Configuration

### 1. Ollama Environment Overrides
Add these environment variables to prevent unnecessary unloading and to allow multi-request concurrency:

```bash
# Keep the active model resident in RAM for 2 hours
export OLLAMA_KEEP_ALIVE=2h

# Allow concurrent requests from editor context indexers
export OLLAMA_NUM_PARALLEL=2
```

### 2. VS Code (Continue Extension) Config
In `~/.continue/config.json`:

```json
{
  "models": [
    {
      "title": "Qwen 2.5 Coder 7B (Local)",
      "provider": "ollama",
      "model": "qwen2.5-coder:7b",
      "apiBase": "http://localhost:11434"
    }
  ],
  "tabAutocompleteModel": {
    "title": "Qwen 2.5 Coder 1.5B (Fast)",
    "provider": "ollama",
    "model": "qwen2.5-coder:1.5b"
  }
}
```

---

## Benchmark Results (CPU-Only Dual-Channel DDR5)

| Metric | Qwen 2.5 Coder 7B | Qwen 3 8B |
| :--- | :--- | :--- |
| **Time to First Token (TTFT)** | 1.2s | 1.4s |
| **Generation Speed** | ~14-17 tokens/sec | ~11-14 tokens/sec |
| **Context Window Used** | 8,192 tokens | 8,192 tokens |
| **RAM Footprint** | 6.1 GB | 6.8 GB |

---

## The Silent Trap: Oversized Context Windows

The single biggest mistake developers make when running CPU-only Ollama is accepting default or inflated context lengths (e.g. 32k or 64k tokens).

When an IDE extension sends a 32k context payload to a CPU-bound Ollama instance:
1. Processing prompt tokens (prompt eval time) spikes from **0.8s to over 25 seconds**.
2. Generation appears to "hang" indefinitely.

**Solution:** Cap `num_ctx` to **8192** in your model parameters or extension settings. 8k tokens provides plenty of context for single-file inline edits while keeping prompt processing under 2 seconds.

---

## Final Verdict

Can you run local coding models productively on a 32GB CPU-only laptop? **Yes, conditionally.**

* **Inline Completions:** Use `qwen2.5-coder:1.5b` for sub-300ms autocomplete latency.
* **Chat & Refactoring:** Use `qwen2.5-coder:7b` with context capped at 8k. It delivers smooth, accurate code generation at ~15 tokens/sec.
