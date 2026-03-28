# Essential Papers for Mastering LLMs & Transformers

**The Top 26 Core Papers** that distill ~90% of modern LLM advancements — from foundational Transformers to scaling laws, alignment, reasoning, MoE architectures, and agentic systems.

**Curated by:** Ahmad Osman ([@TheAhmadOsman](https://x.com/TheAhmadOsman))  
**Endorsed by:** Elon Musk (March 2026)  

> “Implement those and you’ve captured ~90% of the alpha behind modern LLMs. Everything else is garnish.”  
> — @TheAhmadOsman

**Original X Post:** [https://x.com/TheAhmadOsman/status/2037658069396815884](https://x.com/TheAhmadOsman/status/2037658069396815884)

This repository provides a clean, linkable reference for the full list with direct links to every original paper, technical report, or blog post. Perfect for self-study, research, or building your own LLM implementations.

## Recommended Reading Order

The papers are ordered progressively: start with core attention mechanisms, move through scaling & architecture, then alignment & reasoning, and finally MoE + modern techniques.

| #  | Title                                                                 | Authors / Year                  | Key Insight (from original post)                                                                 | Original Source |
|----|-----------------------------------------------------------------------|---------------------------------|--------------------------------------------------------------------------------------------------|-----------------|
| 1  | Attention Is All You Need                                            | Vaswani et al., 2017           | The original Transformer paper. Covers self-attention, multi-head attention, and encoder-decoder structure. | [arXiv:1706.03762](https://arxiv.org/abs/1706.03762) |
| 2  | The Illustrated Transformer                                          | Jay Alammar, 2018              | Great intuition builder for understanding attention and tensor flow before diving into implementations. | [Blog](https://jalammar.github.io/illustrated-transformer/) |
| 3  | BERT: Pre-training of Deep Bidirectional Transformers                | Devlin et al., 2018            | Encoder-side fundamentals, masked language modeling, and representation learning.                | [arXiv:1810.04805](https://arxiv.org/abs/1810.04805) |
| 4  | Language Models are Few-Shot Learners (GPT-3)                        | Brown et al., 2020             | Established in-context learning as a real capability and shifted how prompting is understood.    | [arXiv:2005.14165](https://arxiv.org/abs/2005.14165) |
| 5  | Scaling Laws for Neural Language Models                              | Kaplan et al., 2020            | First clean empirical scaling framework for parameters, data, and compute.                       | [arXiv:2001.08361](https://arxiv.org/abs/2001.08361) |
| 6  | Training Compute-Optimal Large Language Models (Chinchilla)          | Hoffmann et al., 2022          | Demonstrated that token count matters more than parameter count for a fixed compute budget.      | [arXiv:2203.15556](https://arxiv.org/abs/2203.15556) |
| 7  | LLaMA: Open and Efficient Foundation Language Models                 | Touvron et al., 2023           | Triggered the open-weight era. Introduced RMSNorm, SwiGLU, and RoPE as standard practice.        | [arXiv:2302.13971](https://arxiv.org/abs/2302.13971) |
| 8  | RoFormer: Rotary Position Embedding                                  | Su et al., 2021                | Positional encoding that became the modern default for long-context LLMs.                        | [arXiv:2104.09864](https://arxiv.org/abs/2104.09864) |
| 9  | FlashAttention                                                       | Dao et al., 2022               | Memory-efficient attention that enabled long context windows and high-throughput inference.      | [arXiv:2205.14135](https://arxiv.org/abs/2205.14135) |
| 10 | Retrieval-Augmented Generation (RAG)                                 | Lewis et al., 2020             | Combines parametric models with external knowledge sources. Foundational for grounded systems.    | [arXiv:2005.11401](https://arxiv.org/abs/2005.11401) |
| 11 | Training Language Models to Follow Instructions with Human Feedback (InstructGPT) | Ouyang et al., 2022 | The modern post-training and alignment blueprint that instruction-tuned models follow.           | [arXiv:2203.02155](https://arxiv.org/abs/2203.02155) |
| 12 | Direct Preference Optimization (DPO)                                 | Rafailov et al., 2023          | A simpler and more stable alternative to PPO-based RLHF.                                         | [arXiv:2305.18290](https://arxiv.org/abs/2305.18290) |
| 13 | Chain-of-Thought Prompting Elicits Reasoning in Large Language Models | Wei et al., 2022              | Demonstrated that reasoning can be elicited through prompting alone.                             | [arXiv:2201.11903](https://arxiv.org/abs/2201.11903) |
| 14 | ReAct: Reasoning and Acting                                          | Yao et al., 2022 / ICLR 2023   | The foundation of agentic systems. Combines reasoning traces with tool use.                      | [arXiv:2210.03629](https://arxiv.org/abs/2210.03629) |
| 15 | DeepSeek-R1: Incentivizing Reasoning Capability in LLMs via Reinforcement Learning | Guo et al., 2025 | Proved that large-scale RL without supervised data can induce self-verification and structured reasoning. | [arXiv:2501.12948](https://arxiv.org/abs/2501.12948) |
| 16 | Qwen3 Technical Report                                               | Yang et al., 2025              | Modern architecture overview. Introduced unified MoE with Thinking Mode / Non-Thinking Mode.     | [arXiv:2505.09388](https://arxiv.org/abs/2505.09388) |
| 17 | Outrageously Large Neural Networks: Sparsely-Gated Mixture of Experts | Shazeer et al., 2017          | The modern MoE ignition point. Conditional computation at scale.                                 | [arXiv:1701.06538](https://arxiv.org/abs/1701.06538) |
| 18 | Switch Transformers                                                  | Fedus et al., 2021             | Simplified MoE routing using single-expert activation. Key to stabilizing trillion-parameter training. | [arXiv:2101.03961](https://arxiv.org/abs/2101.03961) |
| 19 | Mixtral of Experts                                                   | Mistral AI, 2024               | Open-weight MoE that proved sparse models can match dense quality while running at small-model inference cost. | [arXiv:2401.04088](https://arxiv.org/abs/2401.04088) |
| 20 | Sparse Upcycling: Training Mixture-of-Experts from Dense Checkpoints | Komatsuzaki et al., 2022 / ICLR 2023 | Practical technique for converting dense checkpoints into MoE models. Critical for compute reuse. | [arXiv:2212.05055](https://arxiv.org/abs/2212.05055) |
| 21 | The Platonic Representation Hypothesis                               | Huh et al., 2024               | Evidence that scaled models converge toward shared internal representations across modalities.   | [arXiv:2405.07987](https://arxiv.org/abs/2405.07987) |
| 22 | Textbooks Are All You Need                                           | Gunasekar et al., 2023         | Demonstrated that high-quality synthetic data allows small models to outperform much larger ones. | [arXiv:2306.11644](https://arxiv.org/abs/2306.11644) |
| 23 | Scaling Monosemanticity: Extracting Interpretable Features from Claude 3 Sonnet | Templeton et al., 2024 | The biggest leap in mechanistic interpretability. Decomposes neural networks into millions of interpretable features. | [Anthropic Blog](https://transformer-circuits.pub/2024/scaling-monosemanticity/) |
| 24 | PaLM: Scaling Language Modeling with Pathways                        | Chowdhery et al., 2022         | A masterclass in large-scale training orchestration across thousands of accelerators.            | [arXiv:2204.02311](https://arxiv.org/abs/2204.02311) |
| 25 | GLaM: Generalist Language Model                                      | Du et al., 2022                | Validated MoE scaling economics with massive total parameters but small active parameter counts. | [arXiv:2112.06905](https://arxiv.org/abs/2112.06905) |
| 26 | The Smol Training Playbook                                           | Hugging Face, 2025             | Practical end-to-end handbook for efficiently training language models.                          | [Hugging Face Space](https://huggingface.co/spaces/HuggingFaceTB/smol-training-playbook) |

## Bonus Material

These are additional foundational or complementary works mentioned in the original post:

- **T5: Exploring the Limits of Transfer Learning with a Unified Text-to-Text Transformer** (Raffel et al., 2019) — [arXiv:1910.10683](https://arxiv.org/abs/1910.10683)
- **Toolformer** (Schick et al., 2023) — [arXiv:2302.04761](https://arxiv.org/abs/2302.04761)
- **GShard** (Lepikhin et al., 2020) — [arXiv:2006.16668](https://arxiv.org/abs/2006.16668)
- **Adaptive Mixtures of Local Experts** (Jacobs et al., 1991) — Classic MoE paper (pre-arXiv era; available via academic search)
- **Hierarchical Mixtures of Experts** (Jordan & Jacobs, 1994) — Classic MoE paper (pre-arXiv era; available via academic search)

## How to Use This List

- **Beginners**: Start with #1–#4 for intuition, then #5–#6 for scaling.
- **Practitioners**: Focus on #7–#9 (LLaMA + FlashAttention + RoPE) and #11–#12 (alignment).
- **Advanced builders**: Dive into #15–#20 (reasoning + MoE) and #26 (Smol Playbook) for production-ready techniques.
- **Implementers**: Pair each paper with its code (many have official GitHub repos linked in the PDFs).

Feel free to fork this repo, add implementations, notebooks, or summaries. Contributions welcome!

---

**Credit**  
This README is based entirely on the public list shared by Ahmad Osman. All links point to the official original sources. If you use this list in your work, please credit the curator.

Star this repo if it helps you on your LLM journey! 🚀
