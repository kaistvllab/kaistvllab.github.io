
<img src='/content/projects/img/disentangled_representation_learning/1.png' alt="IMG -1" class="large-img center"/>

Figure 1. Learning to represent and synthesize data with disentangled representations.

A disentangled representation, whose axis aligns with generative factors of data, is beneficial for the transferability, interpretability, and fairness of the machine learning models. Thus, there have been increasing efforts in disentangled representation learning, where the problem is often formulated as a constrained generative modeling task based on frameworks such as VAE and GAN (Fig. 1). However, due to the challenging nature of the problem, existing approaches suffer from various issues. A representative example is the disentanglement-synthesis tradeoff, where VAEs show better disentanglement while producing low-fidelity images, and GANs produce high-fidelity images while being poor at disentanglement.

- **ID-GAN** ([ECCV’20](https://arxiv.org/abs/2001.04296))
  
    In this work, we present a simple method that achieves a better disentanglement-synthesis tradeoff. Specifically, we decompose the joint task of learning to represent and synthesize data with disentangled representations into two separate and successive learning problems. Thus, we first learn a disentangled representation using VAE-based models, and then distill the learned representation to GANs through information distillation loss for high-fidelity synthesis. Our framework works well on a variety of datasets, and easily generalizes to extremely challenging high-resolution images.
    
- **IIAE** ([NeurIPS'20](https://arxiv.org/abs/2012.04251))
  
    In this work, we consider the problem of cross-domain disentanglement, where the goal is learning representations partitioned into domain-invariant and domain-specific ones. Grounded in information theory, we cast the simultaneous learning of domain-invariant and domain-specific representations as a joint objective of multiple information constraints, which does not require adversarial training or gradient reversal layers. We derive a tractable bound of the objective and propose a generative model named Interaction Information Auto-Encoder (IIAE). Our approach reveals insights on the desirable representation for cross-domain disentanglement and its connection to VAEs. We demonstrate the validity of our model in the image-to-image translation and the cross-domain retrieval tasks. We further show that our model achieves the state-of-the-art performance in the zero-shot sketch-based image retrieval task, even without external knowledge.

