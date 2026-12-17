# Jay Yun

**AI Engineer · From LLM applications to production operations and Ops .**

I build AI services and the systems that keep them running: Service (RAG, agent workflows), Platform (LLM gateways, guardrails, serving + inference optimization, and observability).

## Experience (6 years)

- **Toss Bank (15M+ users)** / AI Engineer — Built and operated customer-facing and internal LLM applications, then owned the shared LLM serving infrastructure and on-premises LLMOps platform.
- **Bagelcode (40M+ users)** / Data Scientist — Worked across data engineering, analytics, and machine learning, from event logging and schema design to ETL, model training, production serving, and monitoring.
- What's Next : I'm looking to build AI-first products with small, ambitious teams. 🇨🇦 Canada first · Open to the UK and Europe · No visa sponsorship required except US / singapore

## Open Source 
### main contributor
- **[MLX](https://github.com/ml-explore/mlx) (★29.5K)** — early contributor to Apple's ML framework: [optimizers](https://github.com/ml-explore/mlx/pull/142), [Transformer components](https://github.com/ml-explore/mlx/pull/167), and [cosine similarity loss](https://github.com/ml-explore/mlx/pull/336).

- **[llm.asm](https://github.com/alesha-pro/llm.asm) (★8.8K)** — [56 merged PRs](https://github.com/alesha-pro/llm.asm/pulls?q=is%3Apr+author%3AJayYun98+is%3Amerged) across GPU kernels, CPU inference, serving, training, and bare-metal execution.
  - **GPU kernels (Blackwell SASS)** — [Q4_K](https://github.com/alesha-pro/llm.asm/pull/361), [Q5_K](https://github.com/alesha-pro/llm.asm/pull/360), and [Q6_K](https://github.com/alesha-pro/llm.asm/pull/359) prefill optimizations, [FlashAttention scheduling](https://github.com/alesha-pro/llm.asm/pull/350), and [MoE SwiGLU pipelining](https://github.com/alesha-pro/llm.asm/pull/362).
  - **CPU inference** — [1-bit Bonsai inference on AVX2](https://github.com/alesha-pro/llm.asm/pull/128), [4-bit inference on AVX1](https://github.com/alesha-pro/llm.asm/pull/126), and [batched quantized prefill](https://github.com/alesha-pro/llm.asm/pull/300).
  - **LLM serving** — [prompt prefix caching](https://github.com/alesha-pro/llm.asm/pull/417), [tokenization reuse](https://github.com/alesha-pro/llm.asm/pull/423), and [HTTP backpressure](https://github.com/alesha-pro/llm.asm/pull/426).
  - **Training** — [exact AdamW checkpoint resumption](https://github.com/alesha-pro/llm.asm/pull/127), [periodic checkpointing](https://github.com/alesha-pro/llm.asm/pull/200), and [sliding-window evaluation](https://github.com/alesha-pro/llm.asm/pull/286).
  - **Model tooling & runtime** — [BPE tokenizer optimization](https://github.com/alesha-pro/llm.asm/pull/194), [GGUF import without requantization](https://github.com/alesha-pro/llm.asm/pull/282), and [bare-metal UEFI model loading](https://github.com/alesha-pro/llm.asm/pull/224).

- **[Relate](https://github.com/relatedb/relate) (★854)** — [30 issues](https://github.com/relatedb/relate/issues?q=is%3Aissue+author%3AJayYun98) with patches and prototypes for Neo4j's embedded graph database: [Cypher query optimization](https://github.com/relatedb/relate/issues/1791), [hybrid search scoring](https://github.com/relatedb/relate/issues/1793), [full-text search optimization](https://github.com/relatedb/relate/issues/1792), and [vector search acceleration](https://github.com/relatedb/relate/issues/1999).

### my opensource
- **[Draftfit](https://github.com/JayYun98/Draftfit)** : Train and adapt speculative decoding drafts for LLM inference: DSpark, DFlash, DFlash2, EAGLE3, and official EAGLE4 checkpoints

## Research
- first author KDD 2023 (oral)
- WWW 2025 (poster).

Fast learner + follower

[LinkedIn](https://www.linkedin.com/in/jay-yun-43a917174/) · [Publications](https://orcid.org/0009-0001-3838-8843)
