---
slug: /ai
sidebar_position: 2
---

<!--
 * Copyright 2022-2023 SPACEMIT. All rights reserved.
 * Use of this source code is governed by a BSD-style license
 * that can be found in the LICENSE file.
 * 
 * @Author: David(qiang.fu@spacemit.com)
 * @Date: 2026-03-17 11:27:55
 * @LastEditTime: 2026-05-23 15:44:24
 * @FilePath: \doc\docs-ai\zh\solutions\aicomputer_solution\index.md
 * @Description: 
-->

# AI Computer 解决方案汇总

AI Computer 基于进迭时空 K 系列 RISC-V AI CPU，面向在设备端运行智能体、分析音视频和处理私有资料的开发者。按任务选择下方[解决方案](solutions/index.md)，或直接查看[应用 Demo](demos/index.md)。

| 你想完成的任务 | 推荐方案 | 从哪里开始 |
| --- | --- | --- |
| 让智能体长期运行，控制工具和文件访问权限 | [Agent Harness](solutions/agent_harness/index.md) | [BiBit 快速上手](solutions/agent_harness/agentic/user_guide/quickstart.md) |
| 实时检测多路画面，或按描述查找录像片段 | [边缘视觉智能](solutions/edge_vision/index.md) | [多路视频分析](solutions/edge_vision/multi_stream_vision.md) · [见智](solutions/edge_vision/seewise.md) |
| 并行转写多路音频，或整理会议纪要 | [语音智能](solutions/speech/index.md) | [多路语音识别](solutions/speech/multi_stream_asr.md) · [与会](solutions/speech/yumeet.md) |
| 把扫描件转成可编辑文档，或针对私有资料提问 | [本地知识库](solutions/knowledge_base/index.md) | [File2MD](solutions/knowledge_base/file2md.md) · [知了](solutions/knowledge_base/zenow.md) |
| 在家庭或办公存储设备上检索照片、视频和文件 | [AI NAS](solutions/ai_nas/index.md) | [AI NAS 开发指南](solutions/ai_nas/ainas.md) |
| 为展厅或门店提供可对话的虚拟接待员 | [数字人](solutions/digital_human/index.md) | [数字人使用指南](solutions/digital_human/user_guide.md)（待补充） |

## 整体架构

![AI Computer 整体架构：K 系列芯片、AI Infra 软件栈、Agent Harness 与功能 SDK、场景解决方案](images/architecture.png)

| 层次 | 作用 |
| --- | --- |
| 场景解决方案与应用 | 将视觉、语音、知识检索等能力组合成应用，提供可运行的示例和使用手册。 |
| 智能体与 AI 软件栈 | [Bianbu Agentic](solutions/agent_harness/agentic/index.md) 管理智能体的任务、记忆和权限。[AI SDK](../../application_tools/ai-sdk.md) 提供应用接口，[AI Infra](../../application_tools/ai-infra/index.md) 封装底层推理能力。 |
| 芯片与系统 | K 系列 RISC-V AI CPU 和 Bianbu 等系统提供计算与设备支持。各示例的适用芯片和系统版本以对应指南为准。 |

## 应用 Demo

- [AI Agent 应用](demos/ai_agent/index.md)　使用云端模型运行 [Claude Code](demos/ai_agent/claude.md)、[OpenClaw](demos/ai_agent/openclaw.md)、[Hermes](demos/ai_agent/hermes.md) 或 [DeepSeek Harness](demos/ai_agent/ds_harness.md)。
- [其他应用 Demo](demos/other/index.md)　通过 [SpacemiT AI Lab](demos/other/ailab.md) 评估推理性能，或使用[点将（Agentforce）](demos/other/agentforce.md)管理数字员工。

## 目录层级

![AI Computer 文档目录：六类解决方案及配套示例、AI Agent 应用和其他应用 Demo](images/directory.svg)
