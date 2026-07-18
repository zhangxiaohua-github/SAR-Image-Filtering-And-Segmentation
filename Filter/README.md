# Filter — HPD 极化分解引导的 NLM-Lee 全极化 SAR 滤波软件

> **本目录不包含源代码**。`Filter` 是一款已封装完成的可执行软件（滤波工具），本目录仅存放其算法原理说明、论文引用与使用文档，用于帮助使用者理解软件的技术背景和适用场景。软件本体（安装包/可执行文件）请参见仓库 [Releases](../../releases) 或联系作者获取。

## 软件简介

`Filter` 是一款面向全极化合成孔径雷达（PolSAR）影像的相干斑抑制软件，专为**定量反演前的预处理**场景设计。相比传统滤波器（Box、Gauss、Mean-Shift、Refined Lee 等），`Filter` 在有效抑制相干斑噪声、保持图像结构边缘的同时，显著更好地保护了影像原始的**散射特征（scattering features）**，从而提升后续定量反演（如作物估产、土壤参数反演等）的精度。

本软件的算法原理来自以下会议论文：

> P. Zhang, Y. Chen, Y. Chen, Y. Lu, C. Xu, "A Filtering Algorithm Based on Polarization Decomposition for Better Preserving PolSAR Image Scattering Features," *2021 IEEE International Geoscience and Remote Sensing Symposium (IGARSS)*, pp. 5123–5126, 2021. DOI: [10.1109/IGARSS47720.2021.9553607](https://doi.org/10.1109/IGARSS47720.2021.9553607)

论文全文见 [`docs/paper.pdf`](docs/paper.pdf)。

## 提出背景

PolSAR 影像的定量反演（如作物产量估计、土壤参数提取）对影像的散射机制信息非常敏感。然而现有的滤波算法大多是"一刀切"式的空间平滑，在抑制相干斑的同时，往往会混淆不同地物之间的散射特征，导致滤波后影像的散射机制发生偏移，进而降低下游定量反演的精度。

`Filter` 采用**"先分类、后滤波"（classify first, filter later）**的核心思想：先通过极化分解识别每个像元的散射机制类别，只在散射机制相同的像元之间进行滤波平滑，从根本上避免不同地物类别之间的散射信息被相互污染。

## 算法原理

软件的处理流程分为以下几个核心步骤：

### 1. 去取向处理（De-orientation）
对原始极化相干矩阵 `T` 施加去取向旋转变换，消除地形起伏和方位角效应引起的极化失真，得到去取向后的相干矩阵 `T⁰`，为后续极化分解提供更纯净的输入。

### 2. HPD 混合四分量极化分解（Hybrid Polarimetric Decomposition）
在去取向相干矩阵基础上，融合 **Yamaguchi 四分量分解**与 **Pauli 分解**的思路，计算每个像元的散射特征向量：

- **Ps**：表面散射功率（surface scattering）
- **Pd**：二次散射功率（double-bounce scattering）
- **Pv**：体散射功率（volume scattering）
- **Pc**：螺旋散射功率（helix scattering）

相比传统 Freeman-Durden 分解，HPD 方法避免了体散射模型假设带来的分类误差，得到更可靠的散射机制向量 `V_HPD = [Ps, Pd, Pv, Pc]`。

### 3. 极化相似性判定（Polarization Similarity）
对搜索窗口内任意两个像元，分别从**方向相似度 Sₛ**（向量夹角余弦）和**模长相似度 Sₚ**两个维度衡量其 HPD 散射向量的相似程度，二者相乘得到综合极化相似度 `S_psp`。当 `S_psp` 超过自适应阈值 `Th_psp`（阈值随视数 L 与形状系数自适应给出）时，判定两个像元属于**同一地物类别**，从而将搜索域内的像元划分为若干"同类地物集合"。

### 4. NLM-Lee 联合滤波
在完成同类像元筛选后，仅在**同一地物集合内部**执行滤波：
- 先以 **Lee 滤波**（基于最小均方误差估计的经典 SAR 相干斑滤波器）计算每个像元的局部估计值；
- 再以**非局部均值（NLM）算法**对相同地物集合中的像元估计值进行加权融合，权重由影像块（patch）间的相似度自适应确定。

这种"分类 + 局部统计 + 非局部加权"三重结合的方式（NLM-Lee），既保留了 Lee 滤波器对相干斑统计特性的适应能力，又利用 NLM 的图像块相似性获得更好的边缘保持效果。

## 主要特点

| 特点 | 说明 |
|---|---|
| 分类先行 | 基于 HPD 极化分解先行区分地物散射类型，避免跨类别滤波 |
| 散射特征保护 | 显著降低滤波前后 Pauli 分解分量（奇次散射、0°/45°偶次散射）的均方根误差（RMSE） |
| 结构保持 | 结合 NLM 图像块相似性，较好保留边缘与纹理结构 |
| 通用性 | 算法基于极化协方差矩阵通用推导，适用于不同来源的全极化 SAR 数据 |

## 性能表现（论文实验结果）

实验数据：Radarsat-2 全极化 SAR 影像；对比对象：商业软件 PIE-SAR 中的 Box Filter、Gauss Filter、Mean-Shift Filter、Refined Lee Filter。

评价指标：
- **ENL**（等效视数）：衡量相干斑抑制程度，越大越好
- **EPI**（边缘保持指数）：衡量边缘/结构保持能力，越接近 1 越好
- **RMSE**（散射功率均方根误差）：衡量 Pauli 分解三分量（奇次散射、0° 偶次散射、45° 偶次散射）在滤波前后的偏移程度，越小说明散射特征保护越好

| 算法 | ENL | EPI | RMSE(奇次散射) | RMSE(0°偶次散射) | RMSE(45°偶次散射) |
|---|---|---|---|---|---|
| Box Filter | 11.57 | 0.443 | 17.54 | 22.04 | 16.52 |
| Gauss Filter | 12.03 | 0.572 | 14.46 | 17.45 | 13.73 |
| Mean-Shift Filter | 11.70 | 0.610 | 22.19 | 25.72 | 17.18 |
| Refined Lee Filter | 11.89 | 0.492 | 20.23 | 24.29 | 17.40 |
| **本软件（Filter）** | **16.53** | **0.968** | **3.04** | **2.05** | **1.18** |

可以看到，本软件在相干斑抑制（ENL 最高）、边缘保持（EPI 接近 1）两方面均优于对比算法，而在散射特征保护（RMSE）上实现了数量级的提升。

## 适用场景

- 全极化 SAR（PolSAR）影像的相干斑预处理
- 定量反演（作物长势/产量估计、土壤参数反演等）前的滤波预处理
- 对散射机制保真度要求较高的极化目标分解、地物分类等下游任务

## 输入 / 输出

- **输入**：全极化 SAR 影像的极化协方差矩阵 `C3` 或相干矩阵 `T3`（如 Radarsat-2、Gaofen-3 等全极化数据经预处理得到的矩阵数据）
- **输出**：滤波后的极化协方差/相干矩阵，可直接用于 Pauli 分解、极化目标分解、定量反演等后续处理

## 引用

如在研究中使用本软件所依据的算法，请引用：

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

## 相关文献

1. Yang, Y., et al. "Improved PolSAR Speckle Filter Based on Structural Judgment and Improved Four-Components Polarimetric Decomposition." *ICSPCC*, 2017.
2. Yamaguchi, Y., et al. "Four-component scattering model for polarimetric SAR image decomposition." *IEEE TGRS*, 43(8):1699-1706, 2005.
3. Lee, J.S. "Digital image enhancement and noise filtering by use of local statistics." *IEEE TPAMI*, 2(2):165-8, 1980.

## 获取软件

本目录仅提供算法说明文档。可执行程序请见仓库根目录 README 中的获取方式说明，或联系论文作者：zhang_peng@std.uestc.edu.cn。
