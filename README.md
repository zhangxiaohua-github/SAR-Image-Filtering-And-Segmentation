# SAR / PolSAR 影像处理软件文档库

本仓库收录两款面向合成孔径雷达（SAR）/ 全极化 SAR（PolSAR）影像处理的**软件工具**的算法说明文档，二者均由电子科技大学自动化工程学院团队研发，并对应各自发表于 IEEE IGARSS 的会议论文。

> ⚠️ **重要说明：本仓库不包含任何源代码。** `Filter` 与 `SSR_FCM` 均为已经封装完成的独立软件（可执行工具），本仓库的作用是整理、说明它们所依据的算法原理、论文出处与使用场景，方便使用者在获取软件本体前先了解其技术背景，判断是否适用于自己的数据和任务。软件的安装包/可执行文件不随本仓库发布，如需获取请参见下方 [获取软件](#获取软件) 部分。

## 仓库内容

| 目录 | 软件 | 核心算法 | 解决的问题 |
|---|---|---|---|
| [`Filter/`](Filter/) | **Filter** | HPD 极化分解 + NLM-Lee 联合滤波 | 全极化 SAR 影像相干斑抑制，同时保护散射特征，服务于定量反演前处理 |
| [`SSR_FCM/`](SSR_FCM/) | **SSR_FCM** | NCBS_FCM（共熵自适应非局部模糊 C 均值） | SAR 影像非监督分割，克服相干斑导致的区域不均匀与边界破碎问题 |

两款软件可以串联使用，构成一条典型的 PolSAR/SAR 影像预处理流水线：

```
原始 PolSAR 影像
      │
      ▼
  [Filter] HPD 极化分解引导的 NLM-Lee 滤波  ──▶ 抑制相干斑、保护散射特征的滤波影像
      │
      ▼
 [SSR_FCM] NCBS_FCM 非局部模糊 C 均值分割  ──▶ 区域一致、边界清晰的地物分割结果
      │
      ▼
  后续定量反演 / 地物分类 / 目标识别等应用
```

## 软件详情

### 1. Filter — PolSAR 影像滤波软件

基于"先分类、后滤波"思想，先用混合四分量极化分解（HPD）识别每个像元的散射机制类别，再仅在同类地物像元间执行 NLM-Lee 滤波，从而在抑制相干斑的同时最大限度保护原始散射特征。相比 Box/Gauss/Mean-Shift/Refined Lee 等传统滤波器，在 Radarsat-2 实测数据上散射特征保护误差（RMSE）降低约一个数量级。

详见 [`Filter/README.md`](Filter/README.md)，论文原文见 [`Filter/docs/paper.pdf`](Filter/docs/paper.pdf)。

> Zhang, P., Chen, Y., Chen, Y., Lu, Y., Xu, C. "A Filtering Algorithm Based on Polarization Decomposition for Better Preserving PolSAR Image Scattering Features." *IGARSS 2021*, pp. 5123–5126. DOI: [10.1109/IGARSS47720.2021.9553607](https://doi.org/10.1109/IGARSS47720.2021.9553607)

### 2. SSR_FCM — SAR 影像非监督分割软件

在标准模糊 C 均值（FCM）基础上，融合非局部空间信息、基于共熵的自适应平滑权重、类间散度约束三项改进，构成 NCBS_FCM 算法，有效克服相干斑对聚类分割造成的区域不均匀、边界破碎问题。在仿真与真实 SAR 影像实验中，分割精度（SA）与调整兰德指数（ARI）均优于 EnFCM、FRFCM、FLIFCM 等主流 FCM 变体。

详见 [`SSR_FCM/README.md`](SSR_FCM/README.md)，论文原文见 [`SSR_FCM/docs/paper.pdf`](SSR_FCM/docs/paper.pdf)。

> Zhang, P., Chen, Y., Chen, Y. "A Non-Local Fuzzy C-Means Clustering Segmentation Algorithm Based on Comentropy and Between-Cluster Scatter Matrix to Overcome the Inherent Coherence Speckles of SAR Images." *IGARSS 2022*, pp. 2967–2970. DOI: [10.1109/IGARSS46834.2022.9884294](https://doi.org/10.1109/IGARSS46834.2022.9884294)

## 目录结构

```
.
├── README.md                 # 本文件：仓库总览
├── Filter/
│   ├── README.md             # Filter 软件算法说明与使用文档
│   └── docs/
│       └── paper.pdf         # 对应 IGARSS 2021 论文原文
└── SSR_FCM/
    ├── README.md             # SSR_FCM 软件算法说明与使用文档
    └── docs/
        └── paper.pdf         # 对应 IGARSS 2022 论文原文
```

## 获取软件

`Filter` 与 `SSR_FCM` 为独立封装的软件工具，本仓库仅提供文档与算法说明，不包含可执行程序。如需获取软件本体，请通过以下方式联系作者：

- Peng Zhang：zhang_peng@std.uestc.edu.cn
- Yan Chen：yanchen@uestc.edu.cn
- 单位：电子科技大学自动化工程学院（University of Electronic Science and Technology of China）

## 引用

若在研究中使用了本仓库所述软件对应的算法，请引用相应论文（BibTeX 见各子目录 README）。

## License

本仓库文档内容采用 [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) 协议开放，转载与引用请注明出处。论文 PDF 版权归原作者与 IEEE 所有，仅供学习交流使用。软件本体的许可条款以软件发行方实际提供的许可协议为准，不受本仓库许可协议约束。
