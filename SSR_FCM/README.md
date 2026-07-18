# SSR_FCM — NCBS_FCM Nonlocal Fuzzy C-Means SAR Image Segmentation Software

> **This directory does not contain source code.** `SSR_FCM` is an already-packaged executable software tool (an image segmentation utility); this directory only holds its algorithm description, paper citation, and usage documentation, to help users understand the software's technical background and applicable scenarios. For the software itself (installer/executable), see the repository [Releases](../../releases) or contact the authors.

## Overview

`SSR_FCM` is an unsupervised segmentation software tool for Synthetic Aperture Radar (SAR) images, with **NCBS_FCM** (**N**onlocal Fuzzy C-Means with **C**omentropy and **B**etween-cluster **S**catter matrix) as its core algorithm.

Standard Fuzzy C-Means (FCM) and its existing improved variants commonly suffer from speckle noise interference when processing SAR images, leading to region inhomogeneity, broken boundaries, and large numbers of misclassified pixels. `SSR_FCM` introduces three key improvements — **nonlocal spatial information**, **adaptive weighting parameters**, and a **between-cluster scatter constraint** — achieving a better balance between noise robustness and boundary/detail preservation, significantly improving the region consistency and boundary accuracy of SAR image segmentation.

The algorithm behind this software comes from the following conference paper:

> P. Zhang, Y. Chen, Y. Chen, "A Non-Local Fuzzy C-Means Clustering Segmentation Algorithm Based on Comentropy and Between-Cluster Scatter Matrix to Overcome the Inherent Coherence Speckles of SAR Images," *2022 IEEE International Geoscience and Remote Sensing Symposium (IGARSS)*, pp. 2967–2970, 2022. DOI: [10.1109/IGARSS46834.2022.9884294](https://doi.org/10.1109/IGARSS46834.2022.9884294)

The full paper is available at [`docs/paper.pdf`](docs/paper.pdf).

## Motivation

SAR image segmentation is a key preprocessing step for downstream land-cover interpretation. However, due to SAR's inherent coherent imaging mechanism, images naturally contain multiplicative speckle noise, which causes:

- **Threshold segmentation**: results show large amounts of fragmented "ripple" artifacts, making land-cover boundaries hard to identify;
- **Edge-detection-based segmentation**: object contours appear as broken "dashed lines" under speckle interference, making reliable edges hard to obtain;
- **Region-based segmentation (including traditional FCM clustering)**: clustering results are sensitive to noise, with poor within-region consistency and many misclassified pixels;
- **Deep learning methods**: limited applicability due to SAR-labeled datasets being far smaller in scale than optical-image datasets.

`SSR_FCM` addresses these issues with three key enhancements to the standard FCM objective function.

## Algorithm

### 1. Nonlocal Spatial Information Term
Drawing on the idea of Non-Local Means (NLM) denoising, instead of being restricted to a pixel's local neighborhood window, a larger search window is used, and pixel intensities are weighted-averaged based on patch similarity, obtaining a nonlocal mean estimate that more fully exploits the image's self-similar structure to suppress speckle.

### 2. Improved Similarity Measure
Standard NLM is prone to detail loss at boundary pixels due to interference from dissimilar neighboring patches. The software introduces an **adaptive binary weighting function**: only when the intensity difference between the center pixel and a neighboring pixel is smaller than a threshold `ts` is it included in the similarity computation, pre-excluding points that differ too much from the center pixel — preserving denoising ability while better protecting boundary detail.

### 3. Comentropy-Based Adaptive Weighting Parameter
The weight of the nonlocal term, `α` (denoted per-pixel as `λᵢ`), is no longer a fixed global value but is instead computed adaptively from the **comentropy of the local intensity histogram**: regions with complex texture and high information entropy automatically reduce the nonlocal smoothing weight to preserve detail, while regions with uniform texture and low information entropy increase the weight to strengthen denoising — achieving an **adaptive balance between speckle suppression and edge/detail preservation**.

### 4. Between-Cluster Scatter Constraint Term
The standard FCM objective function only constrains "within-cluster compactness" (within-cluster scattering) without explicitly constraining "between-cluster separability" (between-cluster scattering). `SSR_FCM` additionally introduces the trace of the between-cluster scatter matrix, `tr(M_B)`, as a negative constraint term in the objective function, simultaneously driving **tighter within-cluster compactness and greater between-cluster separation**. The cluster-center update is adjusted adaptively accordingly, giving the algorithm stronger adaptability across different image types.

### 5. Combined Objective Function
Combining the three terms above yields the NCBS_FCM objective function:

```
Jm = Σ uᵏᵢᵐ‖xᵢ - vₖ‖² + λᵢ Σ uᵏᵢᵐ‖x̃ᵢ - vₖ‖² - Σ μₖ uᵏᵢᵐ‖x̄ - vₖ‖²
```

where the first term is the standard FCM within-cluster distance term, the second is the nonlocal spatial information term (with adaptive weight `λᵢ`), and the third is the between-cluster scatter constraint term (with weight `μₖ` adaptively determined by the ratio of the minimum distance between cluster centers to the global scatter). The objective function is solved via the Lagrange multiplier method, iteratively updating the membership matrix `uₖᵢ` and cluster centers `vₖ`.

## Key Features

| Feature | Description |
|---|---|
| Nonlocal denoising | Suppresses speckle using patch similarity over a larger search window, with strong noise robustness |
| Adaptive smoothing weight | Automatically adjusts smoothing strength based on local comentropy, balancing denoising and detail preservation |
| Between-cluster separability constraint | Introduces a between-cluster scatter term to improve cluster-center distinctiveness and segmentation robustness |
| No ground truth required | Suitable for unsupervised segmentation of real SAR images lacking ground-truth land-cover annotations |

## Performance (Paper Results)

### Simulated Image Experiments
On simulated SAR images with superimposed salt-and-pepper noise, Gaussian noise, and speckle noise (speckle=0.05), compared against mainstream FCM variants including EnFCM, FCM, FLIFCM, FRFCM, IFCM, IFFCM, and MFCM, using **Segmentation Accuracy (SA)** and **Adjusted Rand Index (ARI)** as metrics:

| Algorithm | SA | ARI |
|---|---|---|
| EnFCM | 0.7359 | 0.5162 |
| FCM | 0.7165 | 0.4702 |
| FLIFCM | 0.9551 | 0.8835 |
| FRFCM | 0.9069 | 0.7996 |
| IFCM | 0.7196 | 0.4746 |
| IFFCM | 0.7136 | 0.4668 |
| MFCM | 0.5347 | 0.3603 |
| **NCBS_FCM (this software)** | **0.9655** | **0.9089** |

NCBS_FCM achieves the best SA and ARI scores among all compared algorithms.

### Real Image Experiments
Visual evaluation on a real RadarSat-2 SAR image (a mixed scene of buildings, grassland, runways, etc.) shows that:
- All algorithms extract road and grassland boundaries reasonably well;
- However, pixels within grassland regions are noticeably misclassified by most of the compared algorithms;
- Building regions, affected by speckle, have interlaced internal texture and blurred boundaries, making them the most difficult regions to segment — NCBS_FCM still maintains relatively accurate region boundaries and good region consistency in these areas, and better preserves scattered small targets and fine details in the image.

## Applicable Scenarios

- Unsupervised land-cover segmentation of SAR images (buildings, roads, vegetation, water bodies, etc.)
- Scenarios severely affected by speckle noise where traditional clustering methods perform poorly
- Remote sensing image preprocessing tasks that lack manual annotation and require unsupervised segmentation

## Input / Output

- **Input**: single-polarization or intensity-composite (e.g., SPAN) SAR grayscale image
- **Output**: a pixel-level segmentation/cluster label map, usable for downstream land-cover classification, change detection, and other analyses

## Citation

If you use the algorithm behind this software in your research, please cite:

```bibtex
@inproceedings{zhang2022ncbsfcm,
  title     = {A Non-Local Fuzzy C-Means Clustering Segmentation Algorithm Based on Comentropy and Between-Cluster Scatter Matrix to Overcome the Inherent Coherence Speckles of SAR Images},
  author    = {Zhang, Peng and Chen, Yan and Chen, Yunping},
  booktitle = {2022 IEEE International Geoscience and Remote Sensing Symposium (IGARSS)},
  pages     = {2967--2970},
  year      = {2022},
  doi       = {10.1109/IGARSS46834.2022.9884294}
}
```

## Related Work

1. Ji, J., Wang, K-L. "A robust nonlocal fuzzy clustering algorithm with between-cluster separation measure for SAR image segmentation." *IEEE JSTARS*, 7(12):4929-4936, 2014.
2. Buades, A., Coll, B., Morel, J-M. "A non-local algorithm for image denoising." *CVPR*, 2005.
3. Mukhopadhyay, A., Maulik, U. "A multi-objective approach to MR brain image segmentation." *Applied Soft Computing*, 11(1):872-880, 2011.

## Obtaining the Software

This directory only provides algorithm documentation. For the executable, see the instructions in the repository root README, or contact the paper's authors: yanchen@uestc.edu.cn.
