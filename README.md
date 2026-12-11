# hamer-distillation
蒸馏的失败品，效果达不到我的预期
## 权重

在仓库的 **Releases → Assets** 中按下表文件名选择。三份权重都来自 seed 0，每份约 212.4 MiB，我只上传了结果最好了的。万一哪一天需要使用

| 文件 | 用途 |
| --- | --- |
| `deit-s16-hamer-kd-30k-s0.pt` | 主蒸馏模型，与纯监督基线共享 25k 热身起点和 30k 总预算 |
| `deit-s16-gt-30k-s0.pt` | 同预算纯监督对照，三个发布模型中 HO3D 留出误差最低 |
| `deit-s16-hamer-kd-40k-s0.pt` | 从 30k 蒸馏模型继续训练 10k 步，用于比较训练预算 |

## 训练方法

学生使用 ImageNet 预训练的 DeiT-S/16 骨干、新初始化的 HaMeR Transformer 回归头和固定的右手 MANO 解码器。可训练参数为 55,656,941。先用真实标注训练 25,000 步，再从同一断点分出两条支路，每条训练 5,000 步，batch size 为 64。

- **纯监督**继续使用有效的二维关节、三维关节和 MANO 参数标注。
- **输出蒸馏**在相同监督上增加冻结 HaMeR 的二维关节、腕相对三维关节和 MANO 参数损失，蒸馏系数为 0.5。部署时仅运行学生。
- **40k 续训**保留输出蒸馏和优化器状态，再做 10,000 次更新，学习率由 `1e-5` 余弦降至 `1e-6`。

学生训练清单包含 1,828,574 个手实例，来自 FreiHAND、InterHand2.6M、MTC、COCO-WholeBody、RHD、Halpe、MPII NZSL、HO3D、H2O3D 和 DexYCB。两条 30k 支路使用相同的数据、采样和增强。

## 结果

PA-MPJPE 是经过相似变换对齐后的平均关节位置误差，单位为毫米，越低越好。综合开发集共 2,000 例，PA 对六个有三维标注的来源等权平均。HO3D 留出集取自训练来源的 21 条序列，共 672 例。这些留出样本均未用于更新模型。

| 模型 | 综合开发 PA，seed 0 | HO3D 留出 PA，seed 0 | 综合开发 PA，seed 1 | HO3D 留出 PA，seed 1 |
| --- | ---: | ---: | ---: | ---: |
| 纯监督 30k | 9.625 | **9.699** | 9.619 | **9.827** |
| HaMeR 输出蒸馏 30k | 9.564 | 9.807 | 9.595 | 9.829 |
| HaMeR 输出蒸馏 40k | **9.363** | 9.944 | 未训练 | 未训练 |

同预算下，蒸馏将两种子的综合开发平均误差从 9.622 降到 9.580 mm，HO3D 留出平均误差从 9.763 升到 9.818 mm。seed 0 继续蒸馏至 40k 后，综合开发集再改善 0.201 mm，HO3D 留出误差又增加 0.137 mm。我们的首要目标是 **HO3Dv2 官方测试 PA-MPJPE ≤ 8.00 mm**。

## 加载与推理

仓库根目录的 `student.py` 定义模型与加载函数。验证环境为 Python 3.10、PyTorch 2.1.2、timm 0.9.12。先按 HaMeR 的安装说明配置可导入的 `hamer` 包及依赖，从其数据包取得 `mano_mean_params.npz`，并从 MANO 官网取得 `MANO_RIGHT.pkl`。验证使用的 HaMeR 提交是 `3a01849f4148352e9260b69bf28b65d1671a4905`。[HaMeR 安装与数据说明](https://github.com/geopavlakos/hamer) · [MANO 下载与许可](https://mano.is.tue.mpg.de/)

| 文件 | SHA-256 |
| --- | --- |
| `deit-s16-hamer-kd-30k-s0.pt` | `cc22617e1544e2eddd51ef41c5a42e0d0e05d87ec65bf027b898ca13a3931b20` |
| `deit-s16-gt-30k-s0.pt` | `d7be27e384f9336383b4b8dbe93f66e878a578563d343076c60d3b5104ab2905` |
| `deit-s16-hamer-kd-40k-s0.pt` | `d095d5de97c6e719a6653bf1e81c0963f43afb255743e09ac4cf3b281918f7f0` |
