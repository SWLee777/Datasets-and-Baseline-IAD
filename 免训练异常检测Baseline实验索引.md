# 免训练异常检测 Baseline 实验索引

这份索引整理课题组已归档的 **免训练（Training-Free）异常检测** 实验覆盖范围，对应汇总工作簿的「无训练」工作表。只登记已有结果的实验组合与指标名称，**不公开具体分数、均值、标准差或排名**。查到所需组合后请先向老师或组内维护者索取结果，避免重复运行。

[协议区别](#协议区别) · [同一数据集内免训练检测](#同一数据集内免训练检测) · [跨数据集免训练少样本适配](#跨数据集免训练少样本适配) · [参考文献](#参考文献)

## 协议区别

本索引涵盖两类免训练设置，**均不针对异常检测任务微调网络权重**，区别在于参考信息来源：

| 协议类别 | 参考信息来源 | 目标测试集 |
| --- | --- | --- |
| **同一数据集内免训练检测** | 不进行模型训练；按各方法原生机制使用文本提示（0-shot）、测试批次未标注图互评分（0-shot）或目标集每类 1 张正常参考图（1-shot）。 | 在同一工业数据集的测试划分上评估。 |
| **跨数据集免训练少样本适配（非原论文协议）** | 从源数据集每类抽取 1／2／4 张正常图提取冻结骨干特征构造共享线性子空间，不更新任何网络参数。 | 直接迁移至另一目标数据集测试，不使用目标域正常支持图。 |

---

## 同一数据集内免训练检测

以下四种方法在 **MVTec AD、VisA、BTAD、AITEX、KSDD** 五套工业数据集上均已归档完整 **7 项指标**：图像级 `I-AUROC`、`I-AP`、`I-F1-max` 与像素级 `P-AUROC`、`P-AP`、`P-F1-max`、`P-AUPRO`。

| 方法 | 发表出处与年份 | Shot 设定 | 参考机制与备注 | 覆盖数据集（5 套） |
| --- | --- | --- | --- | --- |
| [WinCLIP](#ref-winclip) | CVPR 2023 | 0-shot | 不使用正常参考图（多尺度窗口视觉—文本提示匹配） | MVTec AD、VisA、BTAD、AITEX、KSDD |
| [MuSc](#ref-musc) | ICLR 2024 | 0-shot | 使用未标注测试图互参考评分 | MVTec AD、VisA、BTAD、AITEX、KSDD |
| [DNPR](#ref-dnpr) | ESWA 2026 | 0-shot | 使用测试批次动态正常原型细化（含均值±标准差记录） | MVTec AD、VisA、BTAD、AITEX、KSDD |
| [RAD](#ref-rad) | ICML 2026 | 1-shot | 以待测数据集每类 1 张正常图构造多级检索记忆库 | MVTec AD、VisA、BTAD、AITEX、KSDD |

---

## 跨数据集免训练少样本适配

[SubspaceAD](#ref-subspacead)（CVPR 2026）在组内额外完成了 **非原论文协议的跨数据集免训练适配** 测试：汇集源数据集每类 **1-shot、2-shot、4-shot** 正常图特征拟合共享 PCA 子空间，直接用于目标数据集测试。

此处「图像级＋像素级」指 `I-AUROC`、`I-AP`、`P-AUROC`、`P-AP`（共 4 项指标）；「仅图像级」指 `I-AUROC`、`I-AP`。

| 源域正常参考图来源 | 目标域测试集 | 目标域领域 | Shot 设定 | 已有指标 |
| --- | --- | --- | --- | --- |
| VisA | MVTec AD | 工业 | 1 / 2 / 4-shot | 图像级＋像素级 |
| MVTec AD | VisA | 工业 | 1 / 2 / 4-shot | 图像级＋像素级 |
| MVTec AD | BTAD | 工业 | 1 / 2 / 4-shot | 图像级＋像素级 |
| MVTec AD | MPDD | 工业 | 1 / 2 / 4-shot | 图像级＋像素级 |
| MVTec AD | AITEX | 工业 | 1 / 2 / 4-shot | 图像级＋像素级 |
| MVTec AD | KSDD | 工业 | 1 / 2 / 4-shot | 图像级＋像素级 |
| MVTec AD | MVTec LOCO AD | 工业 | 1 / 2 / 4-shot | 图像级＋像素级 |
| MVTec AD | MVTec 3D-AD RGB | 工业 | 1 / 2 / 4-shot | 图像级＋像素级 |
| MVTec AD | Real-IAD | 工业 | 1 / 2 / 4-shot | 图像级＋像素级 |
| MVTec AD | DTD-Synthetic | 合成 | 1 / 2 / 4-shot | 图像级＋像素级 |
| MVTec AD | BrainMRI | 医学 | 1 / 2 / 4-shot | 图像级＋像素级 |
| MVTec AD | LiverCT | 医学 | 1 / 2 / 4-shot | 图像级＋像素级 |
| MVTec AD | RESC | 医学 | 1 / 2 / 4-shot | 图像级＋像素级 |
| MVTec AD | Brain Tumor | 医学 | 1 / 2 / 4-shot | 仅图像级 |
| MVTec AD | UCSD Ped2 | 视频 | 1 / 2 / 4-shot | 图像级＋像素级 |

**如何索取**：请向老师注明「方法＋协议类别＋源/目标数据集＋Shot 设定＋所需指标」。复用前务必对齐数据集版本（如 `KSDD` vs `KSDD2`、`BrainTumor` vs `BrainMRI`）。

---

## 参考文献

<a name="ref-winclip"></a>

Jeong, J., Zou, Y., Kim, T., Zhang, D., Ravichandran, A., & Dabeer, O. (2023). WinCLIP: Zero-/few-shot anomaly classification and segmentation. In *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)* (pp. 19606–19616). IEEE.

<a name="ref-dnpr"></a>

Li, S., Li, Z., Wang, W., Zheng, L., & Lu, Y. (2026). DNPR: Zero-shot industrial anomaly detection via dynamic normal prototype refinement. *Expert Systems with Applications*.

<a name="ref-musc"></a>

Li, X.-R., Huang, Z.-M., Xue, F., & Zhou, Y. (2024). MuSc: Zero-shot industrial anomaly classification and segmentation with mutual scoring of the unlabeled images. In *Proceedings of the International Conference on Learning Representations (ICLR)*.

<a name="ref-subspacead"></a>

Lendering, C., Akdag, E., & Bondarev, E. (2026). SubspaceAD: Training-free few-shot anomaly detection via subspace modeling. In *Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition (CVPR)*. IEEE.

<a name="ref-rad"></a>

Zhang, X., Li, G., Henderson, P., Aragon-Camarasa, G., & Long, Z. (2026). Is task-specific training necessary for anomaly detection? In *Proceedings of the International Conference on Machine Learning (ICML)*. PMLR.
