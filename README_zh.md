# Dual-Stream Graph Alignment Network with Progressive Training for Temporal Video Grounding


> 胡战捷, 张博麟, 王建华, 郑剑波, Takahiro Komamizu, Ichiro Ide, 钱江波

<p align="center">
  <a href="./README.md"><img alt="README in English" src="https://img.shields.io/badge/English-DBEDFA"></a>
  <a href="./README_zh.md"><img alt="简体中文版自述文件" src="https://img.shields.io/badge/简体中文-DFE0E5"></a>
</p>


<!-- 语法：[标题文字](文件相对路径#锚点名称)   -->
<summary><b>📕 目录</b></summary>

- [任务定义](#任务定义)
- [模型架构](#模型架构)
- [数据准备](./data_preparation/data_preparation_README_zh.md)
- [环境配置](./environment/env_README_zh.md)
- [文件与目录说明](#文件与目录说明)
- [主要结果](#主要结果)
- [更多信息](#更多信息)

## 任务定义

**视频时序定位**任务的目标是在未剪辑视频中根据给定语言查询找到对应的精确时段。

![](./images/TVG_definition_zh.png)

## 模型架构

![the proposed DSGAN](./images/2_0326_zh.png)

上图为提出的**双流图对齐网络（DSGAN）**示意图。该模型主要包含以下三个关键设计：

- **时序与空间图表示**：  
  DSGAN 使用两个互补图分支联合建模时序与空间视觉特征，并通过**位置级节点对齐（PNA）**对齐两个分支中的对应节点，以缓解异构表示之间的语义差异。

- **查询感知的图构建**：  
  **自适应图建模（AGM）**结合**查询-视频片段对比学习（QCCL）**与自适应边选择。QCCL 对齐视频片段及其对应查询，自适应边选择则增强与查询相关的图连接并抑制噪声。

- **渐进式由易到难训练策略（PEHT）**： 
  PEHT 在训练轮次间交替优化粗粒度与细粒度候选分支，先强调语义定位，再逐步细化时序边界，从而提升边界精度与训练稳定性。

具体机制详见稿件。

## 文件与目录说明

```plaintext
MAIN_CODE/
├── test1.py                    # 推理入口，可在此配置参数
├── train1.py                   # 训练入口，可在此配置参数
├── UTiLs/                      # 通用工具函数与辅助脚本
│     └─ CheckParameters/                    
│           └── PrintObj.py     # 工具类：用于打印复杂数据结构详情
├── dataset/                    # 各数据集标注与标签文件
├── configs/                    # 数据集相关配置文件
│   └── config_baby.yaml        # 示例调试数据集配置，含详细注释
├── good_testing/               # 项目辅助测试脚本
├── data/                       # 数据集根目录
│   └── baby/                   # 示例调试数据集（baby）
│       ├── frame_feature/      # 空间视觉特征
│       ├── i3d_features.hdf5   # 时序 I3D 视频特征
│       └── text_feature/       # 文本查询特征
└── model_all/                  # 模型主体模块
    ├── engine/                 # 训练/推理流程控制
    │   └── StageManager.py     # 工具：训练阶段调度与管理
    ├── modeling/               # 核心模型定义
    │   ├── Movie.py            # 视频特征管理类
    │   └── main_model.py       # DSGAN 模型主体实现
    ├── data/                   # 数据加载与预处理模块
                                # 采用桥接模式设计：统一兼容多数据集与多模态数据
    └── subassembly/            # 模型子组件与基础模块
```

### 训练

```bash
python train1.py \
  --config-file configs/config_baby.yaml \
  --device cuda:7 \
  --tag train_test
```

### 推理

```bash
python test1.py \
  --config-file checkpoints/train_test/config.yml \
  --ckpt checkpoints/train_test/model_30e.pth \
  --device cuda:6
```

## 主要结果

我们在三个广泛使用的视频时序定位（TVG）基准数据集上，将 DSGAN 与代表性的先进方法进行了对比，结果汇总于下表。
总体而言，DSGAN 在三个基准上取得了领先性能。[UniSDNet*](https://github.com/xian-sh/UniSDNet) 的结果系采用其公开源代码复现得到。

![](./images/table2.png)

## 更多信息

### 致谢

本代码受 [UniSDNet](https://github.com/xian-sh/UniSDNet)、[ReLoCLNet](https://github.com/26hzhang/ReLoCLNet) 和 [OSGNet](https://github.com/Yisen-Feng/OSGNet) 启发。在此感谢原作者们的开源贡献。

### 联系作者

如果有任何问题，欢迎提交issue或者联系作者：胡战捷（ZhanJieHu@163.com）
