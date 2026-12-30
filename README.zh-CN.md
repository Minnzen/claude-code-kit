[English](./README.md) | [中文](./README.zh-CN.md)

<div align="center">

# claude-code-kit

**用 React 构建 AI Agent CLI 和开发者工具的终端 UI 组件库。**

[![npm version](https://img.shields.io/npm/v/@claude-code-kit/ui.svg?style=flat-square&color=DA7756)](https://www.npmjs.com/package/@claude-code-kit/ui)
[![npm downloads](https://img.shields.io/npm/dm/@claude-code-kit/ui.svg?style=flat-square)](https://www.npmjs.com/package/@claude-code-kit/ui)
[![license](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](./LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6.svg?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-22+-339933.svg?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19.2.x-61DAFB.svg?style=flat-square&logo=react&logoColor=black)](https://react.dev/)

<img src="./demo.gif" alt="claude-code-kit 终端运行演示" width="600" />

</div>

用 30 多个 React 终端组件搭建流式聊天界面、可搜索的消息历史或键盘选择菜单。可以接入自己的 Agent 引擎、选用本项目的无头 Agent，也可以完全不接模型，只做终端界面（TUI）。

[快速开始](#快速开始) · [组件参考](./docs/components.md) · [AI 接入指南](./docs/ai-guide.md) · [llms.txt](./llms.txt)

## 快速开始

### 仅使用 UI（终端组件）

先运行一个本地回显聊天界面，不需要 API Key、模型 SDK 或 `@claude-code-kit/agent`。在空目录中使用 Node.js 22+：

```bash
npm init -y
npm pkg set type=module
npm install --save-exact @claude-code-kit/ui@0.4.0 @claude-code-kit/ink-renderer@0.4.0 react@19.2.4 react-reconciler@0.33.0
npm install --save-dev --save-exact tsx@4.21.0
```

将下面的示例保存为 `app.tsx`：

```tsx
import { randomUUID } from "node:crypto";
import React, { useState } from "react";
import { render } from "@claude-code-kit/ink-renderer";
import { REPL, type Message } from "@claude-code-kit/ui";

function App() {
  const [messages, setMessages] = useState<Message[]>([]);

  function onSubmit(text: string) {
    setMessages((previous) => [
      ...previous,
      { id: randomUUID(), role: "user", content: text },
      { id: randomUUID(), role: "assistant", content: `Echo: ${text}` },
    ]);
  }

  return <REPL messages={messages} onSubmit={onSubmit} />;
}

await render(<App />);
```

在交互式终端中启动：

```bash
node --import tsx app.tsx
```

输入 `hello` 并按回车，应看到 `Echo: hello`。按 Ctrl+D 退出。

### 接入自己的 Agent

`REPL` 接收显示用的消息数组和 `onSubmit` 回调。把 `onSubmit` 中的回显换成对现有后端的调用：流式生成时用 `streamingContent` 显示已收到的部分，结束后把完整回复作为一条 assistant `Message` 加入 `messages`。模型调用和工具执行仍由你的后端负责。[接入指南](./docs/ai-guide.md)说明了流式输出、取消和权限处理。

两个公开项目展示了这种用法：

- [PiPilot CLI 0.9.2 的 npm 清单](https://registry.npmjs.org/@pipilot%2fcli/0.9.2) 将 UI、renderer 和 `anyclaude-sdk` 并列为依赖。
- [ak-coder 0.1.8 的清单](https://github.com/Algiras/ak-coder/blob/4224ce1d7039bb696232ea45cff61315dcc4fd0c/apps/cli/package.json) 将这两个包列为构建依赖；[CLI 入口](https://github.com/Algiras/ak-coder/blob/4224ce1d7039bb696232ea45cff61315dcc4fd0c/apps/cli/src/index.ts) 导入渲染器，同时使用自己的 `AgentCore`。

这两个清单中 UI 和 renderer 的版本范围都是 `^0.3.1`。新项目请使用上面快速开始中的 `0.4.0`。

### 使用内置 Agent

如果希望由工具包管理模型调用、工具和权限，可以选用无头 Agent。它不依赖 UI 或 React。在 ESM 项目中安装：

```bash
npm install --save-exact @claude-code-kit/agent@0.4.0 @claude-code-kit/tools@0.4.0 @anthropic-ai/sdk@0.82.0
```

先设置 `ANTHROPIC_API_KEY` 与账号可用的 `ANTHROPIC_MODEL`。下面的示例会调用真实模型，只接入只读工具：

```typescript
import { Agent, AnthropicProvider } from "@claude-code-kit/agent";
import { readTool, globTool, grepTool } from "@claude-code-kit/tools";

const agent = new Agent({
  provider: new AnthropicProvider({ apiKey: process.env.ANTHROPIC_API_KEY }),
  model: process.env.ANTHROPIC_MODEL!,
  tools: [readTool, globTool, grepTool],
});

const result = await agent.chat("src 目录下有哪些文件？");
console.log(result);
```

Provider 使用可选的 peer SDK：Anthropic 需要 `@anthropic-ai/sdk`，OpenAI 兼容接口需要 `openai`。`0.4.0` 的 `autoApproveReadOnly` 不会批准写操作。要允许写操作，必须通过明确的权限回调或允许名单授权。

要在交互式终端中使用这个 Agent，请装上快速开始中的 UI 依赖，将示例保存为 `.tsx` 文件，再把 `agent.chat` 和 `console.log` 两行替换为：

```tsx
import React from "react";
import { render } from "@claude-code-kit/ink-renderer";
import { AgentREPL } from "@claude-code-kit/ui";

await render(<AgentREPL agent={agent} placeholder="输入关于代码库的问题…" />);
```

## 包结构

| 包名 | npm 状态 | 描述 |
|------|---------|------|
| `@claude-code-kit/shared` | 0.4.0 已发布 | Yoga 布局引擎（纯 TS 移植版）、文字测量、ANSI 工具 |
| `@claude-code-kit/ink-renderer` | 0.4.0 已发布 | 终端渲染引擎 -- React reconciler、布局、差量输出、输入处理 |
| `@claude-code-kit/ui` | 0.4.0 已发布 | 30 多个 UI 组件、commands、keybindings，以及可选的 agent bridge UI |
| `@claude-code-kit/agent` | 0.4.0 已发布 | 无头 Agent 框架 -- providers、permissions、sessions、compaction、实验性 MCP |
| `@claude-code-kit/tools` | 0.4.0 已发布 | 10 个现成工具 + 高级工具工厂 |

## 组件

### 渲染原语 (`@claude-code-kit/ink-renderer`)

| 组件 | 描述 |
|------|------|
| `Box` | 带 padding、margin、边框的 Flexbox 容器 |
| `Text` | 支持颜色、加粗、暗色、下划线、删除线的样式文本 |
| `Spacer` | 填充剩余空间的弹性间距 |
| `ScrollBox` | 带 ref 控制的可滚动内容区域 |
| `Button` | 支持点击处理的可聚焦按钮 |
| `ErrorOverview` | 带堆栈跟踪的格式化错误显示 |

完整列表（Newline、Link、AlternateScreen、RawAnsi 等）见 [docs/components.md](./docs/components.md)。

### UI 组件 (`@claude-code-kit/ui`)

| 组件 | 描述 |
|------|------|
| `REPL` | 完整的读取-求值-打印循环，支持消息历史、流式输出、斜杠命令 |
| `AgentREPL` | 预接入 Agent 的 REPL，处理工具调用、权限确认、流式输出 |
| `Select` | 带键盘导航和描述的单选选择器 |
| `MultiSelect` | 支持切换和确认的多选选择器 |
| `PromptInput` | 带历史记录、多行输入和补全的文本输入框 |
| `MessageList` | 可滚动的消息列表（支持 user/assistant/system 角色） |
| `StreamingText` | 逐字符渐进式文本显示 |
| `Spinner` | 带动词轮播和计时的动画加载指示器 |
| `ProgressBar` | 支持自定义填充和颜色的可视化进度条 |
| `StatusLine` | 带弹性分段的底部状态栏 |
| `Divider` | 带可选标题和颜色的水平分隔线 |
| `Markdown` | 终端 Markdown 渲染（加粗、代码、列表、标题） |
| `WelcomeScreen` | 带提示和副标题的品牌化启动界面 |

### Hooks

| Hook | 描述 |
|------|------|
| `useInput` | 原始键盘输入处理 |
| `useApp` | 应用生命周期（退出、stdin） |
| `useKeybinding` | 声明式按键绑定注册 |
| `useTerminalSize` | 响应式终端尺寸 |
| `useAgent` | 连接 Agent 实例，处理流式输出和工具事件 |
| `useDoublePress` | 双击手势检测 |
| `useInterval` / `useAnimationTimer` | 定时更新 |
| `useTerminalTitle` | 设置终端窗口标题 |

## Agent

`@claude-code-kit/agent` 是一个无头 LLM Agent 框架，不依赖 React 或终端渲染器，可在脚本、服务器中单独运行，或接入任意 UI。

### Provider

| Provider | 后端 | 说明 |
|----------|------|------|
| `AnthropicProvider` | 账号可用的 Claude 模型 | 需要 `@anthropic-ai/sdk` |
| `OpenAIProvider` | OpenAI、DeepSeek、Groq、SiliconFlow、Ollama | 接受 `baseURL` 以使用本地模型 |
| `MockProvider` | 脚本化响应 | 测试和 demo 用途的一等公民 |

### 现成内置工具 (`@claude-code-kit/tools`)

| 工具 | 权限级别 | 描述 |
|------|---------|------|
| `readTool` | 自动批准 | 读取文件内容 |
| `globTool` | 自动批准 | 按 glob 模式查找文件 |
| `grepTool` | 自动批准 | 用正则搜索文件内容 |
| `bashTool` | 默认拒绝；显式授权后执行 | 执行 shell 命令 |
| `editTool` | 默认拒绝；显式授权后执行 | 编辑已有文件 |
| `writeTool` | 默认拒绝；显式授权后执行 | 写入新文件 |
| `webFetchTool` | 自动批准 | HTTP 获取，支持 HTML 转 Markdown、缓存与 HTTPS 升级 |
| `webSearchTool` | 自动批准 | Web 搜索，支持域名 allow/block |
| `enterWorktreeTool` | 默认拒绝；显式授权后执行 | 创建并进入 git worktree |
| `exitWorktreeTool` | 默认拒绝；显式授权后执行 | 清理并退出 git worktree |

这些工具都包含在 `builtinTools` 中，属于支持的默认工具集合。

### 高级工具工厂（仍在演进）

| 导出 | 产物 | 说明 |
|------|------|------|
| `createLspTool` | `LSP` | 基于调用方提供的 transport 做 LSP 查询 |
| `createSubagentTool` | `Agent` | 派生独立子 agent 处理隔离任务 |
| `createTaskTool` | `TaskCreate` / `TaskUpdate` / `TaskGet` / `TaskList` | 面向多步骤工作的内存任务编排工具集 |
| `notebookEditTool` | `NotebookEdit` | Jupyter notebook 单元增删改 |

### 权限

下面是两种不同的配置方式：

```typescript
import { createPermissionHandler } from "@claude-code-kit/agent";

// Read-only tools are approved; other tools are denied by default.
const readOnly = createPermissionHandler({ autoApproveReadOnly: true });

// 始终允许指定工具
const allowListed = createPermissionHandler({ alwaysAllow: ["Glob", "Grep", "Read"] });
```

## 示例

### `examples/agent-cli`

带认证、工具与权限对话框的迷你编程助手，是工具包的全栈 demo。

- 自动检测 API Key：Anthropic、OpenAI、DeepSeek、Groq、SiliconFlow、Ollama
- 没有可用凭据时，可在认证界面选择免 Key 的 mock 演示模式
- UI 继承已有权限策略：只读自动批准，缺少批准时询问；明确拒绝不会被对话框覆盖
- `AgentREPL` 处理全部 UI，包括流式输出、工具调用展示和权限对话框

从仓库根目录执行 `pnpm install && pnpm build` 后：

```bash
pnpm --filter agent-cli-example start
```

### `examples/hello-world`

交互式组件展示，演示 Select、MultiSelect、Spinner、ProgressBar、Markdown 等 UI 原语，不需要 Agent。

### `examples/alt-screen-dashboard`

终端备用缓冲区内的系统监控仪表盘，含轮询指标和实时图表。

## 特性

- **React 组件模型** -- 像构建 Web UI 一样构建终端 UI。组件、Hooks、状态、副作用。
- **Flexbox 布局** -- 纯 TypeScript Yoga 布局引擎，无需原生绑定。
- **差量渲染** -- 差量终端输出，只重写发生变化的区域。
- **丰富的组件库** -- REPL、Select、MultiSelect、PromptInput、Spinner、StreamingText、MessageList 等。
- **无头 Agent 框架** -- 基于 AsyncGenerator 的 Agent 循环，多 Provider 支持（Anthropic、OpenAI、Ollama），分级权限模型。
- **现成内置工具** -- `builtinTools` 提供 10 个可直接接入的工具：Bash、Read、Edit、Write、Glob、Grep、WebFetch、WebSearch、EnterWorktree、ExitWorktree。
- **高级工具工厂** -- 额外提供 MCP、LSP、subagent、task、notebook 等更高阶能力。
- **UI-Agent 桥接** -- `AgentREPL`、`useAgent`、`AgentProvider` 将 Agent 循环接入终端 UI。
- **命令框架** -- 定义并注册斜杠命令，内置模糊匹配。
- **流式优先** -- 专为实时数据设计：AI 响应、工具输出、日志追踪。

## 当前状态

- 五个 npm 包均已发布为 `0.4.0`。
- 2026-10-03 的本地 `pnpm release:check` 通过，包含 34 个文件、719 项测试。
- [远端 CI](https://github.com/Minnzen/claude-code-kit/actions/runs/37066911311) 的 Node 22.12、Node 24 和 Node 22.0 最低运行时检查全部通过。
- 从 npm 安装的独立消费者检查在 Node 22.0.0 与 24.13.0 通过，覆盖 ESM/CJS/TSX、无头 mock agent、挂载终端输入输出，以及不安装 Agent 的 UI-only 场景。
- 运行时要求为 Node.js 22+、React 19.2.x、react-reconciler 0.33.x；提供 ESM 与 CommonJS 入口。
- 仓库开发工具要求 Node.js 22.12+。真实 provider 和用户终端验收仍需单独进行。
- 维护中的标准示例有 3 个：`hello-world`、`agent-cli`、`alt-screen-dashboard`

详见 [API 契约](./EXPORTS.md)、[路线图](./docs/roadmap.md) 和 [迁移与发布流程](./RELEASE.md)。`0.4.0` 包含这里描述的安全修复、生命周期契约与历史视口 API。

## API 状态

### 支持的核心 API

- `@claude-code-kit/shared`、`@claude-code-kit/ink-renderer`、核心 `@claude-code-kit/ui` 组件
- Agent loop、Anthropic/OpenAI/Mock provider、permissions、sessions、compaction
- `builtinTools` 里的 10 个现成工具

### 仍在演进

- `MCPClient` 与 MCP 动态工具发现
- `createLspTool`、`createSubagentTool`、`createTaskTool`、`notebookEditTool`
- `builtinTools` 之外的高级编排 API 在 `0.x` 期间仍可能调整

## 开发

使用 Node.js 22.12+ 和仓库固定的 pnpm 版本。验证包含独立目录中的 tarball 安装与导入，和源码测试分开覆盖。

```bash
pnpm install
pnpm release:check
pnpm test
```

本项目使用 [Turborepo](https://turbo.build) 进行构建，使用 [pnpm workspaces](https://pnpm.io/workspaces) 管理包。

## 许可证

MIT

这是一个独立的社区项目，与 Anthropic 没有关联，也未获得 Anthropic 的背书。
