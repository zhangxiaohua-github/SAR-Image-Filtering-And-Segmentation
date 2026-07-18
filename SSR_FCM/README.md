# SSR_FCM — NCBS_FCM 非局部模糊 C 均值 SAR 影像分割软件

> **本目录不包含源代码**。`SSR_FCM` 是一款已封装完成的可执行软件（影像分割工具），本目录仅存放其算法原理说明、论文引用与使用文档，用于帮助使用者理解软件的技术背景和适用场景。软件本体（安装包/可执行文件）请参见仓库 [Releases](../../releases) 或联系作者获取。

## 软件简介

`SSR_FCM` 是一款面向合成孔径雷达（SAR）影像的非监督分割软件，核心算法为 **NCBS_FCM**（**N**onlocal Fuzzy C-Means with **C**omentropy and **B**etween-cluster **S**catter matrix，基于共熵与类间散度矩阵的非局部模糊 C 均值聚类）。

传统模糊 C 均值（FCM）及其现有改进算法在处理 SAR 影像时，普遍受相干斑噪声（speckle noise）干扰而出现区域不均匀、边界破碎、大量像元误分类等问题。`SSR_FCM` 通过引入**非局部空间信息**、**自适应权重参数**与**类间散度约束**三项关键改进，在抗噪性与边界/细节保持能力之间取得更好的平衡，显著提升了 SAR 影像分割的区域一致性与边界精度。

本软件的算法原理来自以下会议论文：

> P. Zhang, Y. Chen, Y. Chen, "A Non-Local Fuzzy C-Means Clustering Segmentation Algorithm Based on Comentropy and Between-Cluster Scatter Matrix to Overcome the Inherent Coherence Speckles of SAR Images," *2022 IEEE International Geoscience and Remote Sensing Symposium (IGARSS)*, pp. 2967–2970, 2022. DOI: [10.1109/IGARSS46834.2022.9884294](https://doi.org/10.1109/IGARSS46834.2022.9884294)

论文全文见 [`docs/paper.pdf`](docs/paper.pdf)。

## 提出背景

SAR 影像分割是后续地物解译的关键预处理步骤，但由于 SAR 特有的相干成像机制，影像中天然存在乘性相干斑噪声，导致：

- **阈值分割**：分割结果出现大量细碎"波纹"，地物边界难以辨识；
- **边缘检测分割**：地物轮廓在相干斑影响下呈断续的"虚线"，难以获得可靠边缘；
- **区域分割（含传统 FCM 聚类）**：聚类结果对噪声敏感，区域内部一致性差、误分类像元多；
- **深度学习方法**：受限于 SAR 标注数据规模远小于光学影像，适用性有限。

`SSR_FCM` 针对上述问题，在标准 FCM 目标函数基础上做了三项关键增强。

## 算法原理

### 1. 非局部空间信息项（Nonlocal Spatial Information）
借鉴非局部均值（NLM）去噪思想，不再局限于像元的邻域窗口，而是在更大的搜索窗口内，通过图像块（patch）相似度对像元灰度进行加权平均，获得非局部均值估计，以更充分地利用影像的自相似结构抑制相干斑。

### 2. 改进的相似性度量（Improved Similarity Measure）
标准 NLM 在边界像元处易受不相似邻域块干扰而损失细节。软件引入**自适应二值权重函数**：仅当中心像元与邻域像元灰度差小于阈值 `ts` 时才纳入相似度计算，将与中心像元差异过大的点提前剔除，从而在保持去噪能力的同时更好地保护边界细节。

### 3. 基于共熵的自适应权重参数（Adaptive Weighting Parameter via Comentropy）
非局部项的权重 `α`（记为逐像元的 `λᵢ`）不再是全局固定值，而是基于**局部灰度直方图的共熵（comentropy）** 自适应计算：纹理复杂、信息熵高的区域自动降低非局部平滑权重以保留细节，纹理均匀、信息熵低的区域则提高权重以加强去噪，从而实现**相干斑抑制与边缘/细节保持之间的自适应平衡**。

### 4. 类间散度约束项（Between-Cluster Scatter Term）
标准 FCM 的目标函数只约束"类内紧致性"（within-cluster scattering），未显式约束"类间可分性"（between-cluster scattering）。`SSR_FCM` 在目标函数中额外引入类间散度矩阵的迹 `tr(M_B)` 作为负向约束项，同时驱动**类内更紧凑、类间更分离**，聚类中心的更新也随之自适应调整，使算法对不同类型影像的适应性更强。

### 5. 综合目标函数
将上述三项结合，构建 NCBS_FCM 目标函数：

```
Jm = Σ uᵏᵢᵐ‖xᵢ - vₖ‖² + λᵢ Σ uᵏᵢᵐ‖x̃ᵢ - vₖ‖² - Σ μₖ uᵏᵢᵐ‖x̄ - vₖ‖²
```

其中第一项为标准 FCM 类内距离项，第二项为非局部空间信息项（权重 `λᵢ` 自适应），第三项为类间散度约束项（权重 `μₖ` 由类中心间最小距离与全局散度之比自适应确定）。目标函数通过拉格朗日乘子法求解，迭代更新隶属度矩阵 `uₖᵢ` 与聚类中心 `vₖ`。

## 主要特点

| 特点 | 说明 |
|---|---|
| 非局部去噪 | 利用更大搜索窗口的图像块相似性抑制相干斑，抗噪能力强 |
| 自适应平滑权重 | 基于局部共熵自动调节平滑强度，兼顾去噪与细节保护 |
| 类间可分性约束 | 引入类间散度项，提升聚类中心区分度与分割鲁棒性 |
| 无需真值参考 | 适用于缺乏真实地物标注的实际 SAR 影像非监督分割场景 |

## 性能表现（论文实验结果）

### 仿真影像实验
在叠加椒盐噪声、高斯噪声、相干斑噪声（speckle=0.05）的仿真 SAR 影像上，与 EnFCM、FCM、FLIFCM、FRFCM、IFCM、IFFCM、MFCM 等主流 FCM 变体对比，采用**分割精度（SA）**与**调整兰德指数（ARI）**评价：

| 算法 | SA | ARI |
|---|---|---|
| EnFCM | 0.7359 | 0.5162 |
| FCM | 0.7165 | 0.4702 |
| FLIFCM | 0.9551 | 0.8835 |
| FRFCM | 0.9069 | 0.7996 |
| IFCM | 0.7196 | 0.4746 |
| IFFCM | 0.7136 | 0.4668 |
| MFCM | 0.5347 | 0.3603 |
| **NCBS_FCM（本软件）** | **0.9655** | **0.9089** |

NCBS_FCM 在所有对比算法中取得最优的 SA 与 ARI 指标。

### 真实影像实验
在真实 RadarSat-2 SAR 影像（建筑、草地、跑道等混合地物场景）上的目视评估表明：
- 各算法均能较好提取道路、草地边界；
- 但草地内部像元在多数对比算法中存在明显误分类；
- 建筑物区域受相干斑影响，内部纹理交错、边界模糊，是分割难度最大的区域——NCBS_FCM 在该区域仍保持了较准确的区域边界与良好的区域一致性，且对影像中的散乱小目标和细节保留效果更佳。

## 适用场景

- SAR 影像的非监督地物分割（建筑物、道路、植被、水体等）
- 受相干斑噪声严重影响、传统聚类方法效果不佳的场景
- 缺乏人工标注、需要无监督方式获得分割结果的遥感影像预处理任务

## 输入 / 输出

- **输入**：单极化或强度合成（如 SPAN）SAR 灰度影像
- **输出**：像元级分割/聚类标签图，可用于后续地物分类、变化检测等分析

## 引用

如在研究中使用本软件所依据的算法，请引用：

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

## 相关文献

1. Ji, J., Wang, K-L. "A robust nonlocal fuzzy clustering algorithm with between-cluster separation measure for SAR image segmentation." *IEEE JSTARS*, 7(12):4929-4936, 2014.
2. Buades, A., Coll, B., Morel, J-M. "A non-local algorithm for image denoising." *CVPR*, 2005.
3. Mukhopadhyay, A., Maulik, U. "A multi-objective approach to MR brain image segmentation." *Applied Soft Computing*, 11(1):872-880, 2011.

## 获取软件

本目录仅提供算法说明文档。可执行程序请见仓库根目录 README 中的获取方式说明，或联系论文作者：yanchen@uestc.edu.cn。
