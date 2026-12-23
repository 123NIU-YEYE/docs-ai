---
title: 数字人
sidebar_position: 6
---

# 数字人

**面向场景**　产品讲解、展厅播报和课程制作需要人物出镜，但文稿一改就要重新拍摄。应用开发者也需要为语音内容配上会说话的人物形象。

**方案概述**　数字人（Avatar）用语音驱动人物口型。FeatherHuBERT 先从语音中提取特征，人物专属的 UNet 模型再逐帧生成嘴部画面，贴回人物原图后编码为视频。整个过程在 K3 本地完成。

**功能特性**

- 内置“函姐”和“进迭小哥”两个人物，各有配套的口型模型和 750 帧画面素材，下载后即可使用。
- 使用 SpacemiT EP 加速口型生成，使用硬件编码器输出视频。在 K3 Bianbu 上的渲染速度约为 29 FPS，高于输出视频的 25 FPS。
- 输入 16 kHz 单声道 WAV 语音，输出带声音的 MP4 或 PNG 图片序列，提供命令行、Python 和 C++ 接口。

**配套 Demo**

- [数字人使用指南](user_guide.md)
- [Avatar 组件源码](https://github.com/spacemit-com/model-zoo-avatar)
