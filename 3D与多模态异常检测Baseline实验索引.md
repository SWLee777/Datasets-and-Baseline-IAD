# 3D 与多模态异常检测 Baseline 实验索引

这份索引用于登记课题组在 **3D 点云与多模态（RGB + 3D）异常检测** 方向已核验归档的对比基线覆盖情况。关于各 3D 数据集（如 MVTec 3D-AD、Eyecandies、Real3D-AD、MulSen-AD、Real-IAD D³、MiniShift 等）的样本规模与目录避坑说明，请先参阅同仓库下的 [3D异常检测数据集汇总.md](./3D异常检测数据集汇总.md)。

[已收录方法与模态覆盖](#已收录方法与模态覆盖) · [复现与引用避坑说明](#复现与引用避坑说明) · [参考文献](#参考文献)

## 已收录方法与模态覆盖

以下方法已在组内知识库看板归档分模态对比基准记录（涵盖 `I-AUROC`、`P-AUROC`、`P-PRO` 三项核心指标）：

| 方法 | 发表出处与年份 | 训练范式与可学参数 | 评测数据集 | 已覆盖模态设置 | 记录口径 |
| --- | --- | --- | --- | --- | --- |
| [ZUMA](#ref-zuma) | IEEE TPAMI 2026 | 免训练零样本（0.00M） | MVTec 3D-AD、Eyecandies | Multi-Modality (RGB+3D)、3D (Point Cloud)、2D (RGB) | 原论文报告基准值（无方差）* |
| [ZUMA-FT](#ref-zuma) | IEEE TPAMI 2026 | 轻量微调零样本（6.75M，one-vs-rest 三类平均） | MVTec 3D-AD、Eyecandies | Multi-Modality (RGB+3D)、3D (Point Cloud)、2D (RGB) | 原论文报告基准值（无方差）* |

## 复现与引用避坑说明

- **ZUMA 开源代码复现提醒**：官方开源仓库（`https://github.com/yif-ma/ZUMA`）未完整公开论文实验所使用的全部文本提示词（Text Prompts），直接按公开默认配置运行会导致图像级 `I-AUROC` 显著低于论文报告值，且原论文主表未报告多次随机运行标准差。
- **对比表引用建议**：在对比实验表中引用该基线时，建议直接采用原论文对应模态设置下的报告值并在方法名旁加 `*` 标注（缺失指标记 `—`，不填标准差），同时在正文实验设置中注明原因；其余组内完整复现的基线方法正常报告均值与标准差。

## 参考文献

<a name="ref-zuma"></a>

Ma, Y., Liu, M., Jiang, S., Zhou, J., Bian, Y., Wang, X., & Wang, Y. (2026). ZUMA: Training-free zero-shot unified multimodal anomaly detection. *IEEE Transactions on Pattern Analysis and Machine Intelligence*. [DOI](https://doi.org/10.1109/TPAMI.2026.3658856)
