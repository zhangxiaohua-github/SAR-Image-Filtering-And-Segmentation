# SAR / PolSAR Image Processing Software Documentation

This repository collects algorithm documentation for two **software tools** targeting Synthetic Aperture Radar (SAR) / fully polarimetric SAR (PolSAR) image processing. Both were developed by a team at the School of Automation Engineering, University of Electronic Science and Technology of China (UESTC), and each corresponds to a conference paper published at IEEE IGARSS.

> ⚠️ **Important note: this repository does not contain any source code.** `Filter` and `SSR_FCM` are both already-packaged standalone software tools (executables). The purpose of this repository is to document the algorithmic principles, paper references, and use cases behind them, so users can understand the technical background before obtaining the software itself and judge whether it fits their data and task. The installers/executables are not distributed with this repository — see the [Obtaining the Software](#obtaining-the-software) section below.

## Repository Contents

| Directory | Software | Core Algorithm | Problem Solved |
|---|---|---|---|
| [`Filter/`](Filter/) | **Filter** | HPD polarimetric decomposition + NLM-Lee joint filtering | Suppresses coherent speckle in fully polarimetric SAR images while preserving scattering features, serving as preprocessing for quantitative inversion |
| [`SSR_FCM/`](SSR_FCM/) | **SSR_FCM** | NCBS_FCM (comentropy-adaptive nonlocal Fuzzy C-Means) | Unsupervised SAR image segmentation, overcoming region inhomogeneity and broken boundaries caused by speckle |

The two tools can be used together to form a typical PolSAR/SAR image preprocessing pipeline:

```
Raw PolSAR image
      │
      ▼
  [Filter] HPD polarimetric-decomposition-guided NLM-Lee filtering  ──▶ Filtered image with suppressed speckle and preserved scattering features
      │
      ▼
 [SSR_FCM] NCBS_FCM nonlocal Fuzzy C-Means segmentation  ──▶ Segmentation result with consistent regions and clear boundaries
      │
      ▼
  Downstream quantitative inversion / land-cover classification / target recognition, etc.
```

## Software Details

### 1. Filter — PolSAR Image Filtering Software

Based on the "classify first, filter later" idea: a hybrid four-component polarimetric decomposition (HPD) first identifies the scattering-mechanism class of each pixel, then NLM-Lee filtering is performed only among pixels of the same class, maximizing the preservation of the original scattering features while suppressing speckle. Compared with traditional filters such as Box, Gauss, Mean-Shift, and Refined Lee, it reduces the scattering-feature preservation error (RMSE) by about an order of magnitude on real Radarsat-2 data.

See [`Filter/README.md`](Filter/README.md) for details, and [`Filter/docs/paper.pdf`](Filter/docs/paper.pdf) for the original paper.

> Zhang, P., Chen, Y., Chen, Y., Lu, Y., Xu, C. "A Filtering Algorithm Based on Polarization Decomposition for Better Preserving PolSAR Image Scattering Features." *IGARSS 2021*, pp. 5123–5126. DOI: [10.1109/IGARSS47720.2021.9553607](https://doi.org/10.1109/IGARSS47720.2021.9553607)

### 2. SSR_FCM — SAR Image Unsupervised Segmentation Software

Building on standard Fuzzy C-Means (FCM), this combines three improvements — nonlocal spatial information, comentropy-based adaptive smoothing weights, and a between-cluster scatter constraint — to form the NCBS_FCM algorithm, which effectively overcomes the region inhomogeneity and broken boundaries that speckle causes in cluster-based segmentation. In experiments on both simulated and real SAR images, its segmentation accuracy (SA) and Adjusted Rand Index (ARI) outperform mainstream FCM variants such as EnFCM, FRFCM, and FLIFCM.

See [`SSR_FCM/README.md`](SSR_FCM/README.md) for details, and [`SSR_FCM/docs/paper.pdf`](SSR_FCM/docs/paper.pdf) for the original paper.

> Zhang, P., Chen, Y., Chen, Y. "A Non-Local Fuzzy C-Means Clustering Segmentation Algorithm Based on Comentropy and Between-Cluster Scatter Matrix to Overcome the Inherent Coherence Speckles of SAR Images." *IGARSS 2022*, pp. 2967–2970. DOI: [10.1109/IGARSS46834.2022.9884294](https://doi.org/10.1109/IGARSS46834.2022.9884294)

## Directory Structure

```
.
├── README.md                 # This file: repository overview
├── Filter/
│   ├── README.md             # Filter software algorithm description and usage docs
│   └── docs/
│       └── paper.pdf         # Corresponding IGARSS 2021 paper
└── SSR_FCM/
    ├── README.md             # SSR_FCM software algorithm description and usage docs
    └── docs/
        └── paper.pdf         # Corresponding IGARSS 2022 paper
```

## Obtaining the Software

`Filter` and `SSR_FCM` are independently packaged software tools; this repository only provides documentation and algorithm descriptions, not the executables. To obtain the software itself, please contact the authors:

- Peng Zhang: zhang_peng@std.uestc.edu.cn
- Yan Chen: yanchen@uestc.edu.cn
- Affiliation: School of Automation Engineering, University of Electronic Science and Technology of China (UESTC)

## Citation

If you use the algorithms behind the software described in this repository in your research, please cite the corresponding paper (see the BibTeX entries in each subdirectory's README).

## License

The documentation content in this repository is released under [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) — please credit the source when reproducing or citing. Copyright of the paper PDFs belongs to the original authors and IEEE, and they are provided for study and reference only. The licensing terms for the software itself are governed by the license agreement actually provided by its distributor and are not covered by this repository's license.
