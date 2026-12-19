# KozyLab AI

> From LLM fundamentals to production-grade agentic AI systems.

KozyLab AI is a learning-first, hands-on AI engineering laboratory for understanding, implementing, evaluating, optimizing and securing modern AI systems from scratch.

**Status:** Planning. All labs below are proposed, not implemented.

## Development roadmap

| Phase | Lab | Concepts and deliverable |
| --- | --- | --- |
| 01 | Tokenization | Character tokenizer, BPE, token visualization and cost calculator |
| 02 | Transformers | Embeddings, positional encoding, self-attention and miniature GPT |
| 03 | LLM playground | Context windows, temperature, top-p, streaming and multimodal inputs |
| 04 | Prompt management | System prompts, few-shot prompting, reasoning models, structured outputs and hallucinations |
| 05 | Inference | Prefill, decoding, batching, KV cache and latency benchmarks |
| 06 | Caching | Exact, semantic and prompt caching, invalidation and isolation |
| 07 | Model routing | Model selection, fallback, cost and quality trade-offs |
| 08 | Document processing | Parsing, chunking, metadata and embeddings |
| 09 | RAG | Vector and hybrid search, reranking, grounding and citations |
| 10 | Memory | Short-term, long-term, episodic and semantic memory |
| 11 | Tool execution | Function calling, schema validation, timeouts and idempotency |
| 12 | MCP | Build an MCP server and client; discover tools and resources |
| 13 | Agent harness | Planning, execution loops, state, retries, checkpoints and budgets |
| 14 | Multi-agent systems | Delegation, coordination and parallel execution |
| 15 | Authentication | OAuth 2.0, RBAC and tenant isolation |
| 16 | Security | Prompt injection defenses, guardrails, least privilege and data leakage prevention |
| 17 | Evaluation | Golden datasets, deterministic checks, LLM-as-judge and regression testing |
| 18 | Observability | Tracing, latency, throughput, token usage and feedback |
| 19 | Model adaptation | Fine-tuning, LoRA, QLoRA, quantization and distillation |
| 20 | Infrastructure | Docker, queues, GPU serving, scaling, CI/CD and deployment |

## Target architecture

```mermaid
flowchart TD
    UI[Next.js UI] --> API[FastAPI gateway]
    API --> Auth[Authentication and input guardrails]
    Auth --> Harness[Agent harness]
    Harness <--> Memory[Memory engine]
    Harness <--> RAG[RAG engine]
    Harness <--> Tools[Tool engine / MCP]
    Memory --> DB[(PostgreSQL)]
    RAG --> Vector[(pgvector)]
    Harness --> Context[Context builder]
    Context --> Cache[Cache and model router]
    Cache --> Gateway[Model gateway]
    Gateway --> Models[Hosted or local LLMs]
    Models --> Harness
    Harness --> Validate[Output validation]
    Validate --> UI
    Harness -.-> Obs[Evaluation and observability]
    Gateway -.-> Obs
```

Authorization must also be enforced at retrieval, cache and tool boundaries. Tool calls may require human approval. Security, evaluation and observability are cross-cutting concerns introduced early.

## Proposed technology stack

| Layer | Technology |
| --- | --- |
| Frontend | Next.js, React, TypeScript |
| Backend | Python, FastAPI |
| ML experiments | PyTorch, JupyterLab |
| Model APIs | OpenAI SDK; other providers as needed |
| Local inference | Ollama; vLLM on supported hardware |
| Orchestration | Custom harness first, LangGraph later |
| Data | PostgreSQL, pgvector |
| Cache | Redis |
| Tools | MCP |
| Evaluation | Pytest, custom evaluators, Ragas |
| Observability | OpenTelemetry, Langfuse |
| Authentication | OAuth 2.0 / OIDC, RBAC |
| Infrastructure | Docker, Kubernetes, Terraform, GitHub Actions |

## Planned repository structure

```text
KozyLab-Ai/
├── README.md
├── AGENTS.md
├── docs/
│   ├── DEVELOPMENT_PLAN.md
│   ├── LEARNING_ROADMAP.md
│   ├── SYSTEM_ARCHITECTURE.md
│   ├── LEARNING_RESOURCES.md
│   └── phases/
├── apps/
│   ├── frontend/
│   └── backend/
├── engines/
├── mcp_servers/
├── notebooks/
├── experiments/
├── benchmarks/
├── datasets/
├── tests/
└── infrastructure/
```

## Learning-first workflow

1. Study the theory and explain it in your own words.
2. Implement the core algorithm from scratch.
3. Compare with an established library.
4. Integrate the feature into KozyLab.
5. Write tests, including failure and security cases.
6. Benchmark quality, speed, cost and resource usage.
7. Document findings, trade-offs and interview questions.
8. Review acceptance criteria before advancing.

Codex should act as a mentor, providing incremental exercises, explanations, hints and code reviews rather than generating the entire application at once. A future AGENTS.md will formalize this workflow.

## Start here: Phase 01 — Tokenization Lab

**Goal:** Understand how text becomes model input and how tokenization affects cost and context.

- [ ] Set up Python and JupyterLab.
- [ ] Implement a character-level tokenizer and decoder.
- [ ] Implement byte pair encoding (BPE) on a small corpus.
- [ ] Compare with tiktoken and a Hugging Face tokenizer.
- [ ] Compare English, Nepali, source code and JSON token counts.
- [ ] Expose tokenization through a FastAPI endpoint.
- [ ] Build a Next.js token visualization interface.
- [ ] Add configurable token pricing and context utilization estimates.
- [ ] Test Unicode round trips, empty inputs and deterministic behavior.
- [ ] Benchmark encoding/decoding and document findings.

**Acceptance criteria:** Explain BPE, vocabulary size, token IDs, context limits and token economics; demonstrate correct round trips for the implemented reversible tokenizer; show reproducible comparisons between tokenizers.

## Core learning resources

- [Neural Networks: Zero to Hero](https://karpathy.ai/zero-to-hero.html)
- [Build a Large Language Model From Scratch](https://github.com/rasbt/LLMs-from-scratch)
- [Stanford CS336](https://stanford-cs336.github.io/)
- [Hugging Face LLM Course](https://huggingface.co/learn/llm-course)
- [Full Stack Deep Learning](https://fullstackdeeplearning.com/llm-bootcamp/)
- [Attention Is All You Need](https://arxiv.org/abs/1706.03762)
- [Model Context Protocol](https://modelcontextprotocol.io/)
- [OWASP GenAI Security Project](https://genai.owasp.org/)

## Suggested 100-day schedule

| Days | Focus |
| --- | --- |
| 1–20 | LLM fundamentals and inference |
| 21–35 | Caching, routing and optimization |
| 36–50 | RAG and memory |
| 51–65 | MCP, harness and multi-agent systems |
| 66–75 | Security and authorization |
| 76–85 | Evaluation and observability |
| 86–95 | Fine-tuning and infrastructure |
| 96–100 | Integration, benchmarking and documentation |

This is an approximate schedule at four hours per study day. GPU-intensive experiments may require cloud compute.

## Final capstone

Combine the labs into a secure, tool-using AI assistant with grounded retrieval, persistent memory, model routing, caching, bounded execution, evaluation and observability. Demonstrate the system with reproducible benchmarks and documented failure scenarios.

## Project principles

Build incrementally. Keep experiments reproducible. Never commit API keys or private datasets. Prefer measurable improvements over unsupported claims. Understand every component before abstracting it away.
