# Future Task Guidelines & Implementation Roadmap

This document serves as the primary instruction manual for continuing the GDPA project. It outlines the work completed so far, the datasets and models to be used, and the precise schema for the dataset construction and evaluation metrics.

## 1. Current Progress
*   **Original Verification**: Successfully replicated the GDPA paper's implementation using `VGG19` on a subset of `ImageNet`.
*   **Framework Setup**: Established a working repository with `GDPA_kaggle.ipynb` capable of training the generator, executing attacks, and visualizing results.
*   **Monitoring**: Integrated TensorBoard for monitoring Loss and Attack Success Rate (ASR).
*   **Codebase**: Organized the original source code into `Original Paper Implementation/` and created references.

---

## 2. Experimental Setup

### Datasets
We will expand the evaluation to the following three datasets:
1.  **ImageNet Validation Set** (Source: Kaggle)
2.  **VGGFace2** (Source: Kaggle)
3.  **Resisc45** (Source: Hugging Face)

### Victim Models
Attacks will be evaluated against these architectures:
1.  **ConvNext-Base**
2.  **Swin-v2**
3.  **Inception-v3**

**Important Note**: We will use the **ResNet-based Generator** (current implementation) for ALL experiments. We will **only change the Victim Model**. The Generator architecture remains constant to ensure fair comparison of attack success rates across different victim architectures.

### Patch Configuration
For *every* combination of Dataset and Victim Model, we will test three patch sizes:
*   **32x32** pixels
*   **48x48** pixels
*   **64x64** pixels

---

## 3. Dataset Construction Schema (The "Patched Dataset")

For each experiment (Combination of [Dataset] x [Model] x [Patch Size]), we must generate a new dataset .CSV or metadata file where **each row corresponds to a single image**.

### Required Columns/Features per Row:
*   **Victim Model Name**: (e.g., `ConvNext-Base`)
*   **Dataset Used**: (e.g., `Resisc45`)
*   **Patch Size (Pixels)**: (e.g., `32x32`)
*   **Patch Ratio**: (e.g., `0.02` - The size of the patch relative to the base image area)
*   **Patch Location**: `(x, y)` coordinates of the patch center (or top-left) on the image.
*   **Ground Truth Label**: The original class label provided by the dataset.
*   **Predicted Label (Clean)**: What the victim model predicts on the *clean* image (no patch).
*   **Adversarial Label**: What the victim model predicts on the *patched* image.
*   **Adversarial Target**: The specific target class we aimed for (if performing Targeted Attack). Leave as `None` or `N/A` for Untargeted.
*   **Confidence**: (Optional) The probability score of the predicted label.

---

## 4. Evaluation Metrics & Defenses

For each batch of experiments, calculate and record the following metrics to evaluate Attack Success and Defense Robustness:

1.  **Baseline Accuracy**: Standard accuracy of the model on clean images.
2.  **Adv-Accuracy (No Defense)**: Accuracy on patched images (Attack Success Rate is `1 - Adv-Accuracy`).
3.  **Defense: GroundingDINO**:
    *   `Adv-Accuracy (GroundingDINO + Mean)`: Mask patch + fill with mean color.
    *   `Adv-Accuracy (GroundingDINO + Zero)`: Mask patch + fill with black (zero).
    *   `Adv-Accuracy (GroundingDINO + Inpainting)`: Mask patch + fill using stable diffusion/inpainting.
    *   `mIoU`: Mean Intersection over Union (Patch Detection Accuracy).
4.  **Defense: SAM (Segment Anything Model)**:
    *   `Adv-Accuracy (SAM)`
    *   `mIoU`
5.  **Defense: GroundedSAM**:
    *   `Adv-Accuracy (GroundedSAM)`
    *   `mIoU`

---

## 5. Reference Policy
**Rule**: Whenever a new paper, model, or technique is implemented, immediately add it to `References.md`.
*   Prioritize recent papers (2023-2025).
*   Cite the specific reason (Dataset source, Model architecture, Defense mechanism, etc.). 
