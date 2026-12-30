[English](./README.md) | [中文](./README.zh-CN.md)

<div align="center">

# claude-code-kit

**A React terminal UI toolkit for AI agent CLIs and developer tools.**

[![npm version](https://img.shields.io/npm/v/@claude-code-kit/ui.svg?style=flat-square&color=DA7756)](https://www.npmjs.com/package/@claude-code-kit/ui)
[![npm downloads](https://img.shields.io/npm/dm/@claude-code-kit/ui.svg?style=flat-square)](https://www.npmjs.com/package/@claude-code-kit/ui)
[![license](https://img.shields.io/badge/license-MIT-blue.svg?style=flat-square)](./LICENSE)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6.svg?style=flat-square&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Node.js](https://img.shields.io/badge/Node.js-22+-339933.svg?style=flat-square&logo=node.js&logoColor=white)](https://nodejs.org/)
[![React](https://img.shields.io/badge/React-19.2.x-61DAFB.svg?style=flat-square&logo=react&logoColor=black)](https://react.dev/)

<img src="./demo.gif" alt="claude-code-kit running in a terminal" width="600" />

</div>

Build streaming chat, a searchable message history, or keyboard-driven pickers with 30+ React terminal components. Keep your own agent engine, use the toolkit's optional headless Agent, or build a TUI with no model at all.

[Quick start](#quick-start) · [Component reference](./docs/components.md) · [AI integration guide](./docs/ai-guide.md) · [llms.txt](./llms.txt)

## Quick Start

### UI only

Run a local echo chat with no API key, provider SDK, or `@claude-code-kit/agent`. In a new directory with Node.js 22+:

```bash
npm init -y
npm pkg set type=module
npm install --save-exact @claude-code-kit/ui@0.4.0 @claude-code-kit/ink-renderer@0.4.0 react@19.2.4 react-reconciler@0.33.0
npm install --save-dev --save-exact tsx@4.21.0
```

Save this as `app.tsx`:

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

Start it in an interactive terminal:

```bash
node --import tsx app.tsx
```

Type `hello` and press Enter to see `Echo: hello`. Press Ctrl+D to exit.

### Bring your own agent

`REPL` takes display messages and an `onSubmit` callback. Replace the echo in `onSubmit` with a call to your existing backend. While it streams, pass the partial reply in `streamingContent`; when complete, append an assistant `Message` to `messages`. Your backend still owns model calls and tool execution. See the [integration guide](./docs/ai-guide.md) for streaming, cancellation, and permission handling.

Two public integrations illustrate the split:

- [PiPilot CLI 0.9.2 (npm manifest)](https://registry.npmjs.org/@pipilot%2fcli/0.9.2) declares the UI and renderer alongside `anyclaude-sdk`.
- [ak-coder 0.1.8 (manifest)](https://github.com/Algiras/ak-coder/blob/4224ce1d7039bb696232ea45cff61315dcc4fd0c/apps/cli/package.json) lists the same packages as build dependencies; its [CLI entry point](https://github.com/Algiras/ak-coder/blob/4224ce1d7039bb696232ea45cff61315dcc4fd0c/apps/cli/src/index.ts) imports the renderer and its own `AgentCore`.

Both manifests target `^0.3.1` of the UI and renderer. For a new project, use the `0.4.0` versions in the quick start.

### Agent

Use the optional headless Agent if you want the kit to manage model calls, tools and permissions. It runs without the UI or React. From an ESM project:

```bash
npm install --save-exact @claude-code-kit/agent@0.4.0 @claude-code-kit/tools@0.4.0 @anthropic-ai/sdk@0.82.0
```

With `ANTHROPIC_API_KEY` and an account-supported `ANTHROPIC_MODEL` set, this example runs a live model call with read-only tools:

```typescript
import { Agent, AnthropicProvider } from "@claude-code-kit/agent";
import { readTool, globTool, grepTool } from "@claude-code-kit/tools";

const agent = new Agent({
  provider: new AnthropicProvider({ apiKey: process.env.ANTHROPIC_API_KEY }),
  model: process.env.ANTHROPIC_MODEL!,
  tools: [readTool, globTool, grepTool],
});

const result = await agent.chat("What files are in src/?");
console.log(result);
```

Providers use optional peer SDKs: install `@anthropic-ai/sdk` for Anthropic or `openai` for OpenAI-compatible APIs. In `0.4.0`, writes require an explicit permission callback or allow list; `autoApproveReadOnly` alone denies them.

To use that Agent in an interactive terminal instead, add the UI dependencies from the quick start and save the example as a `.tsx` file, and replace the `agent.chat` and `console.log` lines with:

```tsx
import React from "react";
import { render } from "@claude-code-kit/ink-renderer";
import { AgentREPL } from "@claude-code-kit/ui";

await render(<AgentREPL agent={agent} placeholder="Ask me about your codebase..." />);
```

## Packages

| Package | Description |
|---------|-------------|
| [`@claude-code-kit/shared`](./packages/shared) | Yoga layout engine (pure TS), text measurement, ANSI utilities |
| [`@claude-code-kit/ink-renderer`](./packages/ink-renderer) | Terminal rendering engine -- React reconciler, layout, diffed output |
| [`@claude-code-kit/ui`](./packages/ui) | 30+ components plus commands, keybindings, and optional agent bridge UI |
| [`@claude-code-kit/agent`](./packages/agent) | Headless agent -- providers, permissions, sessions, compaction, experimental MCP |
| [`@claude-code-kit/tools`](./packages/tools) | 10 ready-to-use built-ins plus advanced tool factories |

## Ready-to-use built-ins

| Tool | Type | Description |
|------|------|-------------|
| Bash | write | Shell execution with timeout and opt-in background operation |
| Read | read | File reading with line limits, PDF pages, image base64 |
| Edit | write | String replacement with `replace_all` for global edits |
| Write | write | Create or overwrite files |
| Glob | read | File pattern matching, sorted by modification time |
| Grep | read | Regex search with context, head_limit, multiline, type filter |
| WebFetch | read | HTTP fetch with HTML-to-Markdown, HTTPS upgrade, caching |
| WebSearch | read | DuckDuckGo search with domain allow/block lists |
| EnterWorktree | write | Create and enter a git worktree |
| ExitWorktree | write | Clean up and exit a git worktree |

These are the tools included in `builtinTools` and form the supported default tool surface.

## Advanced tool factories

| Export | Output | Status | Description |
|--------|--------|--------|-------------|
| `createLspTool` | `LSP` tool | Experimental | Language Server Protocol queries against a caller-provided transport |
| `createSubagentTool` | `Agent` tool | Experimental | Delegates isolated work to a child agent with timeout and abort propagation |
| `createTaskTool` | `TaskCreate` / `TaskUpdate` / `TaskGet` / `TaskList` | Experimental | In-memory task orchestration toolset for multi-step work |
| `notebookEditTool` | `NotebookEdit` tool | Experimental | Jupyter notebook cell insert/replace/delete |

## Examples

| Example | Description |
|---------|-------------|
| [`agent-cli`](./examples/agent-cli) | Mini coding assistant with auth, tools, and permission prompts |
| [`hello-world`](./examples/hello-world) | Interactive component showcase (Select, Spinner, Markdown, etc.) |
| [`alt-screen-dashboard`](./examples/alt-screen-dashboard) | System monitoring dashboard in alternate screen buffer |

From a checkout of this repository, after `pnpm install && pnpm build`:

```bash
pnpm --filter agent-cli-example start
```

## Feature highlights

- **10 ready-to-use built-in tools** for file, shell, web, and worktree workflows
- **Advanced tool factories** for MCP-backed integrations, LSP, subagents, tasks, and notebooks
- **MCP client** for dynamic tool discovery from compatible MCP servers (stdio + HTTP)
- **Parallel tool execution** -- read-only tools run concurrently
- **React component model** with Flexbox layout via a pure-TS Yoga engine
- **Provider-agnostic** -- Anthropic, OpenAI, Ollama, DeepSeek, Groq, or any OpenAI-compatible `baseURL`
- **Regression coverage** for rendering, input, providers, tools, permissions, sessions, and compaction

## Current status

- All five npm packages are published as `0.4.0`.
- Release validation on 2026-10-03: `pnpm release:check` passed, including 719 tests across 34 files.
- [Remote CI](https://github.com/Minnzen/claude-code-kit/actions/runs/37066911311) passed on Node 22.12 and 24, including the Node 22.0 packed-runtime job.
- Fresh npm-registry consumer checks passed on Node 22.0.0 and 24.13.0 for ESM/CJS/TSX, a headless mock-agent run, and mounted terminal input/output fixtures, including UI-only installation without Agent.
- Runtime baseline: Node.js 22+, React 19.2.x, and react-reconciler 0.33.x. Both ESM and CommonJS entry points are provided.
- Repository development requires Node.js 22.12+ for build/test tooling. Live provider and real user-terminal acceptance remain separate.
- 3 maintained examples: `hello-world`, `agent-cli`, `alt-screen-dashboard`

See [the API contract](./EXPORTS.md), [roadmap](./docs/roadmap.md), and [migration and release procedure](./RELEASE.md). Version `0.4.0` includes the security fixes, lifecycle contracts, and history APIs described here.

## API status

### Supported core surface

- `@claude-code-kit/shared`, `@claude-code-kit/ink-renderer`, and the core `@claude-code-kit/ui` component set
- Agent loop, Anthropic/OpenAI/Mock providers, permissions, sessions, and compaction
- `builtinTools`: `Bash`, `Read`, `Edit`, `Write`, `Glob`, `Grep`, `WebFetch`, `WebSearch`, `EnterWorktree`, `ExitWorktree`

### Experimental / evolving

- `MCPClient` and MCP-backed tool discovery
- Higher-level tool factories: `createLspTool`, `createSubagentTool`, `createTaskTool`, `notebookEditTool`
- APIs outside `builtinTools` may still change during `0.x`

## Development

Use Node.js 22.12+ and the pinned pnpm version. Validation includes isolated tarball installation and imports, in addition to source tests.

```bash
pnpm install && pnpm release:check
```

## License

MIT

This is an independent community project. It is not affiliated with or endorsed by Anthropic.
