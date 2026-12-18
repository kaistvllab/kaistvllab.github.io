
<img src='/content/projects/thumbnail/geometric_deep_learning.png' alt="Geometric Deep Learning" class="medium-img center"/>

<p style="text-align:center">Figure 1. Permutation symmetry of graphs.</p>

A longstanding challenge in deep learning is building models that can learn from limited data and generalize robustly to previously unseen circumstances. While modern neural networks have achieved remarkable success across vision and language, they require an enormous amount of data and struggle when inputs are presented in unfamiliar ways.

One principled approach to this challenge is to incorporate our knowledge of invariance, specifying how the semantics of data remain unchanged under structured transformations. A classifier that knows rotations preserve object identity can reliably generalize from upright examples to rotated ones without seeing them during training. This insight has driven a decade of research into methods exploiting symmetry groups of geometric transformations, with applications including robotics, physics simulation, drug discovery, and recommendation systems.

The dominant paradigm leverages symmetries through specialized architectures, such as group-convolutional and message-passing networks, whose weight-sharing is constrained to respect specific symmetries. While effective, this approach has significant limitations. Each new symmetry requires custom architecture design, often incurring substantial implementation complexity and restricted expressive power. More critically, these specialized structures are incompatible with general-purpose architectures like transformers, limiting the ability to transfer knowledge from data-abundant domains to problems with different symmetries. This motivates the central question of this project: **Can we harness the generalization benefits of symmetry while remaining fully compatible with arbitrary neural architectures?**

This project answers this question affirmatively by developing architecture-agnostic methods for endowing neural networks with invariance and equivariance to arbitrary symmetries. By decoupling symmetry from architectural design, these methods achieve robust generalization while leveraging the scalability and transferable knowledge of general-purpose models. Together, these contributions expand geometric deep learning beyond specialized architectures, enabling practitioners to incorporate symmetry into any model and opening new research directions at the intersection of symmetry and generalization.

---
#### **Publications**

**Architecture-Agnostic Invariance**

· Olejniczak et al., [What are the Right Symmetries for Formal Theorem Proving?](https://arxiv.org/abs/2605.22257) (ICML 2026 AI4Math Workshop)

· Huang et al., [RelAgent: LLM Agents as Data Scientists for Relational Learning](https://arxiv.org/abs/2605.07840) (ICML 2026 GFM Workshop)

· Kim et al., [Inverting Data Transformations via Diffusion Sampling](https://arxiv.org/abs/2602.08267) (ICML 2026)

· Kim et al., [Flock: A Knowledge Graph Foundation Model via Learning on Random Walks](https://arxiv.org/abs/2510.01510) (ICLR 2026)

· Kim et al., [Revisiting Random Walks for Learning on Graphs](https://arxiv.org/abs/2407.01214) (ICLR 2025 <span style="color:red">Spotlight Presentation</span>)

· Nguyen et al., [Learning Symmetrization for Equivariance with Orbit Distance Minimization](https://arxiv.org/abs/2311.07143) (NeurIPS 2023 NeurReps Workshop)

· Kim et al., [Learning Probabilistic Symmetrization for Architecture Agnostic Equivariance](https://arxiv.org/abs/2306.02866) (NeurIPS 2023 <span style="color:red">Spotlight Presentation</span>)

**Transformers, Graphs, Hypergraphs, and Structured Data**

· Cho et al., [3D Denoisers are Good 2D Teachers: Molecular Pretraining via Denoising and Cross-Modal Distillation](https://arxiv.org/abs/2309.04062) (AAAI 2025 <span style="color:red">Oral Presentation</span>)

· Kim et al., [Pure Transformers are Powerful Graph Learners](https://arxiv.org/abs/2207.02505) (NeurIPS 2022)

· Kim et al., [Equivariant Hypergraph Neural Networks](https://arxiv.org/abs/2208.10428) (ECCV 2022)

· Kim et al., [Transformers Generalize DeepSets and Can be Extended to Graphs and Hypergraphs](https://arxiv.org/abs/2110.14416) (NeurIPS 2021)

· Kim et al., [SetVAE: Learning Hierarchical Composition for Generative Modeling of Set-Structured Data](https://arxiv.org/abs/2103.15619) (CVPR 2021)
