
<!-- <p style="text-align:center">Figure 1. Improving foundation models after pretraining through inference-time adaptation, model composition, and efficient computation.</p> -->

We develop methods for improving foundation models after large-scale pretraining. As vision, language, and multimodal models continue to grow, it becomes increasingly expensive to retrain or fine-tune separate models for every task, domain, or deployment constraint. Our work therefore focuses on post-training and inference-time techniques that can adapt, analyze, compress, or compose pretrained models with minimal additional cost.

This line of research covers a broad range of topics, including model merging, adaptive pruning, token compression, and interpreting the inference-time behavior of the models. By studying both the internal behavior and the computational structure of foundation models, we aim to make them more efficient, modular, interpretable, and reusable across diverse downstream settings.

---
#### **Publications**

**Attention Analysis and Inference-Time Behavior**

· Choi et al., [When Sinks Help or Hurt: Unified Framework for Attention Sink in Large Vision-Language Models](https://arxiv.org/abs/2604.03316) (ECCV 2026)

· Suleymanzade et al., [MUX: Continuous Reasoning via Multiplexed Tokens](https://openreview.net/forum?id=Ee78Uqsq0a) (arXiv 2026)

**Model Merging and Post-Training Composition**

· Lee et al., [AdaRank: Adaptive Rank Pruning for Enhanced Model Merging](https://arxiv.org/abs/2503.22178) (ICLR 2026)

· Choi et al., [Revisiting Weight Averaging for Model Merging](https://arxiv.org/abs/2412.12153) (arXiv 2024)

**Token Compression and Efficient Computation**

· Lee et al., [Variable-Length Tokenization via Learnable Global Merging for Diffusion Transformers](https://arxiv.org/abs/2606.20076) (ICML 2026)

· Lee et al., [Learning to Merge Tokens via Decoupled Embedding for Efficient Vision Transformers](https://openreview.net/forum?id=pVPyCgXv57) (NeurIPS 2024)

· Cho et al., [Transformers meet Stochastic Block Models: Attention with Data-Adaptive Sparsity and Cost](https://arxiv.org/pdf/2210.15541.pdf) (NeurIPS 2022)
