<!--
 * Copyright 2022-2023 SPACEMIT. All rights reserved.
 * Use of this source code is governed by a BSD-style license
 * that can be found in the LICENSE file.
 * 
 * @Author: David(qiang.fu@spacemit.com)
 * @Date: 2026-05-13 09:46:09
 * @LastEditTime: 2026-12-18 15:11:56
 * @FilePath: \doc\docs-ai\zh\application_tools\index.md
 * @Description: 
-->
sidebar_position: 1

# AI Infra

以下为 2026 年 12 月 15 日 AI Infra 发布包的代表性性能数据，测试环境为 Bianbu 4.0.9。LLAMA 数据来自 K3 测试，SpacemiT EP 数据来自 K3 Com260（4 线程）和 K3 Pico-ITX（8 线程）。

## 性能数据

12 月 15 日合并看板覆盖 23 个主模型条目；配套详细报告包含 64 个 LLAMA 模型结果，以及 4 线程和 8 线程各 121 个 EP 模型结果。LLAMA 报告 gate、EP 性能门、精度门和任务精度门均通过。EP 报告中的单模型结果仍可能标注已知差异或预期失败，具体状态见完整报告。

下表列出合并看板中的全部 23 个主模型条目。耗时单位以列标题为准；不同模型的量化、输入和任务不同，耗时不宜直接横向比较。`*` 表示报告中只有相关型号或输入的记录，不能视为表中目标配置的直接结果；`—` 表示本期没有有效的匹配耗时。

| 类型 | 模型 | 量化与输入 | LLAMA（s） | EP 4 线程（ms） | EP 8 线程（ms） | 覆盖说明 |
| --- | --- | --- | ---: | ---: | ---: | --- |
| VLM | Qwen3.6-35B-A3B | Q4_0 · 768×768 | 13.612 | — | — | — |
| VLM | Qwen3.5-2B | Q4_1 · 768×768 | 8.059 | — | — | — |
| VLM | Qwen3.5-0.8B | Q4_1 · 768×768 | 4.010 | — | — | — |
| VLM | Gemma4-E2B | IT-Q4_0 · 224×224 | 8.049 | — | — | — |
| LLM | MiniCPM5-1B | Q4_0 | 17.047 | — | — | — |
| LLM | MiniCPM5-2B | Q4_0 | 37.167 | — | — | — |
| LLM | LFM2.5-2.6B | Q4_0 | 39.948 | — | — | — |
| LLM | LFM2.5-230M | Q4_0 | 4.990 | — | — | — |
| LLM | Spark-X2.6-4B | Q4_0 | 70.945 | — | — | — |
| ASR | Qwen3-ASR-0.6B | Q8_0 | 0.508 | — | — | — |
| ASR | Qwen3-ASR-1.7B | Q8_0 | 1.087 | — | — | — |
| ASR | SparkAudio 1.0 | — | — | — | — | 本期无直接匹配记录 |
| 决策模型 | Laya multilingual v1 | EP 模型 | — | 297.746 | 259.190 | — |
| 文档解析（ONNX） | PP-OCR-v6-medium | medium | — | 65.496* / 16.228* / 33.561* / 4.359* | 44.542* / 12.068* / 25.873* / 3.054* | 仅有 small/tiny 检测和识别记录；small_rec 精度为预期失败 |
| 文档解析（ONNX） | MinerU 4.0 | PDF-Extract-Kit-onnx-1.tar.gz | — | — | — | 本期无直接匹配记录 |
| Embedding | Qwen3-Embedding-0.6B | Q4_0 / Q8_0 | 0.312 / 0.294 | — | — | — |
| Rerank | Qwen3-Reranker-0.6B-Q4_0 | Q4_0 | 0.310 | — | — | — |
| 机器感知 | LAS2-M | INT8 · 640×640 · 30 FPS | — | 38.423* | 24.300* | 相关记录输入为 288×384 |
| 机器感知 | YOLO11n + ByteTrack | INT8 · 640×640 · 30 FPS | — | 15.646* | 11.135* | 仅含 YOLO11n 检测，不含 ByteTrack；有已知精度差异 |
| 定位建图 | SuperPoint | FP16 · 384×768 · 2 张/周期 | — | 553.727* / 35.337* | 364.583* / 25.673* | 相关记录输入为 512×512、top512 |
| 定位建图 | LightGlue-SuperPoint | FP16 · 1024 点/图 · 9 层 | — | — | — | depth1/depth9 相关用例预期失败，无有效耗时 |
| 运动控制 | policy_3052.onnx / HoloMotion v1.4.1 | FP32 · 50 Hz（二选一） | — | — | — | 本期无直接匹配记录 |
| VLA | GROOT 1.7 FP4 / π0.5 INT8 | 3×224×224 · >10 Hz · 100 ms（二选一） | — | — | — | 本期无直接匹配记录 |

PP-OCR 行的 EP 耗时顺序为 small 检测、small 识别、tiny 检测、tiny 识别；SuperPoint 行的两个值分别对应 FP32 和 `.q` 变体。相关记录只供参考，不代表目标型号或完整工作流的性能。

完整测试明细见 [AI Infra 2026-12-15 发布包](https://archive.spacemit.com/spacemit-ai/ai-infra/ai-infra-20261215.tar.gz) 中的合并性能看板及 LLAMA、EP 详细报告。

