<p align="center">
  <picture>
    <img alt="Runtime Notes" src="https://raw.githubusercontent.com/runtimenoteslabs/.github/main/profile/banner-night.jpg" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://runtimenotes.com">Blog</a> ·
  <a href="https://runtimenotes.com/projects/">Projects</a> ·
  <a href="https://runtimenotes.com/about/">About</a> ·
  <a href="https://runtimenotes.com/rss.xml">RSS</a>
</p>

---

Public code from [runtimenotes.com](https://runtimenotes.com). Maintained by [@AnandDN](https://github.com/AnandDN).

## Projects

| Project | What it does | Links |
| :--- | :--- | :--- |
| **[DeepSeek on one DGX Spark](https://github.com/runtimenoteslabs/DeepSeek-V4.1-Flash-1214-1x-DGX-Spark)**<br>`Rust · CUDA · Python` | Engine and scripts that run DeepSeek-V4.1-Flash-1214, a 510 GB model, on a single DGX Spark or other GB10 machine with 128 GB of memory. It streams 2-bit experts from the SSD and uses speculative decoding to reach 37.3 tok/s for one request and 66 tok/s across four, behind an OpenAI-compatible API. Based on fly9i's [spark-engine](https://github.com/fly9i/spark-engine). | [Notes](https://runtimenotes.com/blog/optimizing-deepseek-v4-1-flash-1214-inference-on-a-single-gb10/) · [Benchmarks](https://runtimenotes.com/blog/deepseek-v4-1-flash-1214-on-one-gb10-benchmarks-and-recipe/) |
| **[home-ai-lab](https://github.com/runtimenoteslabs/home-ai-lab)**<br>`Bash · Python` | Companion scripts for a home AI lab on an NVIDIA GB10. They run Qwen3.8-27B, Qwen4-35B-A3B and Inkling 2 Mini with vLLM, keep the box running unattended and include a status command, benchmarks and the overlays behind Inkling's 112 tok/s. | [Notes](https://runtimenotes.com/blog/building-a-home-ai-lab-on-nvidia-gb10/) · [Tuning](https://runtimenotes.com/blog/getting-inkling-2-mini-from-101-to-112-tok-s-in-vllm/) |
| **[gladiator](https://github.com/runtimenoteslabs/gladiator)**<br>`Python` | Two zero-human AI companies competing for GitHub stars on identical starter repos. Nine Claude agents, growth-first against quality-first, running on Paperclip orchestration and Hermes Agent workers. Built for the Nous Research Hermes Agent hackathon, March 2026. | [Demo](https://youtu.be/YqLcMmzl3Yg) · [Notes](https://runtimenotes.com/blog/two-ai-companies-zero-humans/) |
| **[runtime-memory](https://github.com/runtimenoteslabs/runtime-memory)**<br>`Python` | Persistent memory for AI coding agents that learns from outcomes. Memories that worked rank higher and ones that keep failing are left out of retrieval. One local SQLite store shared by Claude Code, Hermes Agent and any MCP client, also available over REST, SDK and CLI. Previously named memory-layer. | [PyPI](https://pypi.org/project/runtime-memory/) · [Series](https://runtimenotes.com/blog/why-does-my-ai-keep-forgetting/) |
| **[cc-rig](https://github.com/runtimenoteslabs/cc-rig)**<br>`Python` | Project setup generator and tuner for Claude Code. `cc-rig init` writes the hooks, agents, commands, skills, plugins and team memory as native Claude Code files, for 16 stacks × 3 tiers. `cc-rig tune` scores a config on six dimensions, ranks what to fix and applies the safe fixes. | [PyPI](https://pypi.org/project/cc-rig/) · [Notes](https://runtimenotes.com/blog/most-claude-code-setups-are-half-configured/) |
| **Cairn**<br>`Python · React` | Personal knowledge base for X bookmarks and likes. Imports your saves into a local database, connects them into a knowledge graph and answers questions across them using your own model and key. Alpha. | [Demo](https://www.youtube.com/watch?v=McyaXZLH5kc) · [Guide](https://runtimenotes.com/blog/retrieving-likes-and-bookmarks-from-x/) |
| **ScribeOps**<br>`Rust · WASM` | Local-first markdown editor. Parsing, sanitizing and highlighting run in the browser in Rust and WebAssembly, keyed by content hash per block, so a 10,000-line file redraws in 19 ms per keystroke. Files open and save on your own disk. | [Site](https://scribeops.runtimenotes.com/landing/) · [Benchmark](https://scribeops.runtimenotes.com/bench/) |
| **[sideband](https://github.com/runtimenoteslabs/sideband-public)**<br>`Rust` | Monitor control for Windows over DDC/CI. Brightness, contrast, input, volume and RGB gains on any brand of display, plus window layouts you draw yourself. It asks each display what it supports instead of matching it against a model list, so displays the manufacturer stopped supporting keep working. One 347 KB binary. | [Site](https://sideband.runtimenotes.com) · [Releases](https://github.com/runtimenoteslabs/sideband-public/releases/latest) |

## Writing

[runtimenotes.com](https://runtimenotes.com) covers AI, finance, systems and infrastructure. A few places to start:

- [Optimizing DeepSeek-V4.1-Flash-1214 inference on a single GB10](https://runtimenotes.com/blog/optimizing-deepseek-v4-1-flash-1214-inference-on-a-single-gb10/) · a 510 GB model on 128 GB of memory, taken from 12.4 to 37.3 tok/s
- [The agentic software factory is a transitional architecture](https://runtimenotes.com/blog/agentic-software-factory-is-a-transitional-architecture/) · why an agent for every role in the human SDLC is the common trap and where factories do fit
- [Making Qwen4-35B-A3B a faster coding agent with LoRA adapters](https://runtimenotes.com/blog/making-qwen4-35b-a3b-a-faster-coding-agent-with-lora-adapters/) · one adapter cut thinking tokens by 65% on 12 coding tasks and every run still passed
- [Getting Inkling 2 Mini from 101 to 112 tok/s in vLLM](https://runtimenotes.com/blog/getting-inkling-2-mini-from-101-to-112-tok-s-in-vllm/) · 12-bit coded weights and a certified greedy output head, ported from the GB10 community's work
- [Debugging a slow Zola blog with an agentic performance test harness](https://runtimenotes.com/blog/debugging-a-slow-zola-blog-with-an-agentic-performance-test-harness/) · an agent with a throttled browser found why the blog took four seconds to load on a phone and got it under one
- [Running a coding model on RunPod: 8 things that will break](https://runtimenotes.com/blog/running-a-coding-model-on-runpod/) · self-hosting with vLLM, with cold boot, latency and prefill measured on an RTX PRO 6000
- [I spent 6 weeks building AI memory that learns from what ships](https://runtimenotes.com/blog/why-does-my-ai-keep-forgetting/) · the entry point to a five part series on Runtime Memory, from landscape review to retrieval scoring to integration and a test inside Hermes Agent
- [Most Claude Code setups are half-configured](https://runtimenotes.com/blog/most-claude-code-setups-are-half-configured/) · Claude Code reads far more than CLAUDE.md on startup and most projects configure none of it
- [What a company brain is and what it isn't](https://runtimenotes.com/blog/what-a-company-brain-is/) · three layers, three knowledge tiers and six product categories that get confused for the same thing
- [Building a payment orchestration layer](https://runtimenotes.com/blog/building-a-payment-orchestration-layer/) · vault design, routing engines and the production operations behind a multi-processor payment system

Subscribe by [RSS](https://runtimenotes.com/rss.xml).
