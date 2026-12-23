---
sidebar_position: 1
---

<!--
 * Copyright 2022-2023 SPACEMIT. All rights reserved.
 * Use of this source code is governed by a BSD-style license
 * that can be found in the LICENSE file.
 *
 * @Author: David(qiang.fu@spacemit.com)
 * @Date: 2026-03-09 14:26:58
 * @LastEditTime: 2026-05-27 20:31:39
 * @FilePath: \doc\docs-ai\zh\solutions\aicomputer_solution\demos\ai_agent\claude.md
 * @Description:
-->

# Claude Code（云端算力）

**Claude Code** 是 Anthropic 开发的命令行编程助手，可用于生成代码、调试程序和重构项目。

## 平台支持情况

|      平台 & 系统       |       是否支持     |
|-----------------------|-----------------------|
| K1 Buildroot          | ❌ 不支持              |
| K1 OpenHarmony     | ❌ 不支持              |
| K1 Bianbu LXQt/GNOME    | ✅ 支持            |
| K3 Buildroot          | ❌ 不支持              |
| K3 OpenHarmony     | ❌ 不支持              |
| K3 Bianbu LXQt/GNOME  | ✅ 支持                |

## 1. 安装

### 1.1. 安装 npm

```shell
sudo apt install npm
```

### 1.2. 安装 Claude Code

```bash
sudo npm i -g @anthropic-ai/claude-code@2.1.112
```

如果网络受限，可以尝试加入镜像源

```bash
sudo npm i --registry=https://registry.npmmirror.com -g @anthropic-ai/claude-code@2.1.112
```

**注意：目前支持最高版本是2.1.112，不要安装高于这个的版本**

验证安装:

```bash
claude --version
```

输出版本号表示安装成功：
![Claude Code 版本信息](../../../static/claude-version.png)

**K1 用户**需安装 nvm，并使用以下命令切换到 Node.js 22。

```bash
wget -qO- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.3/install.sh | bash
source ~/.bashrc
NVM_NODEJS_ORG_MIRROR=https://archive.spacemit.com/nodejs/k1 nvm install 22
nvm use 22
```

## 2. 配置

### 2.1. 设置环境变量

将以下示例中的服务地址和认证令牌替换为服务商提供的值，再将环境变量写入 `~/.bashrc`。

```bash
cat >> ~/.bashrc << 'EOF'
export ANTHROPIC_BASE_URL="供应商URL"
export ANTHROPIC_AUTH_TOKEN="生成的API_KEY"
EOF
source ~/.bashrc
```

### 2.2. 配置 API Key 自动批准

```bash
(cat ~/.claude.json 2>/dev/null || echo 'null') | jq --arg key "${ANTHROPIC_API_KEY: -20}" '(. // {}) | .customApiKeyResponses.approved |= ([.[]?, $key] | unique)' > ~/.claude.json.tmp && mv ~/.claude.json.tmp ~/.claude.json
```

## 3. 使用

启动 Claude Code 交互式会话:

```shell
claude
```

启动界面如下:
![Claude Code 交互式会话](../../../static/claude-use.png)

输入 `Hello`，确认 Claude Code 能够回复。
![Claude Code 回复测试消息](../../../static/claude-hello.png)

输入 `/model` 切换模型。
![使用 /model 选择模型](../../../static/claude-model.png)


在交互式会话中，可以执行以下操作。

- 询问编程问题
- 请求代码生成和优化
- 进行代码调试和重构
- 获取技术建议和最佳实践

输入 `/exit` 退出会话。

## 4. 示例：生成并运行图像分类程序

1. 输入提示词“请编写一个图像分类程序，下载 ResNet-50 模型，使用 ONNX Runtime 推理并显示分类结果。”

   ![提交图像分类任务](../../../static/claude-demo1.png)

2. 查看 Claude Code 生成的程序和操作步骤。

   ![查看生成的程序和运行步骤](../../../static/claude-demo2.png)

3. 输入 `run it` 运行程序。本例中首次运行出现错误，Claude Code 根据报错信息修改了代码。

   ![查看运行错误及修复过程](../../../static/claude-demo3.png)

4. 检查修复后的运行结果。

   ![修复后重新运行分类程序](../../../static/claude-demo4.png)

5. 在终端中手动执行程序，确认能输出分类结果。

   ![在终端中验证分类结果](../../../static/claude-demo5.png)

## 5. 可选：连接端侧模型服务

### 5.1. 设置环境变量

```bash
cat >> ~/.bashrc << 'EOF'
export ANTHROPIC_BASE_URL="http://localhost:8080"
export ANTHROPIC_AUTH_TOKEN="llama"
EOF
source ~/.bashrc
```

### 5.2. 配置 API Key 自动批准

```bash
(cat ~/.claude.json 2>/dev/null || echo 'null') | jq --arg key "${ANTHROPIC_API_KEY: -20}" '(. // {}) | .customApiKeyResponses.approved |= ([.[]?, $key] | unique)' > ~/.claude.json.tmp && mv ~/.claude.json.tmp ~/.claude.json
```
### 5.3. 启动 `llama-server`

```bash
llama-server -m Qwen2.5-0.5B-Instruct-Q4_0.gguf -t 8 --host 127.0.0.1 --port 8080 --ctx-size 153600 --n-gpu-layers 0 --batch-size 512 --metrics --no-mmap
```

本例中，首次请求的输入超过 17,000 个 token，15,360 的上下文长度不足。示例将 `--ctx-size` 设为 `153600`，请根据模型和设备内存调整。

### 5.4. 运行 Claude Code

保持模型服务运行，在另一个已配置环境变量的终端中启动 Claude Code，然后输入 `Hello`。

```bash
claude --model qwen2.5:0.5b
```

![使用端侧模型启动 Claude Code](../../../static/claude-llama1.png)

首次请求需要预处理超过 17,000 个 token，因此等待时间较长。

![首次请求的输入处理统计](../../../static/claude-llama2.png)

本例中，后续代码生成请求的耗时有所缩短。请运行测试以确认生成的代码符合预期。
![端侧模型生成代码的示例](../../../static/claude-llama3.png)
