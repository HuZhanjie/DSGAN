# 时序视觉特征和文本查询特征

本代码受 [UniSDNet](https://github.com/xian-sh/UniSDNet) 的启发。我们沿用了 UniSDNet 所使用的 I3D 时序视觉特征与文本查询特征。
时序视觉特征和文本查询特征链接：
https://pan.baidu.com/s/1ktETHkIEliBEODfzCgl5vQ?pwd=5bwp
https://rochester.app.box.com/s/8znalh6y5e82oml2lr7to8s6ntab6mav/folder/137471786054

> **注意:**
> 1. 此处仅提供 [UniSDNet](https://github.com/xian-sh/UniSDNet) 已公开的链接，在此感谢原作者们的开源贡献。  
> 2. 原作者提供了文本查询特征和音频查询特征，本项目只使用文本查询特征。  
> 3. 如果链接失效，可以[联系本项目作者](../README_zh.md#联系作者)。

# 空间视觉特征

## 下载

空间视觉特征链接：

[Hugging Face](https://huggingface.co/datasets/ZhanjieHu/StaticFeature/tree/main)

## 自己制备：

如果你想自行制备空间视觉特征，可以按照以下步骤进行：

### 原视频下载

#### ActivityNet

[huggingface](https://huggingface.co/datasets/YimuWang/ActivityNet/tree/main)

可参考代码：./aNet_hf_video_download.py

[知乎](https://zhuanlan.zhihu.com/p/470416987)

#### Charades
[官网链接](https://prior.allenai.org/projects/charades)

#### TACoS
[官网链接](https://www.mpi-inf.mpg.de/departments/computer-vision-and-machine-learning/research/vision-and-language/tacos-multi-level-corpus)


## 特征提取

空间视觉特征的提取方法参考了 [OSGNet](https://github.com/Yisen-Feng/OSGNet/issues/4)。

详细步骤请看：[StaticFeature](./StaticFeature/README.md)
