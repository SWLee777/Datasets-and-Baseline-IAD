# 3D 与多模态异常检测 Baseline 实验索引

这份索引用于登记课题组在 **3D 点云与多模态（RGB + 3D）异常检测** 方向已核验归档的对比基线覆盖情况。关于各 3D 数据集（如 MVTec 3D-AD、Eyecandies、Real3D-AD、MulSen-AD、Real-IAD D³、MiniShift 等）的样本规模与目录避坑说明，请先参阅同仓库下的 [3D异常检测数据集汇总.md](./3D异常检测数据集汇总.md)。

> **⚠️ 指标与方法标记统一说明**
> - **带 `*`**：代表直接引用**原论文报告基准数值**（尚未经组内统一复现校验或官方代码不完整，无方差则不填标准差，缺项记 `—`）。
> - **不带 `*`**：代表**课题组自行复现跑通并通过校验的指标**（主对比表报告多随机种子 `均值 ± 标准差`）。
> - **带 `†`**：代表**换用非默认主干网络或变体配置**（如 `MuSc-V2*†` 为 2D 分支换用 `CLIP ViT-L-14-336` 替代默认 `DINO ViT-B-8`）。

[已收录方法与模态覆盖](#已收录方法与模态覆盖) · [复现与引用避坑说明](#复现与引用避坑说明) · [参考文献](#参考文献)

## 已收录方法与模态覆盖

以下方法已在组内知识库看板归档分模态对比基准记录（涵盖 `I-AUROC`、`P-AUROC`、`P-PRO` 三项核心指标）：

| 方法 | 发表出处与年份 | 训练范式与可学参数 | 评测数据集 | 已覆盖模态设置 | 记录口径 |
| --- | --- | --- | --- | --- | --- |
| [ZUMA](#ref-zuma) | IEEE TPAMI 2026 | 免训练零样本（0.00M） | MVTec 3D-AD、Eyecandies | Multi-Modality (RGB+3D)、3D (Point Cloud)、2D (RGB) | 原论文报告基准值（无方差）* |
| [ZUMA-FT](#ref-zuma) | IEEE TPAMI 2026 | 轻量微调零样本（6.75M，one-vs-rest 三类平均） | MVTec 3D-AD、Eyecandies | Multi-Modality (RGB+3D)、3D (Point Cloud)、2D (RGB) | 原论文报告基准值（无方差）* |
| [SGD-Net*](#ref-sgdnet) | ACM MM 2026 | 无监督 T–S 蒸馏（ULIP-2+PointMLP，无外部记忆库） | Real3D-AD、Anomaly-ShapeNet | 3D (Point Cloud) | 原论文报告基准值（Real3D-AD 含 3 次方差）* |
| [MuSc-V2* / MuSc-V2*†](#ref-muscv2) | IEEE TPAMI 2026 | 免训练零样本（默认 DINO ViT-B-8+PT；† 为 CLIP ViT-L-14-336+PT） | MVTec 3D-AD、Eyecandies | Multi-Modality (RGB+3D)、3D (Point Cloud)、2D (RGB) | 原论文报告基准值（无方差）* |
| [SimpleZ3D*](#ref-simplez3d) | Pattern Recognition 2026 | 免训练零样本（共享 DINOv2 ViT-L-14，RGB+Depth） | MVTec 3D-AD、Eyecandies | Multi-Modality (RGB+3D)、3D (Depth Map)、2D (RGB) | 原论文报告基准值（含 AUPRO@1%，无方差）* |

## 复现与引用避坑说明

- **ZUMA 开源代码复现提醒**：官方开源仓库（`https://github.com/yif-ma/ZUMA`）未完整公开论文实验所使用的全部文本提示词（Text Prompts），直接按公开默认配置运行会导致图像级 `I-AUROC` 显著低于论文报告值，且原论文主表未报告多次随机运行标准差。
- **对比表引用建议**：在对比实验表中引用该基线时，建议直接采用原论文对应模态设置下的报告值并在方法名旁加 `*` 标注（缺失指标记 `—`，不填标准差），同时在正文实验设置中注明原因；其余组内完整复现的基线方法正常报告均值与标准差。
- **SGD-Net 设定提醒**：属于仅正常样本训练的纯 3D 点云方法（非零样本），无外部记忆库（4.4 FPS），Real3D-AD 上报告 3 次独立运行均值±标准差，Anomaly-ShapeNet 40 类平均无方差。
- **MuSc-V2 主干区分提醒**：论文主表同时报告了 `DINO ViT-B-8 + Point-MAE PT`（默认 `MuSc-V2*`）与 `CLIP ViT-L-14-336 + Point-MAE PT`（记为 `MuSc-V2*†`），对比时需对齐 2D 主干；Point-MAE 特征提取占单样耗时约 722.6 ms。
- **SimpleZ3D 适用边界提醒**：将 3D 转为像素对齐的 2.5D 深度图并与 RGB 共享 DINOv2 提取特征，适用于 RGB-D 数据集（难直接用于 360° 纯无序点云）；测试集规模 `≥400` 易触发显存 OOM 需启用子集切分；建议同步关注其报告的低误报指标 `AUPRO@1%`。

## 参考文献

<a name="ref-zuma"></a>

Ma, Y., Liu, M., Jiang, S., Zhou, J., Bian, Y., Wang, X., & Wang, Y. (2026). ZUMA: Training-free zero-shot unified multimodal anomaly detection. *IEEE Transactions on Pattern Analysis and Machine Intelligence*. [DOI](https://doi.org/10.1109/TPAMI.2026.3658856)

<a name="ref-sgdnet"></a>

Han, L., Su, Q., Yu, J., & Xu, W. (2026). SGD-Net: Bridging semantics and geometry in teacher-student distillation for 3D anomaly detection. In *Proceedings of the 34th ACM International Conference on Multimedia (MM '26)* (pp. 2769–2777). [DOI](https://doi.org/10.1145/3767308.3836295)

<a name="ref-muscv2"></a>

Li, X., Xue, F., & Zhou, Y. (2026). MuSc-V2: Zero-shot multimodal industrial anomaly classification and segmentation with mutual scoring of unlabeled samples. *IEEE Transactions on Pattern Analysis and Machine Intelligence* (arXiv:2511.10047v2).

<a name="ref-simplez3d"></a>

Gao, H., Zhao, W., Zhong, Y., Wang, M., & Zhang, J. (2026). SimpleZ3D: A simple framework for zero-shot 3D industrial anomaly detection. *Pattern Recognition*, 180, 114237. [DOI](https://doi.org/10.1016/j.patcog.2026.114237)
