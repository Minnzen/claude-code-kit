# Use claude-code-kit in your app (0.4.0)

Start with the smallest integration that fits your task. These examples use **published npm packages** in a new directory, not `workspace:*` dependencies. No API key, provider SDK, model call or repository checkout is needed.

| What you are building | Start here |
| --- | --- |
| A terminal chat UI for **your own** agent | [`REPL` + the renderer](#1-build-a-streaming-chat-cli-with-your-own-engine). Your engine owns the conversation and policy. |
| A CLI using the kit’s agent, tool events and permission dialog | [`AgentREPL` + `Agent`](#2-show-a-tool-call-and-ask-for-permission). The optional bridge manages display state. |
| A headless script or existing backend | [`Agent` alone](#3-run-headless-without-react). No React or renderer. |

**Compatibility:** Node.js ≥22.0 for consumers (≥22.12 for developing this repository). For UI, pair React 19.2.x with `react-reconciler` 0.33.x. Pin the kit packages together at `0.4.0`. Use package-root exports, not `src/`, `dist/` or undocumented subpaths. For an existing app, check its peer versions before installing; don’t force an incompatible React version.

## 1. Build a streaming chat CLI with your own engine

In a new, empty directory:

```sh
npm init -y
npm pkg set type=module
npm install --save-exact @claude-code-kit/ui@0.4.0 @claude-code-kit/ink-renderer@0.4.0 react@19.2.4 react-reconciler@0.33.0
npm install --save-dev --save-exact tsx@4.21.0
```

Save this as **`chat.tsx`**. The simulated engine is deliberately local: it yields three text deltas so you can see streaming and test cancellation before connecting a model.

```tsx
import React, { useEffect, useRef, useState } from 'react'
import { randomUUID } from 'node:crypto'
import { setTimeout as delay } from 'node:timers/promises'
import { render } from '@claude-code-kit/ink-renderer'
import { REPL, type Message } from '@claude-code-kit/ui'

// Swap only this function for an adapter to your engine. Yield text deltas.
async function* streamReply(prompt: string, signal: AbortSignal) {
  for (const delta of ['You ', 'said: ', prompt]) {
    await delay(450, undefined, { signal })
    yield delta
  }
}

function Chat() {
  const [messages, setMessages] = useState<Message[]>([])
  const [draft, setDraft] = useState('')
  const [busy, setBusy] = useState(false)
  const active = useRef<AbortController | null>(null)

  useEffect(() => () => {
    active.current?.abort()
    active.current = null
  }, [])

  function append(role: 'user' | 'assistant', content: string) {
    const message: Message = { id: randomUUID(), role, content }
    setMessages(previous => [...previous, message])
  }

  async function submit(prompt: string) {
    if (active.current) return
    const run = new AbortController()
    active.current = run
    append('user', prompt)
    setBusy(true)
    let answer = ''
    try {
      for await (const delta of streamReply(prompt, run.signal)) {
        if (run.signal.aborted) break
        answer += delta
        setDraft(answer)
      }
      if (!run.signal.aborted) append('assistant', answer)
    } catch (error) {
      if (!run.signal.aborted) throw error
    } finally {
      if (active.current === run) {
        active.current = null
        setDraft('')
        setBusy(false)
      }
    }
  }

  return <REPL messages={messages} streamingContent={draft} isLoading={busy}
    onSubmit={submit} onCancel={() => active.current?.abort()}
    placeholder="Type a message and press Enter" />
}

await render(<Chat />)
```

Run **`node --import tsx chat.tsx`** in an interactive terminal. Submit `hello`: the assistant streams `You said: hello`. Submit again and press Ctrl+C during the stream: it discards the partial reply and accepts another message. Ctrl+D exits when idle.

**Connect an existing agent:** replace `streamReply` with an async generator that yields your engine’s text *deltas* and passes the `AbortSignal` to its underlying request. If your engine emits snapshots, convert them to deltas or replace the accumulator; appending snapshots repeats text. Keep the draft in `streamingContent`, commit exactly once to `messages`, and keep cancellation connected to the actual work. `REPL` draws the UI; it does not call a provider.

To display your engine’s tools, map each call ID to a UI message with a `tool_use` content block (`toolName`, string `input`, `status: 'running'`). On the **matching ID**, update that block with `result` and `status: 'success' | 'error'`. Displaying a block does not run or approve a tool. For your own approval flow, use `REPL.permissionRequest` and enforce the decision in your engine **before** executing. See [REPL props and message types](./components.md#repl).

## 2. Show a tool call and ask for permission

Use this route if you want the kit’s **optional** agent bridge, not just its UI. Start from the UI setup above and add:

```sh
npm install --save-exact @claude-code-kit/agent@0.4.0 zod@4.3.6
```

Save as **`tool-demo.tsx`**. One scripted turn requests a tool that changes only an in-memory counter. It doesn’t touch files, run a shell or contact a provider.

```tsx
import React from 'react'
import { z } from 'zod'
import { Agent, MockProvider } from '@claude-code-kit/agent'
import { render } from '@claude-code-kit/ink-renderer'
import { AgentREPL } from '@claude-code-kit/ui'

let count = 0
const agent = new Agent({
  model: 'local-demo',
  provider: new MockProvider([
    [
      { type: 'tool_use_start', toolCall: { id: 'counter-1', name: 'IncrementCounter' } },
      { type: 'tool_use_delta', text: '{}' },
      { type: 'tool_use_end' },
      { type: 'done' },
    ],
    [{ type: 'text', text: 'Check the tool result above.' }, { type: 'done' }],
  ]),
  tools: [{
    name: 'IncrementCounter',
    description: 'Increment a counter in this process only.',
    inputSchema: z.object({}),
    isReadOnly: false,
    execute: async () => ({ content: 'Counter: ' + (++count) }),
  }],
})

await render(<AgentREPL agent={agent} placeholder="Press Enter after typing test" />)
```

Run **`node --import tsx tool-demo.tsx`**. Type `test` and press Enter. Press `y` to allow this invocation: the tool result is `Counter: 1`. Restart and press `n` instead: the tool result is a denial. The final model sentence is scripted, not proof of success; inspect the tool result. Restart the example for another turn, since this mock consumes its response queue.

`Agent` defaults to allowing safe, declared read-only tools, not all tools. The bridge can prompt for a missing approval (`decision: 'deny', approvalRequired: true`); an explicit policy denial stays denied. “Always allow” is keyed by tool name for this mounted bridge/agent, not permanent authorization. For a real app, register only necessary tools; do not replace policy with blanket approval just to make a demo work. See [permissions](../packages/agent/README.md#permissions).

## 3. Run headless without React

From a separate empty directory, run `npm init -y` and `npm install --save-exact @claude-code-kit/agent@0.4.0`. Save as **`headless.mjs`**:

```js
import { Agent, MockProvider } from '@claude-code-kit/agent'

const agent = new Agent({
  model: 'local-demo',
  provider: new MockProvider([[{ type: 'text', text: 'OK' }, { type: 'done' }]]),
})
console.log(await agent.chat('Hello'))
```

Run **`node headless.mjs`**; it prints `OK`. Use `agent.chat()` for a final string or iterate `agent.run()` for events such as `text`, `tool_call`, `tool_result`, `error`, `done`. Do not treat `error` as success. An agent supports one active run: consume/close the iterator and await `agent.cancel()` before changing its configuration or starting replacement work. When replacing `MockProvider`, install only the chosen provider’s optional SDK and get the model ID from the target account. See [provider examples](../packages/agent/README.md#providers).

## Check generated code

- Import UI’s display `Message` from `@claude-code-kit/ui` and protocol `Message` from `@claude-code-kit/agent` only where needed. They are not interchangeable. `render` belongs to the renderer; `useTheme` belongs to UI.
- `REPL` works without `@claude-code-kit/agent`. `AgentREPL` and `useAgent` need that optional peer and a kit `Agent`; do not cast an unrelated engine to `Agent`.
- Check identifiers against the [public API contract](../EXPORTS.md) and [component reference](./components.md). The bridge, MCP and higher-level tool factories are evolving in `0.x`; do not invent APIs such as a `MessageBus` or assume drop-in compatibility with Ink or an unrelated agent SDK.
- Test in a fresh directory using the pinned public packages. Start without a key, submit a message, cancel a stream, submit again, then exercise both the allow and deny paths for any tools you add.
