# Temporal Visual and Text Query Features

This project is inspired by [UniSDNet](https://github.com/xian-sh/UniSDNet). We use the same I3D temporal visual features and text query features as UniSDNet.

Links for the temporal visual and text query features:
https://pan.baidu.com/s/1ktETHkIEliBEODfzCgl5vQ?pwd=5bwp
https://rochester.app.box.com/s/8znalh6y5e82oml2lr7to8s6ntab6mav/folder/137471786054

> **Remarks:**
> 1. The links were provided by [UniSDNet](https://github.com/xian-sh/UniSDNet). We thank the authors for their excellent open-source contributions.  
> 2. The authors provide both speech query features and text query features. In this work, we use the text query features, referred to as "query features".  
> 3. If any links have expired, please [contact us](../README.md#contact).

# Spatial Visual Features

## Download

Spatial feature download link:

[Hugging Face](https://huggingface.co/datasets/ZhanjieHu/StaticFeature/tree/main)

## Prepare by Yourself

If you want to prepare the spatial features yourself, follow these steps:

### Download Original Videos

#### ActivityNet
- [Hugging Face](https://huggingface.co/datasets/YimuWang/ActivityNet/tree/main)  
  Reference code: `./aNet_hf_video_download.py`

- [Zhihu Guide](https://zhuanlan.zhihu.com/p/470416987)

#### Charades
- [Official Website](https://prior.allenai.org/projects/charades)

#### TACoS
- [Official Website](https://www.mpi-inf.mpg.de/departments/computer-vision-and-machine-learning/research/vision-and-language/tacos-multi-level-corpus)

## Feature Extraction

The extraction method for spatial features is based on [OSGNet](https://github.com/Yisen-Feng/OSGNet/issues/4).

For details, please refer to: [StaticFeature](./StaticFeature/README.md)
