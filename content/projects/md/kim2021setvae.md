
### Abstract
Generative modeling of set-structured data, such as point clouds, requires reasoning over local and global structures at various scales. However, adopting multi-scale frameworks for ordinary sequential data to a set-structured data is nontrivial as it should be invariant to the permutation of its elements. In this paper, we propose SetVAE, a hierarchical variational autoencoder for sets. Motivated by recent progress in set encoding, we build SetVAE upon attentive modules that first partition the set and project the partition back to the original cardinality. Exploiting this module, our hierarchical VAE learns latent variables at multiple scales, capturing coarse-to-fine dependency of the set elements while achieving permutation invariance. We evaluate our model on point cloud generation task and achieve competitive performance to the prior arts with substantially smaller model capacity. We qualitatively demonstrate that our model generalizes to unseen set sizes and learns interesting subset relations without supervision. Our implementation is available at https://github.com/jw9730/setvae.

<hr/>

## Generated Samples

We examine SetVAE using ShapeNet, SetMNIST, and Set-MultiMNIST datasets. For evaluation in ShapeNet, we compare the standard metrics including Minimum Matching Distance (MMD), Coverage (COV), and 1-Nearest Neighbor Accuracy (1-NNA). SetVAE achieves better or competitive performance to the prior arts using a much smaller number of parameters (8% to 45% of competitors). The results indicate that SetVAE generates realistic, high-quality point sets.

<img src='/content/projects/img/kim2021setvae/1.png' alt="IMG -1" class="medium-img center"/>
<img src='/content/projects/img/kim2021setvae/2.png' alt="IMG -2" class="large-img center"/>

<hr/>

## Cardinality disentanglement & generalization

Ideally, a generative model for sets should be able to disentangle the cardinality of a set from the rest of the generative factors (e.g., structure, style). We observe that SetVAE generates samples having consistent global structure with a varying number of elements. Surprisingly, SetVAE generalizes well to the cardinalities not seen during training. It shows that SetVAE disentangles the cardinality from the factors characterizing an object.

<img src='/content/projects/img/kim2021setvae/3.png' alt="IMG -3" class="medium-img center"/>
<img src='/content/projects/img/kim2021setvae/4.png' alt="IMG -4" class="large-img center"/>
<img src='/content/projects/img/kim2021setvae/5.png' alt="IMG -5" class="small-img center"/>
<img src='/content/projects/img/kim2021setvae/6.png' alt="IMG -6" class="large-img center"/>

<hr/>

## Coarse-to-file attention

SetVAE discovers interesting subset structures via hierarchical bottlenecks in ISAB and ABL. We observe that SetVAE attends to semantically interesting parts consistently across samples, such as wings and engines of an airplane, legs and backs of a chair, and even different instances of multiple digits.

<img src='/content/projects/img/kim2021setvae/7.png' alt="IMG -7" class="medium-img center"/>
<img src='/content/projects/img/kim2021setvae/8.png' alt="IMG -8" class="medium-img center"/>
<img src='/content/projects/img/kim2021setvae/9.png' alt="IMG -9" class="large-img center"/>
<img src='/content/projects/img/kim2021setvae/10.png' alt="IMG -10" class="large-img center"/>

<hr/>

## Categorical bounding boxes

SetVAE provides a solid exchangeability guarantee over sets, thus applicable to any set-structured data. To demonstrate this, we trained SetVAE on categorical bounding boxes in indoor scenes of the SUN-RGBD dataset. SetVAE generates plausible layouts, modeling a complicated distribution of discrete semantic categories and continuous spatial instantiation of objects.

<img src='/content/projects/img/kim2021setvae/11.png' alt="IMG -11" class="large-img center"/>

<hr/>

<!---
## MarkDown Playground

Hello, World!\
**Bold**\
*Italics*

# Header1
## Header2
### Header3
#### Header4
##### Header5

Katex is now working!
$$
f(\relax{x}) = \int_{-\infty}^\infty
f(\hat\xi)\,e^{2 \pi i \xi x}
\,d\xi
$$

$$
\begin{pmatrix}
a & b \\
c & d
\end{pmatrix}
$$

$$
x = \begin{cases}
a &\text{if } b \\
c &\text{if } d
\end{cases}
$$

Calculate the value of $s$ when $u = 10 \frac{m}{s}$ and $a = 2 \frac{m}{s^{2}}$ at $t = 1s$

~~~py
print('hello, world!')
~~~

`Code`

- [x] @mentions, #refs, [links](), **formatting**, and <del>tags</del> supported
- [x] list syntax required (any unordered or ordered list supported)
- [x] this is a complete item
- [ ] this is an incomplete item

First Header | Second Header
------------ | -------------
Content from cell 1 | Content from cell 2
Content in the first column | Content in the second column

-->

