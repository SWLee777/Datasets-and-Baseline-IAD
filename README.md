# 课题组已有数据集

这份清单用于查找组内已登记的数据集。目前覆盖工业、医学、农业图像和视频帧。先按领域看数据集名称、图像内容和标注类型；确定候选后，再展开查看划分、文件大小和原始资料。清单记录不等于已核验数据包可取用或已获使用授权，开始实验前请向组内维护者确认版本、获取方式和许可。

**目录更新：2026-12-14（V2）** · [工业图像](#工业图像) · [医学图像](#医学图像) · [农业图像](#农业图像) · [视频数据](#视频数据) · [划分与来源](#划分与来源) · [多分类标签](#多分类标签) · [如何更新](#如何更新) · [版本记录](#版本记录)

## 工业图像

### 工业二分类

| 数据集／版本 | 图像内容 | 类别数 | 总图数 | 标注类型 |
| --- | --- | ---: | ---: | --- |
| MVTec AD | 工业产品与纹理 | 15 | 5,354 | 像素掩膜 |
| VisA | 工业产品、食品与电路板 | 12 | 10,821 | 像素掩膜 |
| BTAD | 工业零件表面 | 3 | 2,540 | 像素掩膜 |
| AITEX | 纺织面料表面 | 1 | 247 | 像素掩膜 |
| KolektorSDD（SDD） | 电机换向器塑封表面微裂纹等缺陷，含 50 个工件的多个视图。 | 1 | 399 | 像素掩膜 |
| DTD-Synthetic | 合成纹理缺陷 | 12 | 2,504 | 像素掩膜 |
| MPDD | 金属零件表面 | 6 | 1,346 | 像素掩膜 |
| MVTec LOCO AD | 工业产品与逻辑异常 | 5 | 3,651 | 像素掩膜 |
| MVTec AD 2 | 工业产品与表面 | 8 | 8,004 | 公开测试集像素掩膜 |
| MVTec 3D-AD RGB | 工业产品三维采集的RGB图像 | 10 | 3,853 | 像素掩膜 |
| Real-IAD | 工业零件表面缺陷 | 30 | 151,050 | 像素掩膜 |
| CableInspect-AD | 电缆缺陷 | 3 | 1,282 | 像素掩膜 |
| AeBAD-S | 航空发动机叶片表面 | 1 | 2,160 | 像素掩膜 |
| ELPV | 太阳能电池片电致发光 | 2 | 2,624 | 图像级标签 |
| DAGM（2007） | 工业表面检测的合成灰度纹理图。10 个纹理子类模拟不同的表面和缺陷。 | 10 | 16,100 | 像素掩膜（椭圆弱标注） |
| KSDD2 | 工业金属表面微缺陷（KolektorSDD2 原始划分） | 1 | 3,335 | 像素掩膜 |
| KSDD2（VisualAD-Author） | 工业金属表面微缺陷（VisualAD 作者均衡整理版） | 1 | 712 | 像素掩膜 |
| MTD | 磁瓦表面缺陷（5 类缺陷合并） | 1 | 1,344 | 像素掩膜 |
| RSDD | 钢轨表面缺陷（Metal15） | 1 | 774 | 像素掩膜 |

- **KSDD2 / KolektorSDD（SDD）**：KolektorSDD2 是独立发布的第二代数据集，与 KolektorSDD 不是同一批图像。KSDD2（VisualAD-Author）是 KSDD2 的均衡整理版，两行不要合并计数。

### 合成训练数据

| 数据集／版本 | 图像内容 | 类别数 | 总图数 | 标注类型 |
| --- | --- | ---: | ---: | --- |
| AnomalyVFM_Synthetic_Dataset | 合成正常／异常图像对（仅用于训练） | 1 | 56,406 | 像素掩膜 |

- **AnomalyVFM_Synthetic_Dataset**：只作合成异常训练数据，不作测试集，不要和评测集混合报告结果。

### 工业多分类

点击数据集名称可跳到对应的异常标签明细。

| 数据集／版本 | 图像内容 | 类别数 | 总图数 | 标注类型 |
| --- | --- | ---: | ---: | --- |
| [visa_extended](#visa-extended-labels) | 工业外观图像，覆盖印刷电路板、胶囊、蜡烛、腰果、口香糖、通心粉和两类 Fryum 零食。 | 12 | 10,821 | 像素级 （分类型掩码） |
| [MAD-Real](#mad-real-labels) | 真实场景拍摄的多姿态 LEGO 动物玩具图像；本地版本的异常为部件缺失和污渍。 | 10 | 761 | 像素级（缺陷掩码） |
| [MAD-Sim](#mad-sim-labels) | 多姿态 LEGO 动物玩具的仿真渲染图像；异常包括毛刺、部件缺失和污渍。 | 20 | 9,789 | 像素级（缺陷掩码） |
| [MPDD](#mpdd-labels) | 工业金属零件外观检测图像，覆盖三种支架、连接件、金属板和管件。 | 6 | 1,346 | 像素级（缺陷掩码） |

- **VisA / visa_extended**：原版与扩展版分别登记。两者记录的总图数相同，但划分和标注不同；做对比实验时应明确用的是哪一版。
- **MPDD**：同一组图像在两处登记，既可查看正常／异常统计，也可查看对象与缺陷标签。不要当成两套独立样本。

## 医学图像

### 医学二分类

| 数据集／版本 | 图像内容 | 类别数 | 总图数 | 标注类型 |
| --- | --- | ---: | ---: | --- |
| BrainTumor | 脑肿瘤 MRI | 1 | 253 | 图像级标签 |
| BrainMRI | 脑部 MRI 病灶 | 1 | 11,215 | 像素掩膜 |
| LiverCT | 肝脏 CT 病灶 | 1 | 3,035 | 像素掩膜 |
| RESC（RetinaOCT） | RESC 来源的视网膜 OCT 切片，用于定位黄斑水肿相关病灶，如视网膜下液（SRF）和色素上皮脱离（PED）。 | 1 | 6,217 | 像素掩膜（病灶） |
| HeadCT | 头颅CT出血 | 1 | 200 | 图像级标签 |
| CVC-ClinicDB | 结肠内镜息肉 | 1 | 612 | 像素掩膜 |
| CVC-ColonDB | 结肠内镜息肉 | 1 | 380 | 像素掩膜 |
| Kvasir（Kvasir-SEG） | 结肠内镜息肉 | 1 | 1,000 | 像素掩膜 |
| Endo（EndoTect 2020 测试集） | 结直肠内镜息肉，EndoTect 2020 分割任务。 | 1 | 200 | 像素掩膜（息肉）及边界框 |
| ISBI（ISIC 2016 Part 1） | ISBI 2016 / ISIC Part 1 的皮肤镜图像，用于分割皮肤病灶。 | 1 | 379 | 像素掩膜（皮肤病灶） |
| Br35H | 脑肿瘤 MRI 切片 | 1 | 3,000 | 图像级标签 |
| CVC-300 | 结肠内镜息肉 | 1 | 60 | 像素掩膜 |
| TN3K | 甲状腺结节超声图像 | 1 | 614 | 像素掩膜 |
| OCT17 | 视网膜 OCT 切片（Kermany） | 1 | 968 | 图像级标签 |
| HIS | 组织病理学图像 | 1 | 1,997 | 图像级标签 |

- **BrainTumor / BrainMRI 命名对调**：本页的 BrainTumor（253 张，仅图像级标签）在部分实测代码中的目录名为 `BrainMRI`；本页的 BrainMRI（BMAD，测试 3,715 张，有像素掩膜）常用目录名为 `Brain_AD` 或 `BMAD-Brain`。对照实验结果时先按图数核对是哪一套。
- **其他常见目录名**：LiverCT、RESC 在实测代码中常写作 `BMAD-Liver`、`BMAD-Retina`；ISBI（ISIC 2016 Part 1）常写作 `ISIC`；KolektorSDD 常写作 `KSDD`，部分环境另有 340 张的版本，本页按 399 张登记。
- **Br35H / BrainTumor / BrainMRI**：三者都是脑部 MRI，但来源和图数不同，分别登记。Br35H 此前未在本页登记，但组内《零样本异常检测 Baseline 实验索引》的图像级表中已有使用。

### 医学多分类

点击数据集名称可跳到对应的病灶标签明细。

| 数据集／版本 | 图像内容 | 类别数 | 总图数 | 标注类型 |
| --- | --- | ---: | ---: | --- |
| [Figshare 脑肿瘤 MRI（V8）](#figshare-labels) | 脑部增强 T1 MRI 切片，含脑膜瘤、胶质瘤和垂体瘤。 | 3 | 3,064 | 像素级（肿瘤掩码） |
| [BKAI-IGH NeoPolyp-Small](#neopolyp-labels) | 结肠镜息肉图像，分肿瘤性和非肿瘤性息肉。 | 2 | 1,200 | 像素级（息肉掩码） |
| [ISIC 2017（Test V2）](#isic2017-labels) | 皮肤镜图像，含黑色素瘤、脂溢性角化和痣。 | 3 | 2,750 | 像素级（病灶掩码） |

- **ISIC 2017 / ISBI（ISIC 2016 Part 1）**：两者是不同年份的挑战数据，分别登记。都取自 ISIC Archive，图像可能有重叠，合并使用前先按 ISIC 图像编号去重。
- **类别数**：医学多分类与农业多分类的「类别数」取自新清单的「异常种类」字段，即病灶或病害类型数。

## 农业图像

### 农业多分类

点击数据集名称可跳到对应的病害标签明细。

| 数据集／版本 | 图像内容 | 类别数 | 总图数 | 标注类型 |
| --- | --- | ---: | ---: | --- |
| [PlantSeg](#plantseg-labels) | 自然场景植物病害图像，覆盖 34 种宿主和 115 类病害。 | 115 | 11,458 | 像素级（病害掩码） |
| [RiceSeg](#riceseg-labels) | 水稻病叶图像，含细菌性白叶枯病、稻瘟病、褐斑病和东格鲁病。 | 4 | 5,932 | 像素级（病害掩码） |
| [Strawberry Disease](#strawberry-labels) | 草莓叶片、果实和花部的病害图像，覆盖七种病害标签。 | 7 | 2,500 | 像素级（病害掩码） |

- **PlantSeg / Strawberry Disease**：PlantSeg 含 strawberry 宿主（炭疽病、叶灼病），与 Strawberry Disease 是两套独立发布的数据，标签体系不同，不要混合计数。
- **RiceSeg / PlantSeg**：PlantSeg 的 rice 宿主（稻瘟病、纹枯病）与 RiceSeg 的四类水稻病害同样分属不同数据集。

## 视频数据

这一节按视频帧计数，不是视频条数。

| 数据集／版本 | 图像内容 | 类别数 | 总图数 | 标注类型 |
| --- | --- | ---: | ---: | --- |
| UCSD Ped2 | 行人监控视频 | 1 | 4,560 | 像素掩膜 |
| AeBAD-V | 航空发动机叶片视频帧 | 1 | 2,952 | 图像级标签 |

## 划分与来源

数字沿用组内清单的口径，并不一定等于官方发布版。「类别数」为原表的类别字段，**不是**一律指缺陷类别数。表中 `—` 表示原表未列数值，不视为 0；「未标」指该划分没有可直接使用的逐图标签（不代表无法从公开资料获知汇总量）。文件大小沿用原表，可能是整包或指定目录的大小，见各条统计说明。公开资料是参考入口，不一定指向组内使用的数据副本。

<details>
<summary>展开：工业二分类的划分、文件大小与说明</summary>

| 数据集／版本 | 训练／验证 | 测试：正常／异常／未标 | 全量：正常／异常 | 文件大小 | 公开资料 |
| --- | ---: | ---: | ---: | ---: | --- |
| MVTec AD | 3,629 / 0 | 467 / 1,258 / 0 | 4,096 / 1,258 | 4.91 GiB | [MVTec AD 官方页面](https://www.mvtec.com/research-teaching/datasets/mvtec-ad) |
| VisA | 8,659 / 0 | 962 / 1,200 / 0 | 9,621 / 1,200 | 1.79 GiB | [VisA 官方说明](https://registry.opendata.aws/visa/) |
| BTAD | 1,799 / 0 | 451 / 290 / 0 | 2,250 / 290 | 5.58 GiB | [BTAD 作者项目](https://github.com/pankajmishra000/VT-ADL) |
| AITEX | — / 0 | 141 / 106 / 0 | 141 / 106 | 168.1 MiB | [AITEX 官方发布页](https://www.aitex.es/afid/) |
| KolektorSDD（SDD） | 0 / 0 | 347 / 52 / 0 | 347 / 52 | 96.8 MiB | [KolektorSDD 官方说明](https://www.vicos.si/resources/kolektorsdd/) |
| DTD-Synthetic | 1,200 / 0 | 357 / 947 / 0 | 1,557 / 947 | 349.4 MiB | [DTD 原版纹理库](https://www.robots.ox.ac.uk/~vgg/data/dtd/) |
| MPDD | 888 / 0 | 176 / 282 / 0 | 1,064 / 282 | 1.70 GiB | [MPDD 作者项目](https://github.com/stepanje/MPDD) |
| MVTec LOCO AD | 1,778 / 305 | 575 / 993 / 0 | 2,658 / 993 | 5.71 GiB | [LOCO 镜像统计](https://datasetninja.com/mvtec-loco-ad) |
| MVTec AD 2 | 2,528 / 302 | 379 / 705 / 4,090 | 4,705 / 3,299 | 30.49 GiB | [MVTec AD 2 论文表 IV](https://arxiv.org/html/2503.21622v1#S3.T4) |
| MVTec 3D-AD RGB | 2,656 / 0 | 249 / 948 / 0 | 2,905 / 948 | 2.20 GiB | [MVTec 官方数据说明](https://www.mvtec.com/research-teaching/datasets/mvtec-3d-ad) |
| Real-IAD | 36,465 / 0 | 63,256 / 51,329 / 0 | 99,721 / 51,329 | 54.86 GiB | [Real-IAD 论文](https://openaccess.thecvf.com/content/CVPR2024/papers/Wang_Real-IAD_A_Real-World_Multi-View_Dataset_for_Benchmarking_Versatile_Industrial_Anomaly_CVPR_2024_paper.pdf) |
| CableInspect-AD | 0 / 0 | 603 / 679 / 0 | 603 / 679 | 3.30 GiB | [CableInspect 作者项目](https://mila-iqia.github.io/cableinspect-ad/) |
| AeBAD-S | 521 / 0 | 490 / 1,149 / 0 | 1,011 / 1,149 | 1.27 GiB | [AeBAD 作者项目](https://github.com/zhangzilongc/MMR) |
| ELPV | 1,206 / 0 | 302 / 1,116 / 0 | 1,508 / 1,116 | 86.1 MiB | [ELPV 标注分布](https://www.dmi.unict.it/ortis/download.php?file=85182507500.pdf&name=2024_EELPV.pdf) |
| DAGM（2007） | 8,050 / 0 | 6,996 / 1,054 / 0 | 14,000 / 2,100 | 5.49 GiB | [DAGM 2007 官方说明](https://hci.iwr.uni-heidelberg.de/content/weakly-supervised-learning-industrial-optical-inspection) |
| KSDD2 | 2,331 / 0 | 894 / 110 / 0 | 2,979 / 356 | 813.1 MiB | [KolektorSDD2 官方说明](https://www.vicos.si/resources/kolektorsdd2/) |
| KSDD2（VisualAD-Author） | 0 / 0 | 356 / 356 / 0 | 356 / 356 | 826.1 MiB | [VisualAD 作者仓库](https://github.com/7HHHHH/VisualAD) |
| MTD | 0 / 0 | 952 / 392 / 0 | 952 / 392 | 50.6 MiB | [MTD 作者仓库](https://github.com/abin24/Magnetic-tile-defect-datasets.) |
| RSDD | 0 / 0 | 387 / 387 / 0 | 387 / 387 | 580.7 MiB | [MoECLIP 作者仓库](https://github.com/CoCoRessa/MoECLIP) |
| AnomalyVFM_Synthetic_Dataset | 56,406 / 0 | 0 / 0 / 0 | 28,203 / 28,203 | 87.52 GiB | [AnomalyVFM 项目主页](https://maticfuc.github.io/anomaly_vfm/) |

**本地统计说明**

- **MVTec AD**：本地 meta.json 的训练图均标为正常。
- **VisA**：采用原版 VisA 的 1cls.csv 划分。扩展版的训练、测试划分及分类型掩膜见本页工业多分类部分。
- **BTAD**：本地 btad.zip 的训练原图均在 ok 目录。
- **AITEX**：本地 meta.json 只收录测试图，共 247 张。AITEX 官方原版列 245 张，本行采用本地版本。
- **KolektorSDD（SDD）**：按原清单，399 张全部列作测试图。本地 fold_0 训练 264 张（正常 230、异常 34），测试 135 张（正常 117、异常 18）。SDD.zip 整包 465.9 MiB，含膨胀掩膜及框标注，原精细掩膜子包不完整。
- **DTD-Synthetic**：本地合成版的 12 个纹理类别各有 100 张正常训练图。公开资料链接至原版 DTD 纹理库。
- **MPDD**：本地训练集有 888 张正常图。本页多分类标签部分列出这批零件的类别和异常类型。
- **MVTec LOCO AD**：采用 3,651 张镜像。训练与验证均为正常图。比原论文多的 7 张均在连接器类（训练 6 张、验证 1 张）。
- **MVTec AD 2**：论文表 IV 汇总两份私有测试集，各有正常 748 张、异常 1,297 张。逐图标签由评测服务器保管。Kaggle 镜像的总数和划分与本行一致。
- **MVTec 3D-AD RGB**：本行只计参考清单收录的 RGB 图像。发布方将训练图标为无缺陷。
- **Real-IAD**：按单幅视角图像计数。总图数 151,050 与作者论文一致，正常总数包含训练和测试的正常图。
- **CableInspect-AD**：本行按原清单收录的 1,282 张测试图统计。作者项目发布的完整版本为 4,798 张。
- **AeBAD-S**：作者发布的训练划分为 good 类。
- **ELPV**：按原清单的二分类计数，缺陷概率为 0 的 1,508 张归入正常，其余 1,116 张归入异常。
- **DAGM（2007）**：据 Labels.txt，训练图中正常 7,004 张、异常 1,046 张。压缩包的两套副本只计一份。椭圆掩膜标出缺陷的大致位置。
- **KSDD2**：全量与文件大小按本地目录实测统计。训练目录另含 2 个无 GT 的副本，未计入 2,331。
- **KSDD2（VisualAD-Author）**：VisualAD 作者整理的正常、异常各 356 张的均衡版本，全部列作测试图。
- **MTD**：磁瓦 5 类缺陷合并为异常，全部列作测试图。
- **RSDD**：采用 Metal15 子集，正常、异常各 387 张，全部列作测试图。公开资料链接至 MoECLIP 作者仓库。
- **AnomalyVFM_Synthetic_Dataset**：共 28,203 组正常图、异常图与掩码，全部作训练数据，不作测试集。
- **KSDD2 至 AnomalyVFM 五行**：来源为组内《2D 零样本异常检测数据集覆盖对照》中的本地实测环境统计，V2 补录。

</details>

<details>
<summary>展开：工业多分类的划分、文件大小与说明</summary>

| 数据集／版本 | 训练／验证 | 测试：正常／异常／未标 | 全量：正常／异常 | 文件大小 | 公开资料 |
| --- | ---: | ---: | ---: | ---: | --- |
| visa_extended | 7,694 / 0 | 1,927 / 1,200 / 0 | 9,621 / 1,200 | 1.78 GiB | [VisA 官方数据说明](https://registry.opendata.aws/visa/) |
| MAD-Real | 490 / 0 | 50 / 221 / 0 | 540 / 221 | 2.19 GiB | [PAD / MAD 论文](https://arxiv.org/html/2310.07716#S3) |
| MAD-Sim | 4,200 / 0 | 638 / 4,951 / 0 | 4,838 / 4,951 | 969.9 MiB | [PAD / MAD 论文](https://arxiv.org/html/2310.07716#S3) |
| MPDD | 888 / 0 | 176 / 282 / 0 | 1,064 / 282 | 1.70 GiB | [MPDD 作者项目](https://github.com/stepanje/MPDD) |

**本地统计说明**

- **visa_extended**：测试 3,127 张（正常 1,927 / 异常 1,200）。按本地 meta.json 计数。1,200 张异常原图对应 1,389 个掩码；179 张图有多种异常。 扩展版采用分类型掩膜和本地划分，原版 VisA 的划分见本页工业二分类部分。
- **MAD-Real**：测试 271 张（正常 50 / 异常 221）。只计 train 和 test 中的原图；221 张异常图均有配对掩码。
- **MAD-Sim**：测试 5,589 张（正常 638 / 异常 4,951）。只计 train 和 test 中的原图；不计缺陷掩码和相机位姿文件。
- **MPDD**：测试 458 张（正常 176 / 异常 282）。只计 train 和 test 中的原图。管件仅有 anomalous 异常标签，包内未再细分。

**V2 补充（来自 `多分类数据集清单_工业医学农业.xlsx`）**

- **异常种类数**：新清单按「对象 × 异常类型」统计异常种类，visa_extended 54 种、MAD-Real 10 种、MAD-Sim 60 种、MPDD 10 种。上表「类别数」仍为对象类别数，两者口径不同。
- **visa_extended**：原包共 62 个对象异常标签组。本地评测 1,878 张（正常 962 / 异常 916），共 54 类。
- **MPDD**：原包共 11 个对象异常标签组，评测共 10 类。
- **下载文件**：4 套数据的当前版本下载链接和版本核对依据见本节「多分类数据集的当前版本下载文件」。

</details>

<details>
<summary>展开：医学二分类的划分、文件大小与说明</summary>

| 数据集／版本 | 训练／验证 | 测试：正常／异常／未标 | 全量：正常／异常 | 文件大小 | 公开资料 |
| --- | ---: | ---: | ---: | ---: | --- |
| BrainTumor | 0 / 0 | 98 / 155 / 0 | 98 / 155 | 8.3 MiB | [BrainTumor 公开数据](https://www.kaggle.com/datasets/navoneel/brain-mri-images-for-brain-tumor-detection) |
| BrainMRI | 7,500 / 0 | 640 / 3,075 / 0 | 8,140 / 3,075 | 386.1 MiB | [BMAD 基准论文](https://arxiv.org/html/2306.11876) |
| LiverCT | 1,542 / 0 | 833 / 660 / 0 | 2,375 / 660 | 37.0 MiB | [BMAD 基准论文](https://arxiv.org/html/2306.11876) |
| RESC（RetinaOCT） | 4,297 / 115 | 1,041 / 764 / 0 | 5,383 / 834 | 2.01 GiB | [BMAD 基准论文](https://arxiv.org/abs/2306.11876) |
| HeadCT | 60 / 0 | 40 / 100 / 0 | 100 / 100 | 24.5 MiB | [Head CT 公开数据](https://www.kaggle.com/datasets/felipekitamura/head-ct-hemorrhage) |
| CVC-ClinicDB | 0 / 0 | 0 / 612 / 0 | 0 / 612 | 52.6 MiB | [CVC 数据发布页](https://pages.cvc.uab.es/CVC-Colon/index.php/databases/) |
| CVC-ColonDB | 0 / 0 | 0 / 380 / 0 | 0 / 380 | 91.3 MiB | [CVC 数据发布页](https://pages.cvc.uab.es/CVC-Colon/index.php/databases/) |
| Kvasir（Kvasir-SEG） | 0 / 0 | 0 / 1,000 / 0 | 0 / 1,000 | 412.6 MiB | [Kvasir-SEG 论文](https://arxiv.org/abs/1911.07069) |
| Endo（EndoTect 2020 测试集） | 0 / 0 | 0 / 200 / 0 | 0 / 200 | 66.1 MiB | [EndoTect 2020 项目](https://github.com/simula/icpr-endotect-2020) |
| ISBI（ISIC 2016 Part 1） | 0 / 0 | 0 / 379 / 0 | 0 / 379 | 231.0 MiB | [ISIC 2016 官方挑战](https://challenge.isic-archive.com/landing/2016/) |
| Br35H | 0 / 0 | 1,500 / 1,500 / 0 | 1,500 / 1,500 | 65.7 MiB | [Br35H（Kaggle）](https://www.kaggle.com/datasets/ahmedhamada0/brain-tumor-detection) |
| CVC-300 | 0 / 0 | 0 / 60 / 0 | 0 / 60 | 15.9 MiB | [Polyp Dataset（Figshare）](https://figshare.com/articles/figure/Polyp_DataSet_zip/21221579) |
| TN3K | 0 / 0 | 0 / 614 / 0 | 0 / 614 | 40.2 MiB | [TN3K 作者仓库](https://github.com/haifangong/TRFE-Net-for-thyroid-nodule-segmentation) |
| OCT17 | 0 / 0 | 242 / 726 / 0 | 242 / 726 | 45.3 MiB | [OCT2017（Mendeley）](https://data.mendeley.com/datasets/rscbjbr9sj/2) |
| HIS | 0 / 0 | 1,003 / 994 / 0 | 1,003 / 994 | 226.1 MiB | [VisualAD 作者仓库](https://github.com/7HHHHH/VisualAD) |

**本地统计说明**

- **BrainTumor**：原清单将 253 张 MRI 均列为测试图。公开版有肿瘤与无肿瘤两类图像级标签。
- **BrainMRI**：全量按参考清单收录的训练、测试图计算。BMAD 的训练集为正常切片。
- **LiverCT**：全量按参考清单收录的训练、测试图计算。BMAD 以正常肝脏切片构成训练集。
- **RESC（RetinaOCT）**：原清单为 6,102 张、1.97 GiB，仅含训练和测试。本地 RetinaOCT.zip 另有 115 张验证图（正常 45、异常 70），本行按完整版本计数。
- **HeadCT**：本地 labels.csv 的 200 张 CT 中，出血与无出血各 100 张。
- **CVC-ClinicDB**：本地 meta.json 只有测试集。612 帧均为息肉图像，每帧均有配对的像素掩膜。
- **CVC-ColonDB**：本地 meta.json 只有测试集。380 帧均为息肉图像，每帧均有配对的像素掩膜。
- **Kvasir（Kvasir-SEG）**：这 1,000 张息肉图在原清单中列为测试图，也是 Endo 的完整训练集。两条记录合计时只在本行计入。
- **Endo（EndoTect 2020 测试集）**：Endo.zip 完整版含 1,200 张息肉图。训练 1,000 张已计入 Kvasir，本行只计 200 张测试图。文件大小为包内测试目录的文件合计，含辅助标注；整包为 226.3 MiB。
- **ISBI（ISIC 2016 Part 1）**：本地只收录分割测试集。meta.json 将 379 张病灶图全部标为异常，标签表示有病灶，良恶性另属其他任务。
- **Br35H**：正常、异常各 1,500 张，全部列作测试图，只有图像级标签。
- **CVC-300**：60 帧均为息肉图像，每帧有配对像素掩膜，全部列作测试图。
- **TN3K**：614 张甲状腺结节超声图均为异常，有配对像素掩膜，全部列作测试图。
- **OCT17**：Kermany OCT2017 的测试子集，正常 242 张、异常 726 张，只有图像级标签。
- **HIS**：组织病理学图像，正常 1,003 张、异常 994 张，只有图像级标签。公开资料链接至 VisualAD 作者仓库。
- **Br35H 至 HIS 五行**：来源为组内《2D 零样本异常检测数据集覆盖对照》中的本地实测环境统计，V2 补录。

</details>

<details>
<summary>展开：医学多分类的划分、文件大小与说明</summary>

| 数据集／版本 | 训练／验证 | 测试：正常／异常／未标 | 全量：正常／异常 | 文件大小 | 公开资料 |
| --- | ---: | ---: | ---: | ---: | --- |
| Figshare 脑肿瘤 MRI（V8） | — / — | — / — / — | 0 / 3,064 | 838.8 MiB | [Figshare V8](https://doi.org/10.6084/m9.figshare.1512427.v8) |
| BKAI-IGH NeoPolyp-Small | 1,000 / 0 | 0 / 0 / 200 | 0 / 1,000 | 313.7 MiB | [Kaggle 镜像 V1](https://www.kaggle.com/datasets/dtruon46/bkai-igh-neopolyp/versions/1) |
| ISIC 2017（Test V2） | 2,000 / 150 | 0 / 600 / 0 | 0 / 2,750 | 12.11 GiB | [ISIC 2017 官方挑战](https://challenge.isic-archive.com/data/#2017) |

**本地统计说明**

- **Figshare 脑肿瘤 MRI（V8）**：原始数据集未划分，表中划分列记为 `—`。3 个肿瘤亚型，3,064 张均用于评测。作者提供五折索引（cvind.mat），4 个 ZIP 各含 766 张。
- **BKAI-IGH NeoPolyp-Small**：原包测试图 200 张无公开掩码，记为「未标」。由 1,000 张有标训练图排除 49 张双类型图和 4 张重复图，评测 947 张。
- **ISIC 2017（Test V2）**：Part 1 分割掩码与 Part 3 诊断标签配对。三类病灶均计为前景，合并训练、验证、测试三个划分并清洗后评测 2,613 张。

</details>

<details>
<summary>展开：农业多分类的划分、文件大小与说明</summary>

| 数据集／版本 | 训练／验证 | 测试：正常／异常／未标 | 全量：正常／异常 | 文件大小 | 公开资料 |
| --- | ---: | ---: | ---: | ---: | --- |
| PlantSeg | 7,916 / 1,247 | 0 / 2,295 / 0 | 0 / 11,458 | 1.58 GiB | [HF 镜像（5 个分片）](https://huggingface.co/datasets/XuVV/plantsegv3/tree/6047557793fc60ef1949f647651f0101c2124e85/data) |
| RiceSeg | — / — | — / — / — | 0 / 5,932 | 191.1 MiB | [原图 V1](https://data.mendeley.com/datasets/fwcj7stb8r/1)；[掩码 V1](https://data.mendeley.com/datasets/92jc6w6mcy/1) |
| Strawberry Disease | 1,450 / 307 | 0 / 743 / 0 | 0 / 2,500 | 533.8 MiB | [作者 Kaggle V1](https://www.kaggle.com/datasets/usmanafzaal/strawberry-disease-detection-dataset/versions/1) |

**本地统计说明**

- **PlantSeg**：34 种宿主、115 个宿主与病害组合。评测 10,655 张。图像、掩码和类别均来自 5 个 Parquet 分片。
- **RiceSeg**：原始数据集未划分，表中划分列记为 `—`。4 类水稻病害。原图与 JPG 掩码配对 5,932 组，合并重复及经核实的变换副本后评测 526 张。
- **Strawberry Disease**：LabelMe 多边形栅格化为像素掩码。原包的 743 张严重度图是测试图副本。清洗后评测 2,271 张。

</details>

<details>
<summary>展开：多分类数据集的当前版本下载文件</summary>

以下文件与组内本地副本核对过版本（核对依据见右列）。大小以字节计。

| 数据集 | 文件 | 内容 | 大小（字节） | 版本核对依据 |
| --- | --- | --- | ---: | --- |
| visa_extended | [visa_extended.zip](https://huggingface.co/datasets/zhKingg/VisA_Extended/resolve/28b429e670d569c1e13690681fe7b3de6a88d9c7/visa_extended.zip) | 图像与像素掩码 | 1,909,173,209 | 远端 SHA-256 与本地 ZIP 一致 |
| MAD-Real | [MAD-Real.zip](https://drive.google.com/file/d/146sKbkUUFW7xJTG2LGm_OgXjMX3fDNxN/view) | 图像与像素掩码 | 2,349,365,651 | 作者项目的真实版。文件名、大小与本地包对应 |
| MAD-Sim | [MAD-Sim.zip](https://drive.google.com/file/d/1XlW5v_PCXMH49RSKICkskKjd2A5YDMQq/view) | 图像与像素掩码 | 1,016,999,653 | 作者项目的仿真版。文件名、大小与本地包对应 |
| MPDD | [MPDD.zip](https://huggingface.co/datasets/meksamiao/mpdd/resolve/7b6f213b2203f696b7018e8d94033fce6aacb30b/MPDD.zip) | 图像与像素掩码 | 1,825,041,283 | 1,628 个成员的路径、大小、CRC 一致。整包 SHA-256 有差异 |
| Figshare 脑肿瘤 MRI（V8） | [brainTumorDataPublic_1-766.zip](https://ndownloader.figshare.com/files/3381290) | MRI 切片和掩码 | 214,401,279 | 发布元数据 MD5 一致 |
| Figshare 脑肿瘤 MRI（V8） | [brainTumorDataPublic_767-1532.zip](https://ndownloader.figshare.com/files/3381296) | MRI 切片和掩码 | 217,848,429 | 发布元数据 MD5 一致 |
| Figshare 脑肿瘤 MRI（V8） | [brainTumorDataPublic_1533-2298.zip](https://ndownloader.figshare.com/files/3381293) | MRI 切片和掩码 | 215,563,856 | 发布元数据 MD5 一致 |
| Figshare 脑肿瘤 MRI（V8） | [brainTumorDataPublic_2299-3064.zip](https://ndownloader.figshare.com/files/3381302) | MRI 切片和掩码 | 231,679,762 | 发布元数据 MD5 一致 |
| Figshare 脑肿瘤 MRI（V8） | [cvind.mat](https://ndownloader.figshare.com/files/7005344) | 五折索引 | 5,736 | 发布元数据 MD5 一致 |
| Figshare 脑肿瘤 MRI（V8） | [README 2024.txt](https://ndownloader.figshare.com/files/51340418) | 作者说明 | 3,303 | 发布元数据 MD5 一致 |
| BKAI-IGH NeoPolyp-Small | [BKAI-IGH_NeoPolyp-Small_v1.zip](https://www.kaggle.com/datasets/dtruon46/bkai-igh-neopolyp/versions/1) | 原图、掩码和提交示例 | 328,955,282 | 镜像 SHA-256 复核一致 |
| ISIC 2017（Test V2） | [ISIC-2017_Training_Data.zip](https://isic-archive.s3.amazonaws.com/challenges/2017/ISIC-2017_Training_Data.zip) | 训练原图 | 6,229,496,702 | 原发布 ETag 复核一致 |
| ISIC 2017（Test V2） | [ISIC-2017_Training_Part1_GroundTruth.zip](https://isic-archive.s3.amazonaws.com/challenges/2017/ISIC-2017_Training_Part1_GroundTruth.zip) | 训练掩码 | 9,321,981 | 原发布 ETag 复核一致 |
| ISIC 2017（Test V2） | [ISIC-2017_Training_Part3_GroundTruth.csv](https://isic-archive.s3.amazonaws.com/challenges/2017/ISIC-2017_Training_Part3_GroundTruth.csv) | 训练诊断标签 | 44,040 | 官方 ETag 复核一致 |
| ISIC 2017（Test V2） | [ISIC-2017_Validation_Data.zip](https://isic-archive.s3.amazonaws.com/challenges/2017/ISIC-2017_Validation_Data.zip) | 验证原图 | 920,895,119 | 官方 ETag 复核一致 |
| ISIC 2017（Test V2） | [ISIC-2017_Validation_Part1_GroundTruth.zip](https://isic-archive.s3.amazonaws.com/challenges/2017/ISIC-2017_Validation_Part1_GroundTruth.zip) | 验证掩码 | 572,320 | 官方 ETag 复核一致 |
| ISIC 2017（Test V2） | [ISIC-2017_Validation_Part3_GroundTruth.csv](https://isic-archive.s3.amazonaws.com/challenges/2017/ISIC-2017_Validation_Part3_GroundTruth.csv) | 验证诊断标签 | 3,340 | 官方 ETag 复核一致 |
| ISIC 2017（Test V2） | [ISIC-2017_Test_v2_Data.zip](https://isic-archive.s3.amazonaws.com/challenges/2017/ISIC-2017_Test_v2_Data.zip) | 测试 V2 原图 | 5,826,753,548 | 原发布 ETag 复核一致 |
| ISIC 2017（Test V2） | [ISIC-2017_Test_v2_Part1_GroundTruth.zip](https://isic-archive.s3.amazonaws.com/challenges/2017/ISIC-2017_Test_v2_Part1_GroundTruth.zip) | 测试 V2 掩码 | 19,120,388 | 原发布 ETag 复核一致 |
| ISIC 2017（Test V2） | [ISIC-2017_Test_v2_Part3_GroundTruth.csv](https://isic-archive.s3.amazonaws.com/challenges/2017/ISIC-2017_Test_v2_Part3_GroundTruth.csv) | 测试 V2 诊断标签 | 13,240 | 原发布 ETag 复核一致 |
| PlantSeg | [train-00000-of-00003.parquet](https://huggingface.co/datasets/XuVV/plantsegv3/resolve/6047557793fc60ef1949f647651f0101c2124e85/data/train-00000-of-00003.parquet) | 训练分片 | 366,224,835 | 镜像 SHA-256 一致 |
| PlantSeg | [train-00001-of-00003.parquet](https://huggingface.co/datasets/XuVV/plantsegv3/resolve/6047557793fc60ef1949f647651f0101c2124e85/data/train-00001-of-00003.parquet) | 训练分片 | 423,968,457 | 镜像 SHA-256 一致 |
| PlantSeg | [train-00002-of-00003.parquet](https://huggingface.co/datasets/XuVV/plantsegv3/resolve/6047557793fc60ef1949f647651f0101c2124e85/data/train-00002-of-00003.parquet) | 训练分片 | 381,396,056 | 镜像 SHA-256 一致 |
| PlantSeg | [validation-00000-of-00001.parquet](https://huggingface.co/datasets/XuVV/plantsegv3/resolve/6047557793fc60ef1949f647651f0101c2124e85/data/validation-00000-of-00001.parquet) | 验证分片 | 179,389,928 | 镜像 SHA-256 一致 |
| PlantSeg | [test-00000-of-00001.parquet](https://huggingface.co/datasets/XuVV/plantsegv3/resolve/6047557793fc60ef1949f647651f0101c2124e85/data/test-00000-of-00001.parquet) | 测试分片 | 350,474,187 | 镜像 SHA-256 一致 |
| RiceSeg | [Rice Leaf Disease Images.7z](https://data.mendeley.com/public-files/datasets/fwcj7stb8r/files/fd8717c4-0d65-4c80-a76c-3b61cb68e80d/file_downloaded) | 原始图像 | 179,355,409 | 发布记录 SHA-256 一致 |
| RiceSeg | [Rice_Leaf_Disease_Segmentation_Masks.zip](https://data.mendeley.com/public-files/datasets/92jc6w6mcy/files/fd65f577-8ca7-4787-98ee-2c574e53debc/file_downloaded) | 病害掩码 | 21,027,736 | 官方 SHA-256 一致 |
| Strawberry Disease | [Strawberry_Disease_Detection_Dataset_Kaggle_v1.zip](https://www.kaggle.com/datasets/usmanafzaal/strawberry-disease-detection-dataset/versions/1) | 图像、多边形与严重度副本 | 559,702,300 | 原下载存储 MD5 一致 |

</details>

<details>
<summary>展开：视频数据的划分、文件大小与说明</summary>

| 数据集／版本 | 训练／验证 | 测试：正常／异常／未标 | 全量：正常／异常 | 文件大小 | 公开资料 |
| --- | ---: | ---: | ---: | ---: | --- |
| UCSD Ped2 | 2,550 / 0 | 362 / 1,648 / 0 | 2,912 / 1,648 | 276.1 MiB | [UCSD 数据集论文](https://www.svcl.ucsd.edu/publications/journal/2013/pami.anomaly/pami_anomaly.pdf) |
| AeBAD-V | 707 / 0 | 707 / 1,538 / 0 | 1,414 / 1,538 | 272.1 MiB | [AeBAD 作者项目](https://github.com/zhangzilongc/MMR) |

**本地统计说明**

- **UCSD Ped2**：按视频帧计数。训练集以正常行人活动为基准。
- **AeBAD-V**：按视频帧计数。作者发布的训练划分为 good 类。

</details>

## 多分类标签

「异常图像数」按对象统计（医学与农业多分类为清洗后的评测图像数）；同一图像可带多个标签，因此**类型计数相加可能大于异常图像数**。「异常标签组数」按原表归并口径保留（例如原始标签 `leak` 和 `leak_mask` 可归在同一组），不要用它代替原始标签数。

医学与农业多分类中，「异常类型（图像数）」是清洗、去重后的评测计数，「包内原始标签（图像数）」是原包计数，两列数字不同属正常（例如 RiceSeg 原包 5,932 组配对，去重后评测 526 张）。

<a name="visa-extended-labels"></a>

<details>
<summary>展开：visa_extended 的异常标签</summary>

| 对象类别（原名） | 对象说明 | 异常图像数 | 异常标签组数 | 异常类型（图像数） | 包内原始标签（图像数） |
| --- | --- | ---: | ---: | --- | --- |
| candle | 蜡烛 | 100 | 7 | 破损（25）；多余部件或材料（9）；熔合（13）； 缺失（15）；颗粒异物（17）；斑点（22）； 烛芯异常（11） | damaged (25); extra (9); melded (13); missing (15); particles (17); spot (22); weird_wick (11) |
| capsules | 胶囊 | 100 | 5 | 气泡（49）；破损（20）；变色（15）；泄漏（20）； 划痕（15） | bubble (49); damaged (20); discolor (15); leak (19); leak_mask (1); scratch (15) |
| cashew | 腰果 | 100 | 6 | 断裂（25）；焦痕（15）；孔洞（21）；划痕（16）； 斑点（25）；黏连（6） | broken (25); burnt (15); hole (1); holes (20); scratch (16); spot (25); stuck (6) |
| chewinggum | 口香糖 | 100 | 4 | 裂纹（28）；缺失（70）；划痕（14）；斑点（25） | crack (28); missing (70); scratch (14); spot (25) |
| fryum | Fryum 零食 | 100 | 5 | 断裂（30）；焦痕（9）；划痕（9）；斑点（36）； 黏连（20） | broken (30); burnt (9); scratch (9); spot (36); stuck (20) |
| macaroni1 | 通心粉 1 | 100 | 5 | 断裂（10）；缺口（25）；裂纹（14）；划痕（27）； 斑点（37） | broken (10); chip (25); crack (14); scratch (27); spot (37) |
| macaroni2 | 通心粉 2 | 100 | 5 | 断裂（10）；缺口（25）；裂纹（12）；划痕（25）； 斑点（35） | broken (10); chip (25); crack (12); scratch (25); spot (35) |
| pcb1 | 印刷电路板 1 | 100 | 4 | 弯曲（15）；熔化（52）；缺失（20）；划痕（21） | bent (15); melt (52); missing (20); scratch (21) |
| pcb2 | 印刷电路板 2 | 100 | 4 | 弯曲（15）；熔化（54）；缺失（19）；划痕（19） | bent (15); melt (54); missing (19); scratch (19) |
| pcb3 | 印刷电路板 3 | 100 | 4 | 弯曲（20）；熔化（41）；缺失（20）；划痕（25） | bent (20); melt (41); missing (20); scratch (25) |
| pcb4 | 印刷电路板 4 | 100 | 7 | 焦痕（8）；损伤（19）；污垢（39）； 多余部件或材料（26）；缺失（33）；划痕（17）； 错位（12） | burnt (8); damage (19); dirt (39); extra (26); missing (33); scratch (17); wrong_place (12) |
| pipe_fryum | 管状 Fryum 零食 | 100 | 6 | 断裂（25）；焦痕（16）；裂纹（10）；划痕（22）； 斑点（31）；黏连（10） | broken (25); burnt (16); crack (10); scratch (22); spot (31); stuck (10) |

</details>

<a name="mad-real-labels"></a>

<details>
<summary>展开：MAD-Real 的异常标签</summary>

| 对象类别（原名） | 对象说明 | 异常图像数 | 异常标签组数 | 异常类型（图像数） | 包内原始标签（图像数） |
| --- | --- | ---: | ---: | --- | --- |
| Bear | 熊 | 24 | 1 | 污渍（24） | Stains (24) |
| Bird | 鸟 | 22 | 1 | 部件缺失（22） | Missing (22) |
| Elephant | 大象 | 18 | 1 | 部件缺失（18） | Missing (18) |
| Parrot | 鹦鹉 | 23 | 1 | 部件缺失（23） | Missing (23) |
| Pig | 猪 | 17 | 1 | 部件缺失（17） | Missing (17) |
| Puppy | 小狗 | 20 | 1 | 污渍（20） | Stains (20) |
| Scorpion | 蝎子 | 23 | 1 | 部件缺失（23） | Missing (23) |
| Turtle | 龟 | 21 | 1 | 污渍（21） | Stains (21) |
| Unicorn | 独角兽 | 21 | 1 | 部件缺失（21） | Missing (21) |
| Whale | 鲸 | 32 | 1 | 污渍（32） | Stains (32) |

</details>

<a name="mad-sim-labels"></a>

<details>
<summary>展开：MAD-Sim 的异常标签</summary>

| 对象类别（原名） | 对象说明 | 异常图像数 | 异常标签组数 | 异常类型（图像数） | 包内原始标签（图像数） |
| --- | --- | ---: | ---: | --- | --- |
| 01Gorilla | 大猩猩 | 239 | 3 | 毛刺（67）；部件缺失（137）；污渍（35） | Burrs (67); Missing (137); Stains (35) |
| 02Unicorn | 独角兽 | 222 | 3 | 毛刺（55）；部件缺失（132）；污渍（35） | Burrs (55); Missing (132); Stains (35) |
| 03Mallard | 绿头鸭 | 217 | 3 | 毛刺（27）；部件缺失（157）；污渍（33） | Burrs (27); Missing (157); Stains (33) |
| 04Turtle | 龟 | 197 | 3 | 毛刺（32）；部件缺失（130）；污渍（35） | Burrs (32); Missing (130); Stains (35) |
| 05Whale | 鲸 | 251 | 3 | 毛刺（71）；部件缺失（127）；污渍（53） | Burrs (71); Missing (127); Stains (53) |
| 06Bird | 鸟 | 251 | 3 | 毛刺（51）；部件缺失（160）；污渍（40） | Burrs (51); Missing (160); Stains (40) |
| 07Owl | 猫头鹰 | 200 | 3 | 毛刺（41）；部件缺失（115）；污渍（44） | Burrs (41); Missing (115); Stains (44) |
| 08Sabertooth | 剑齿兽 | 241 | 3 | 毛刺（58）；部件缺失（136）；污渍（47） | Burrs (58); Missing (136); Stains (47) |
| 09Swan | 天鹅 | 250 | 3 | 毛刺（66）；部件缺失（143）；污渍（41） | Burrs (66); Missing (143); Stains (41) |
| 10Sheep | 绵羊 | 252 | 3 | 毛刺（39）；部件缺失（150）；污渍（63） | Burrs (39); Missing (150); Stains (63) |
| 11Pig | 猪 | 284 | 3 | 毛刺（76）；部件缺失（138）；污渍（70） | Burrs (76); Missing (138); Stains (70) |
| 12Zalika | Zalika 玩具 | 243 | 3 | 毛刺（56）；部件缺失（130）；污渍（57） | Burrs (56); Missing (130); Stains (57) |
| 13Pheonix | 凤凰 | 305 | 3 | 毛刺（86）；部件缺失（150）；污渍（69） | Burrs (86); Missing (150); Stains (69) |
| 14Elephant | 大象 | 276 | 3 | 毛刺（72）；部件缺失（149）；污渍（55） | Burrs (72); Missing (149); Stains (55) |
| 15Parrot | 鹦鹉 | 202 | 3 | 毛刺（29）；部件缺失（131）；污渍（42） | Burrs (29); Missing (131); Stains (42) |
| 16Cat | 猫 | 307 | 3 | 毛刺（98）；部件缺失（151）；污渍（58） | Burrs (98); Missing (151); Stains (58) |
| 17Scorpion | 蝎子 | 235 | 3 | 毛刺（61）；部件缺失（121）；污渍（53） | Burrs (61); Missing (121); Stains (53) |
| 18Obesobeso | Obesobeso 玩具 | 285 | 3 | 毛刺（101）；部件缺失（123）；污渍（61） | Burrs (101); Missing (123); Stains (61) |
| 19Bear | 熊 | 259 | 3 | 毛刺（88）；部件缺失（112）；污渍（59） | Burrs (88); Missing (112); Stains (59) |
| 20Puppy | 小狗 | 235 | 3 | 毛刺（63）；部件缺失（125）；污渍（47） | Burrs (63); Missing (125); Stains (47) |

</details>

<a name="mpdd-labels"></a>

<details>
<summary>展开：MPDD 的异常标签</summary>

| 对象类别（原名） | 对象说明 | 异常图像数 | 异常标签组数 | 异常类型（图像数） | 包内原始标签（图像数） |
| --- | --- | ---: | ---: | --- | --- |
| bracket_black | 黑色支架 | 47 | 2 | 孔洞（12）；划痕（35） | hole (12); scratches (35) |
| bracket_brown | 棕色支架 | 51 | 2 | 弯曲并伴部件不匹配（17）；部件不匹配（34） | bend_and_parts_mismatch (17); parts_mismatch (34) |
| bracket_white | 白色支架 | 30 | 2 | 涂装缺陷（13）；划痕（17） | defective_painting (13); scratches (17) |
| connector | 连接件 | 14 | 1 | 部件不匹配（14） | parts_mismatch (14) |
| metal_plate | 金属板 | 71 | 3 | 明显锈蚀（14）；划痕（34）；全面锈蚀（23） | major_rust (14); scratches (34); total_rust (23) |
| tubes | 管件 | 69 | 1 | 异常（未细分）（69） | anomalous (69) |

</details>

<a name="figshare-labels"></a>

<details>
<summary>展开：Figshare 脑肿瘤 MRI（V8）的病灶标签</summary>

| 对象类别（原名） | 对象说明 | 异常图像数 | 异常标签组数 | 异常类型（图像数） | 包内原始标签（图像数） |
| --- | --- | ---: | ---: | --- | --- |
| brain_mri | 脑部 MRI | 3,064 | 3 | 脑膜瘤（708）；胶质瘤（1,426）；垂体瘤（930） | 1 meningioma (708); 2 glioma (1,426); 3 pituitary_tumor (930) |

</details>

<a name="neopolyp-labels"></a>

<details>
<summary>展开：BKAI-IGH NeoPolyp-Small 的病灶标签</summary>

| 对象类别（原名） | 对象说明 | 异常图像数 | 异常标签组数 | 异常类型（图像数） | 包内原始标签（图像数） |
| --- | --- | ---: | ---: | --- | --- |
| colorectal_endoscopy | 结肠镜息肉 | 947 | 2 | 肿瘤性息肉（690）；非肿瘤性息肉（257） | neoplastic (694); non_neoplastic (257); neoplastic+non_neoplastic (49) |

</details>

<a name="isic2017-labels"></a>

<details>
<summary>展开：ISIC 2017（Test V2）的病灶标签</summary>

| 对象类别（原名） | 对象说明 | 异常图像数 | 异常标签组数 | 异常类型（图像数） | 包内原始标签（图像数） |
| --- | --- | ---: | ---: | --- | --- |
| skin_dermoscopy | 皮肤镜病灶 | 2,613 | 3 | 黑色素瘤（489）；脂溢性角化（371）；色素痣（1,753） | melanoma (521); seborrheic_keratosis (386); nevus (1,843) |

</details>

<a name="plantseg-labels"></a>

<details>
<summary>展开：PlantSeg（34 种宿主）的病害标签</summary>

| 对象类别（原名） | 对象说明 | 异常图像数 | 异常标签组数 | 异常类型（图像数） | 包内原始标签（图像数） |
| --- | --- | ---: | ---: | --- | --- |
| apple | 苹果 | 561 | 4 | 黑腐病（81）；花叶病毒病（89）；锈病（136）；疮痂病（255） | apple black rot (83); apple mosaic virus (89); apple rust (139); apple scab (258) |
| banana | 香蕉 | 510 | 6 | 炭疽病（67）；黑条叶斑病（148）；束顶病（128）；雪茄端腐病（54）；Cordana 叶斑病（50）；巴拿马病（63） | banana anthracnose (71); banana black leaf streak (167); banana bunchy top (157); banana cigar end rot (60); banana cordana leaf spot (55); banana panama disease (63) |
| basil | 罗勒 | 63 | 1 | 霜霉病（63） | basil downy mildew (63) |
| bean | 菜豆 | 224 | 3 | 晕枯病（55）；花叶病毒病（56）；锈病（113） | bean halo blight (56); bean mosaic virus (58); bean rust (115) |
| bell_pepper | 甜椒 | 216 | 4 | 细菌性斑点病（64）；脐腐病（106）；蛙眼叶斑病（20）；白粉病（26） | bell pepper bacterial spot (76); bell pepper blossom end rot (112); bell pepper frogeye leaf spot (31); bell pepper powdery mildew (28) |
| blueberry | 蓝莓 | 203 | 5 | 炭疽病（38）；葡萄孢枯病（36）；僵果病（45）；锈病（43）；灼枯病（41） | blueberry anthracnose (42); blueberry botrytis blight (36); blueberry mummy berry (47); blueberry rust (43); blueberry scorch (43) |
| broccoli | 西兰花 | 85 | 3 | 链格孢叶斑病（48）；霜霉病（27）；环斑病（10） | broccoli alternaria leaf spot (65); broccoli downy mildew (29); broccoli ring spot (16) |
| cabbage | 甘蓝 | 246 | 3 | 链格孢叶斑病（48）；黑腐病（115）；霜霉病（83） | cabbage alternaria leaf spot (61); cabbage black rot (131); cabbage downy mildew (84) |
| carrot | 胡萝卜 | 147 | 3 | 链格孢叶枯病（58）；凹斑病（72）；尾孢叶枯病（17） | carrot alternaria leaf blight (60); carrot cavity spot (72); carrot cercospora leaf blight (19) |
| cauliflower | 花椰菜 | 69 | 2 | 链格孢叶斑病（38）；细菌性软腐病（31） | cauliflower alternaria leaf spot (54); cauliflower bacterial soft rot (36) |
| celery | 芹菜 | 63 | 2 | 炭疽病（28）；早疫病（35） | celery anthracnose (29); celery early blight (36) |
| cherry | 樱桃 | 138 | 2 | 叶斑病（106）；白粉病（32） | cherry leaf spot (106); cherry powdery mildew (33) |
| citrus | 柑橘 | 518 | 2 | 溃疡病（385）；黄龙病（133） | citrus canker (390); citrus greening disease (133) |
| coffee | 咖啡 | 277 | 4 | 浆果斑病（101）；黑腐病（6）；褐眼斑病（12）；叶锈病（158） | coffee berry blotch (118); coffee black rot (7); coffee brown eye spot (20); coffee leaf rust (159) |
| corn | 玉米 | 615 | 4 | 灰叶斑病（107）；大斑病（130）；锈病（176）；黑穗病（202） | corn gray leaf spot (107); corn northern leaf blight (130); corn rust (177); corn smut (202) |
| cucumber | 黄瓜 | 468 | 3 | 角斑病（182）；青枯病（108）；白粉病（178） | cucumber angular leaf spot (182); cucumber bacterial wilt (108); cucumber powdery mildew (188) |
| eggplant | 茄子 | 134 | 3 | 尾孢叶斑病（57）；拟茎点霉果腐病（44）；疫霉病（33） | eggplant cercospora leaf spot (60); eggplant phomopsis fruit rot (46); eggplant phytophthora blight (33) |
| garlic | 大蒜 | 197 | 2 | 叶枯病（91）；锈病（106） | garlic leaf blight (92); garlic rust (106) |
| ginger | 姜 | 86 | 2 | 叶斑病（24）；纹枯病（62） | ginger leaf spot (25); ginger sheath blight (68) |
| grape | 葡萄 | 552 | 4 | 黑腐病（121）；霜霉病（275）；叶斑病（85）；卷叶病（71） | grape black rot (122); grape downy mildew (280); grape leaf spot (91); grapevine leafroll disease (71) |
| lettuce | 生菜 | 121 | 2 | 霜霉病（82）；花叶病毒病（39） | lettuce downy mildew (84); lettuce mosaic virus (39) |
| maple | 枫树 | 113 | 1 | 焦油斑病（113） | maple tar spot (114) |
| peach | 桃 | 438 | 5 | 炭疽病（13）；褐腐病（163）；卷叶病（182）；锈病（8）；疮痂病（72） | peach anthracnose (13); peach brown rot (173); peach leaf curl (182); peach rust (8); peach scab (78) |
| plum | 李 | 213 | 5 | 细菌性斑点病（16）；褐腐病（75）；囊果病（57）；痘病毒病（31）；锈病（34） | plum bacterial spot (16); plum brown rot (81); plum pocket disease (57); plum pox virus (33); plum rust (34) |
| potato | 马铃薯 | 228 | 2 | 早疫病（113）；晚疫病（115） | potato early blight (126); potato late blight (117) |
| raspberry | 覆盆子 | 117 | 4 | 火疫病（28）；灰霉病（36）；叶斑病（18）；黄锈病（35） | raspberry fire blight (34); raspberry gray mold (40); raspberry leaf spot (18); raspberry yellow rust (37) |
| rice | 水稻 | 153 | 2 | 稻瘟病（83）；纹枯病（70） | rice blast (83); rice sheath blight (76) |
| soybean | 大豆 | 689 | 6 | 细菌性叶枯病（84）；褐斑病（54）；霜霉病（131）；蛙眼叶斑病（191）；花叶病（113）；锈病（116） | soybean bacterial blight (91); soybean brown spot (71); soybean downy mildew (153); soybean frog eye leaf spot (238); soybean mosaic (117); bean rust [ID 88] (118) |
| squash | 南瓜类 | 172 | 1 | 白粉病（172） | squash powdery mildew (182) |
| strawberry | 草莓 | 97 | 2 | 炭疽病（58）；叶灼病（39） | strawberry anthracnose (58); strawberry leaf scorch (39) |
| tobacco | 烟草 | 175 | 4 | 青霉病（56）；褐斑病（59）；蛙眼叶斑病（19）；花叶病毒病（41） | tobacco blue mold (60); tobacco brown spot (66); tobacco frogeye leaf spot (28); tobacco mosaic virus (41) |
| tomato | 番茄 | 865 | 7 | 细菌性叶斑病（104）；早疫病（175）；晚疫病（163）；叶霉病（155）；花叶病毒病（58）；壳针孢叶斑病（121）；黄化曲叶病毒病（89） | tomato bacterial leaf spot (109); tomato early blight (187); tomato late blight (163); tomato leaf mold (156); tomato mosaic virus (63); tomato septoria leaf spot (130); tomato yellow leaf curl virus (93) |
| wheat | 小麦 | 1,500 | 8 | 细菌性条斑病（黑颖）（109）；赤霉病（240）；叶锈病（121）；散黑穗病（168）；白粉病（253）；壳针孢斑病（176）；秆锈病（132）；条锈病（301） | wheat bacterial leaf streak (black chaff) (117); wheat head scab (319); wheat leaf rust (132); wheat loose smut (215); wheat powdery mildew (271); wheat septoria blotch (232); wheat stem rust (148); wheat stripe rust (358) |
| zucchini | 西葫芦 | 402 | 4 | 青枯病（69）；霜霉病（43）；白粉病（195）；黄花叶病毒病（95） | zucchini bacterial wilt (70); zucchini downy mildew (44); zucchini powdery mildew (213); zucchini yellow mosaic virus (95) |

</details>

<a name="riceseg-labels"></a>

<details>
<summary>展开：RiceSeg 的病害标签</summary>

| 对象类别（原名） | 对象说明 | 异常图像数 | 异常标签组数 | 异常类型（图像数） | 包内原始标签（图像数） |
| --- | --- | ---: | ---: | --- | --- |
| rice_leaf | 水稻叶片 | 526 | 4 | 细菌性白叶枯病（75）；稻瘟病（80）；水稻褐斑病（101）；水稻东格鲁病（270） | Bacterialblight (1,584); Blast (1,440); Brownspot (1,600); Tungro (1,308) |

</details>

<a name="strawberry-labels"></a>

<details>
<summary>展开：Strawberry Disease 的病害标签</summary>

| 对象类别（原名） | 对象说明 | 异常图像数 | 异常标签组数 | 异常类型（图像数） | 包内原始标签（图像数） |
| --- | --- | ---: | ---: | --- | --- |
| strawberry_plant | 草莓植株 | 2,271 | 7 | 角斑病（324）；炭疽果腐病（94）；花枯病（196）；灰霉病（447）；叶斑病（552）；果实白粉病（125）；叶片白粉病（533） | Angular Leafspot (435); Anthracnose Fruit Rot (100); Blossom Blight (209); Gray Mold (476); Leaf Spot (615); Powdery Mildew Fruit (141); Powdery Mildew Leaf (533) |

</details>

## 如何更新

在 GitHub 上编辑本页并提交 Pull Request（PR），由组内维护者核对。**以后以本 README 为目录，Excel 仅作初始来源**，不需要两边重复维护。

1. **必填速查行**：在合适的分区新增或更新一行，写清数据集名／版本、图像内容、类别数、总图数和标注类型；未知字段填 `待核实`。同名数据先确认是新版本、新划分，还是已有条目，不要直接重复登记。
2. **已知再填详情**：在对应折叠区添加或修改划分、大小、公开来源和口径说明；有异常标签明细时再补标签表。改划分时顺手检查速查总数和说明是否一致。数据有重叠、仅有测试划分、计数单位不同、缺少逐图标签或需要申请访问时，写在说明里。
3. 更新顶部日期，预览表格，并检查公开链接和权限说明。**不要提交原始图像、压缩包、组内存储路径或访问凭据。** 只供组内使用时，请保持仓库为私有。

可复制行模板（分别填入速查表和对应折叠区）：

```markdown
| 数据集／版本 | 图像内容 | 类别数 | 总图数 | 标注类型 |
| 数据集／版本 | 训练数 / 验证数 | 测试正常 / 测试异常 / 测试未标 | 全量正常 / 全量异常 | 文件大小 | [公开资料](https://example.org/) |
```

初始来源：`二分类数据集清单.xlsx` 的「数据集汇总」，`多分类数据集清单.xlsx` 的「数据集汇总」「类别异常明细」，以及 `多分类数据集清单_工业医学农业.xlsx` 的「数据集汇总」「类别异常明细」「当前版本下载」，以及《2D 零样本异常检测数据集覆盖对照》（`数据集覆盖对照.md`）的「本地多出的数据集」。本页只转录这些清单中的统计和链接，未重新盘点数据包或核验外链可用性。

## 版本记录

- **V2（2026-12-14）**：依据 `多分类数据集清单_工业医学农业.xlsx` 新增医学多分类 3 套（Figshare 脑肿瘤 MRI、BKAI-IGH NeoPolyp-Small、ISIC 2017）和农业多分类 3 套（PlantSeg、RiceSeg、Strawberry Disease），并补充划分、下载文件与标签明细。新清单中的 4 套工业多分类（visa_extended、MAD-Real、MAD-Sim、MPDD）已在 V1 登记，原有内容不改，只补充异常种类数、评测口径和当前版本下载文件。
- **V2 补充（2026-12-14）**：依据 `数据集覆盖对照.md` 新增工业二分类 4 套（KSDD2、KSDD2（VisualAD-Author）、MTD、RSDD）、合成训练数据 1 套（AnomalyVFM_Synthetic_Dataset）和医学二分类 5 套（Br35H、CVC-300、TN3K、OCT17、HIS），并补充 BrainTumor／BrainMRI 等命名对照提醒。对照表中两边共有的 18 套与组内已有的 6 套沿用原内容，未改动。
- **V1（2026-11-20）**：由二分类与多分类两份初始清单整理。
