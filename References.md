# References

This document lists the research papers that inspired the implementation and strategy of the Generative Dynamic Patch Attack (GDPA).

## Core Paper

*   **Generative Dynamic Patch Attack** (Liang et al., 2021)
    *   **Link**: [arXiv:2111.04266](https://arxiv.org/pdf/2111.04266)
    *   **Reason**: This is the primary paper implemented in this project. It introduces the framework for learning image-dependent patch patterns and locations.

## Foundational Inspiration & Components

*   **Adversarial Patch** (Brown et al., 2017)
    *   **Link**: [arXiv:1712.09665](https://arxiv.org/abs/1712.09665)
    *   **Reason**: **Mathematical Theory**. This paper introduced the concept of "patch attacks"—adversarial perturbations confined to a small region of the image rather than global noise. GDPA builds on this by making the patch dynamic.

*   **Very Deep Convolutional Networks for Large-Scale Image Recognition (VGG)** (Simonyan & Zisserman, 2014)
    *   **Link**: [arXiv:1409.1556](https://arxiv.org/abs/1409.1556)
    *   **Reason**: **Target Model Architecture**. The `VGG19` model is used as the primary "victim" classifier in our experiments (and in the original paper) to evaluate the attack success rate.

*   **ImageNet Classification with Deep Convolutional Neural Networks** (Krizhevsky et al., 2012)
    *   **Link**: [NeurIPS 2012](https://papers.nips.cc/paper/4824-imagenet-classification-with-deep-convolutional-neural-networks)
    *   **Reason**: **Dataset**. This project uses the `ImageNet` (ILSVRC) dataset structure and class labels for training and testing the attack.

*   **Explaining and Harnessing Adversarial Examples (FGSM)** (Goodfellow et al., 2014)
    *   **Link**: [arXiv:1412.6572](https://arxiv.org/abs/1412.6572)
    *   **Reason**: **Core Theory**. This paper established the fundamental math behind gradient-based adversarial attacks, which underpins the optimization process used to train the GDPA generator.

*   **Deep Residual Learning for Image Recognition (ResNet)** (He et al., 2015)
    *   **Link**: [arXiv:1512.03385](https://arxiv.org/abs/1512.03385)
    *   **Reason**: **Generator Architecture**. The "Attacker" model in GDPA uses a ResNet-based architecture (residual blocks) to effectively generate complex patch patterns from input images.
