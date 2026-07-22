# Dual-Stream Graph Alignment Network with Progressive Training for Temporal Video Grounding

> Zhanjie Hu, Bolin Zhang, Jianhua Wang, Jianbo Zheng, Takahiro Komamizu, Ichiro Ide, Jiangbo Qian

<p align="center">
  <a href="./README.md"><img alt="README in English" src="https://img.shields.io/badge/English-DBEDFA"></a>
  <a href="./README_zh.md"><img alt="简体中文版自述文件" src="https://img.shields.io/badge/简体中文-DFE0E5"></a>
</p>


<summary><b>📕 Table of Contents</b></summary>

- [Task Definition](#task-definition)
- [Innovation](#innovation)
- [Data Preparation](./data_preparation/data_preparation_README.md)
- [Environment Setting](./environment/env_README.md)
- [Project Structure](#project-structure)
- [Main Results](#main-results)
- [More Information](#more-information)


## Task Definition

Temporal Video Grounding (TVG) also known as: Temporal sentence grounding in videos (TSGV), natural language video localization (NLVL), video moment retrieval (VMR).

The objective of **Temporal Video Grounding (TVG)** is to
localize the precise moment in an untrimmed video that
corresponds to given language queries.

![](./images/TVG_definition.png)

## Innovation

![the proposed DSGAN](./images/2_0326.png)

The figure above illustrates the proposed **Dual-Stream Graph Alignment Network (DSGAN)**. The model introduces three key ideas:

- **Temporal and spatial graph representations**:  
  DSGAN jointly models temporal and spatial visual features in two complementary graph streams. **Position-wise Nodes Alignment (PNA)** aligns corresponding nodes across the streams, reducing the semantic discrepancy between their heterogeneous representations.

- **Query-aware graph construction**:  
  **Adaptive Graph Modeling (AGM)** incorporates **Query-Clip Contrastive Learning (QCCL)** and adaptive edge selection. QCCL aligns clips with their corresponding queries, while adaptive edge selection strengthens query-relevant graph connections and suppresses noise.

- **Progressive Easy-to-Hard Training (PEHT) strategy**:  
  PEHT alternates the optimization of coarse-grained and fine-grained proposal branches across training epochs. It first emphasizes semantic localization and then progressively refines temporal boundaries, improving boundary accuracy and training stability.

The detailed mechanisms are described in the manuscript.

## Project Structure

```plaintext
MAIN_CODE/
├── test1.py                    # Inference entry, supports CLI configuration
├── train1.py                   # Training entry, supports CLI configuration
├── UTiLs/                      # General utilities and helper scripts
│     └─ CheckParameters/                    
│           └── PrintObj.py     # Utility: print detailed data structure info
├── dataset/                    # Annotation and label files for datasets
├── configs/                    # Configuration files for various datasets
│   └── config_baby.yaml        # Debug dataset template with comprehensive comments
├── good_testing/               # Auxiliary test scripts for the project
├── data/                       # Root directory for datasets and features
│   └── baby/                   # Example debug dataset (baby)
│       ├── frame_feature/      # Spatial visual features
│       ├── i3d_features.hdf5   # Temporal I3D video features
│       └── text_feature/       # Text query features
└── model_all/                  # Main model module
    ├── engine/                 # Training/inference flow control
    │   └── StageManager.py     # Utility: Training stage scheduler and manager
    ├── modeling/               # Core model definitions
    │   ├── Movie.py            # Video feature management class
    │   └── main_model.py       # DSGAN model main implementation
    ├── data/                   # Data loading and preprocessing
                                # Bridge design pattern: unifies access to multiple datasets and modalities
    └── subassembly/            # Model sub-components and basic modules
```

### Training

```bash
python train1.py \
  --config-file configs/config_baby.yaml \
  --device cuda:7 \
  --tag train_test
```

### Testing

```bash
python test1.py \
  --config-file checkpoints/train_test/config.yml \
  --ckpt checkpoints/train_test/model_30e.pth \
  --device cuda:6
```

## Main Results

We compare DSGAN with representative state-of-the-art methods on three widely used TVG benchmark datasets, as summarized in the following table.
Overall, DSGAN achieved leading performance across the three benchmarks.
The results of [UniSDNet*](https://github.com/xian-sh/UniSDNet) were reproduced using its publicly available source code.

![](./images/table2.png)

## More Information

### Acknowledgements

This code is inspired by [UniSDNet](https://github.com/xian-sh/UniSDNet), [ReLoCLNet](https://github.com/26hzhang/ReLoCLNet), and [OSGNet](https://github.com/Yisen-Feng/OSGNet). We thank the authors for their open-source contributions.

### Contact

If there are any questions, feel free to open an issue or contact the author: Zhanjie Hu (ZhanJieHu@163.com)
