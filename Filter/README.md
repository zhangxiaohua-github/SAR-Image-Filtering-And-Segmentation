# Filter — HPD Polarimetric-Decomposition-Guided NLM-Lee Filtering Software for Fully Polarimetric SAR

> **This directory does not contain source code.** `Filter` is an already-packaged executable software tool (a filtering utility); this directory only holds its algorithm description, paper citation, and usage documentation, to help users understand the software's technical background and applicable scenarios. For the software itself (installer/executable), see the repository [Releases](../../releases) or contact the authors.

## Overview

`Filter` is a speckle-suppression software tool for fully polarimetric Synthetic Aperture Radar (PolSAR) images, designed specifically for **preprocessing before quantitative inversion**. Compared with traditional filters (Box, Gauss, Mean-Shift, Refined Lee, etc.), `Filter` effectively suppresses speckle noise and preserves structural edges while significantly better preserving the image's original **scattering features**, thereby improving the accuracy of downstream quantitative inversion (e.g., crop yield estimation, soil parameter inversion).

The algorithm behind this software comes from the following conference paper:

> P. Zhang, Y. Chen, Y. Chen, Y. Lu, C. Xu, "A Filtering Algorithm Based on Polarization Decomposition for Better Preserving PolSAR Image Scattering Features," *2021 IEEE International Geoscience and Remote Sensing Symposium (IGARSS)*, pp. 5123–5126, 2021. DOI: [10.1109/IGARSS47720.2021.9553607](https://doi.org/10.1109/IGARSS47720.2021.9553607)

The full paper is available at [`docs/paper.pdf`](docs/paper.pdf).

## Motivation

Quantitative inversion from PolSAR images (e.g., crop yield estimation, soil parameter extraction) is highly sensitive to the image's scattering-mechanism information. However, most existing filtering algorithms perform "one-size-fits-all" spatial smoothing, which, while suppressing speckle, often blends the scattering features of different land-cover types together. This shifts the scattering mechanism of the filtered image and reduces the accuracy of downstream quantitative inversion.

`Filter` adopts the core idea of **"classify first, filter later"**: it first uses polarimetric decomposition to identify the scattering-mechanism class of each pixel, then performs smoothing filtering only among pixels with the same scattering mechanism, fundamentally avoiding cross-contamination of scattering information between different land-cover classes.

## Algorithm

The software's processing pipeline consists of the following core steps:

### 1. De-orientation
A de-orientation rotation transform is applied to the raw polarimetric coherency matrix `T`, removing polarimetric distortion caused by terrain relief and azimuth effects, yielding a de-oriented coherency matrix `T⁰` that provides a cleaner input for the subsequent polarimetric decomposition.

### 2. HPD — Hybrid Polarimetric Decomposition
Building on the de-oriented coherency matrix, this combines ideas from **Yamaguchi four-component decomposition** and **Pauli decomposition** to compute a scattering feature vector for each pixel:

- **Ps**: surface scattering power
- **Pd**: double-bounce scattering power
- **Pv**: volume scattering power
- **Pc**: helix scattering power

Compared with traditional Freeman-Durden decomposition, the HPD method avoids the classification error introduced by the volume-scattering model assumption, yielding a more reliable scattering-mechanism vector `V_HPD = [Ps, Pd, Pv, Pc]`.

### 3. Polarization Similarity Determination
For any two pixels within a search window, similarity of their HPD scattering vectors is measured along two dimensions — **directional similarity Sₛ** (cosine of the vector angle) and **magnitude similarity Sₚ** — which are multiplied to obtain the combined polarization similarity `S_psp`. When `S_psp` exceeds an adaptive threshold `Th_psp` (adaptively derived from the number of looks L and a shape factor), the two pixels are judged to belong to the **same land-cover class**, partitioning the pixels within the search domain into a number of "same-class pixel sets."

### 4. NLM-Lee Joint Filtering
After same-class pixel selection, filtering is performed only **within each same-class pixel set**:
- First, **Lee filtering** (the classic minimum-mean-square-error SAR speckle filter) computes a local estimate for each pixel;
- Then, the **Non-Local Means (NLM)** algorithm performs a weighted fusion of the pixel estimates within the same land-cover set, with weights adaptively determined by patch similarity.

This triple combination of "classification + local statistics + nonlocal weighting" (NLM-Lee) retains the Lee filter's adaptation to the statistical properties of speckle while leveraging NLM's patch-similarity to achieve better edge preservation.

## Key Features

| Feature | Description |
|---|---|
| Classification-first | Uses HPD polarimetric decomposition to distinguish scattering types beforehand, avoiding cross-class filtering |
| Scattering-feature preservation | Significantly reduces the RMSE of Pauli decomposition components (odd-bounce, 0°/45° even-bounce scattering) before vs. after filtering |
| Structure preservation | Combines NLM patch similarity to better preserve edges and texture structure |
| Generality | The algorithm is derived generically from the polarimetric covariance matrix and applies to fully polarimetric SAR data from different sources |

## Performance (Paper Results)

Experimental data: Radarsat-2 fully polarimetric SAR image; compared against the Box Filter, Gauss Filter, Mean-Shift Filter, and Refined Lee Filter from the commercial software PIE-SAR.

Evaluation metrics:
- **ENL** (Equivalent Number of Looks): measures the degree of speckle suppression — higher is better
- **EPI** (Edge Preservation Index): measures edge/structure preservation ability — closer to 1 is better
- **RMSE** (scattering power root-mean-square error): measures the shift of the three Pauli decomposition components (odd-bounce, 0° even-bounce, 45° even-bounce scattering) before vs. after filtering — smaller means better scattering-feature preservation

| Algorithm | ENL | EPI | RMSE (odd-bounce) | RMSE (0° even-bounce) | RMSE (45° even-bounce) |
|---|---|---|---|---|---|
| Box Filter | 11.57 | 0.443 | 17.54 | 22.04 | 16.52 |
| Gauss Filter | 12.03 | 0.572 | 14.46 | 17.45 | 13.73 |
| Mean-Shift Filter | 11.70 | 0.610 | 22.19 | 25.72 | 17.18 |
| Refined Lee Filter | 11.89 | 0.492 | 20.23 | 24.29 | 17.40 |
| **This software (Filter)** | **16.53** | **0.968** | **3.04** | **2.05** | **1.18** |

As shown, this software outperforms the compared algorithms in both speckle suppression (highest ENL) and edge preservation (EPI closest to 1), while achieving an order-of-magnitude improvement in scattering-feature preservation (RMSE).

## Applicable Scenarios

- Speckle preprocessing for fully polarimetric SAR (PolSAR) images
- Filtering preprocessing before quantitative inversion (crop growth/yield estimation, soil parameter inversion, etc.)
- Downstream tasks such as polarimetric target decomposition and land-cover classification that require high scattering-mechanism fidelity

## Input / Output

- **Input**: the polarimetric covariance matrix `C3` or coherency matrix `T3` of a fully polarimetric SAR image (matrix data obtained after preprocessing fully polarimetric data such as Radarsat-2 or Gaofen-3)
- **Output**: the filtered polarimetric covariance/coherency matrix, usable directly for Pauli decomposition, polarimetric target decomposition, quantitative inversion, and other downstream processing

## Citation

If you use the algorithm behind this software in your research, please cite:

```bibtex
@inproceedings{zhang2021filtering,
  title     = {A Filtering Algorithm Based on Polarization Decomposition for Better Preserving PolSAR Image Scattering Features},
  author    = {Zhang, Peng and Chen, Yan and Chen, Yunping and Lu, Youchun and Xu, Chunliang},
  booktitle = {2021 IEEE International Geoscience and Remote Sensing Symposium (IGARSS)},
  pages     = {5123--5126},
  year      = {2021},
  doi       = {10.1109/IGARSS47720.2021.9553607}
}
```

## Related Work

1. Yang, Y., et al. "Improved PolSAR Speckle Filter Based on Structural Judgment and Improved Four-Components Polarimetric Decomposition." *ICSPCC*, 2017.
2. Yamaguchi, Y., et al. "Four-component scattering model for polarimetric SAR image decomposition." *IEEE TGRS*, 43(8):1699-1706, 2005.
3. Lee, J.S. "Digital image enhancement and noise filtering by use of local statistics." *IEEE TPAMI*, 2(2):165-8, 1980.

## Obtaining the Software

This directory only provides algorithm documentation. For the executable, see the instructions in the repository root README, or contact the paper's authors: zhang_peng@std.uestc.edu.cn.
