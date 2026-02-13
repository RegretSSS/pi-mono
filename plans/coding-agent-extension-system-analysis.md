# packages/coding-agent 扩展系统分析报告

## 概述

packages/coding-agent 的扩展系统是一个功能完备的插件架构，允许开发者通过 TypeScript 模块扩展 pi 的核心功能。该系统支持工具注册、命令注册、事件订阅、UI 扩展等多种扩展能力。

---

## 1. 扩展系统架构

### 1.1 核心组件

扩展系统由以下核心组件构成：

```mermaid
graph TB
    subgraph 加载层
        RL[ResourceLoader<br/>资源加载器]
        EL[Extension Loader<br/>扩展加载器]
        PM[PackageManager<br/>包管理器]
    end
    
    subgraph 运行层
        ER[ExtensionRunner<br/>扩展运行器]
        RT[ExtensionRuntime<br/>运行时状态]
        EB[EventBus<br/>事件总线]
    end
    
    subgraph API层
        API[ExtensionAPI<br/>扩展API]
        CTX[ExtensionContext<br/>上下文]
        UI[ExtensionUIContext<br/>UI上下文]
    end
    
    RL --> EL
    PM --> RL
    EL --> ER
    ER --> RT
    ER --> EB
    API --> CTX
    CTX --> UI
    ER --> CTX
```

### 1.2 扩展生命周期

```mermaid
sequenceDiagram
    participant Main as 主程序
    participant RL as ResourceLoader
    participant EL as ExtensionLoader
    participant ER as ExtensionRunner
    participant Ext as Extension
    
    Main->>RL: 加载配置和发现扩展路径
    RL->>EL: 传递扩展路径列表
    EL->>EL: 使用 jiti 加载 TypeScript 模块
    EL->>Ext: 调用工厂函数 pi => void
    Ext->>EL: 注册工具/命令/事件处理器
    EL->>ER: 返回加载的扩展
    Main->>ER: bindCore - 绑定核心操作
    Main->>ER: bindCommandContext - 绑定命令上下文
    Main->>ER: setUIContext - 设置UI上下文
    ER->>Ext: 触发 session_start 事件
```

### 1.3 扩展加载机制

扩展加载流程定义在 [`loader.ts`](../packages/coding-agent/src/core/extensions/loader.ts) 中：

#### 1.3.1 扩展发现

扩展从以下位置自动发现：

| 位置 | 作用域 |
|------|--------|
| `~/.pi/agent/extensions/*.ts` | 全局（所有项目） |
| `~/.pi/agent/extensions/*/index.ts` | 全局（子目录） |
| `.pi/extensions/*.ts` | 项目本地 |
| `.pi/extensions/*/index.ts` | 项目本地（子目录） |

#### 1.3.2 加载过程

```typescript
// loader.ts 核心加载逻辑
async function loadExtension(extensionPath, cwd, eventBus, runtime) {
    // 1. 使用 jiti 加载 TypeScript 模块
    const factory = await loadExtensionModule(resolvedPath);
    
    // 2. 创建扩展对象
    const extension = createExtension(extensionPath, resolvedPath);
    
    // 3. 创建 ExtensionAPI
    const api = createExtensionAPI(extension, runtime, cwd, eventBus);
    
    // 4. 调用工厂函数
    await factory(api);
    
    return { extension, error: null };
}
```

#### 1.3.3 模块解析

扩展通过 [jiti](https://github.com/unjs/jiti) 加载，支持：
- 直接运行 TypeScript（无需编译）
- 在 Bun 二进制文件中使用 `virtualModules`
- 在 Node.js 开发模式中使用别名解析

---

## 2. 扩展能力

### 2.1 工具注册

扩展可以注册 LLM 可调用的自定义工具：

```typescript
pi.registerTool({
    name: "my_tool",
    label: "My Tool",
    description: "工具描述（发送给LLM）",
    parameters: Type.Object({
        action: StringEnum(["list", "add"] as const),
        text: Type.Optional(Type.String()),
    }),
    async execute(toolCallId, params, signal, onUpdate, ctx) {
        // 流式进度更新
        onUpdate?.({ content: [{ type: "text", text: "处理中..." }] });
        
        return {
            content: [{ type: "text", text: "完成" }],
            details: { result: "..." },
        };
    },
    // 可选：自定义渲染
    renderCall(args, theme) { ... },
    renderResult(result, options, theme) { ... },
});
```

**关键特性：**
- 使用 TypeBox 定义参数 schema
- 支持流式进度更新（`onUpdate`）
- 支持自定义 TUI 渲染
- 支持覆盖内置工具
- 支持远程执行操作（SSH、容器等）

### 2.2 命令注册

扩展可以注册斜杠命令：

```typescript
pi.registerCommand("my-cmd", {
    description: "命令描述",
    getArgumentCompletions: (prefix) => {
        // 可选：参数自动补全
        return [{ value: "option1", label: "Option 1" }];
    },
    handler: async (args, ctx) => {
        // ctx 是 ExtensionCommandContext，包含额外的会话控制方法
        ctx.ui.notify("命令执行完成", "info");
    },
});
```

**命令上下文特有方法：**
- `waitForIdle()` - 等待代理完成
- `newSession()` - 创建新会话
- `fork(entryId)` - 分叉会话
- `navigateTree(targetId)` - 导航会话树
- `switchSession(sessionPath)` - 切换会话
- `reload()` - 重载扩展

### 2.3 事件订阅

扩展可以订阅 30+ 种生命周期事件：

#### 会话事件
| 事件 | 描述 | 可取消 |
|------|------|--------|
| `session_start` | 会话加载时 | 否 |
| `session_before_switch` | 切换会话前 | 是 |
| `session_switch` | 切换会话后 | 否 |
| `session_before_fork` | 分叉会话前 | 是 |
| `session_fork` | 分叉会话后 | 否 |
| `session_before_compact` | 压缩前 | 是 |
| `session_compact` | 压缩后 | 否 |
| `session_shutdown` | 退出时 | 否 |

#### 代理事件
| 事件 | 描述 |
|------|------|
| `before_agent_start` | 用户提交提示后，代理循环前 |
| `agent_start` / `agent_end` | 代理循环开始/结束 |
| `turn_start` / `turn_end` | 每个 turn 开始/结束 |
| `message_start` / `message_update` / `message_end` | 消息生命周期 |
| `context` | LLM 调用前，可修改消息 |

#### 工具事件
| 事件 | 描述 | 可阻止 |
|------|------|--------|
| `tool_call` | 工具执行前 | 是 |
| `tool_result` | 工具执行后 | 否（可修改结果） |
| `tool_execution_start/update/end` | 工具执行生命周期 |

#### 输入事件
| 事件 | 描述 |
|------|------|
| `input` | 用户输入接收时，可转换或处理 |
| `user_bash` | 用户执行 `!` 或 `!!` 命令时 |

### 2.4 UI 扩展

扩展可以通过多种方式扩展 UI：

#### 对话框
```typescript
// 选择器
const choice = await ctx.ui.select("选择一项:", ["A", "B", "C"]);

// 确认框
const ok = await ctx.ui.confirm("删除?", "此操作不可撤销");

// 文本输入
const name = await ctx.ui.input("名称:", "占位符");

// 多行编辑器
const text = await ctx.ui.editor("编辑:", "预填文本");

// 通知
ctx.ui.notify("完成!", "info");  // "info" | "warning" | "error"
```

#### 状态和组件
```typescript
// 状态栏
ctx.ui.setStatus("my-ext", "处理中...");

// 工作消息（流式传输时显示）
ctx.ui.setWorkingMessage("思考中...");

// Widget（编辑器上方/下方）
ctx.ui.setWidget("my-widget", ["行1", "行2"]);
ctx.ui.setWidget("my-widget", ["行1", "行2"], { placement: "belowEditor" });

// 自定义组件
const result = await ctx.ui.custom<boolean>((tui, theme, keybindings, done) => {
    const component = new MyComponent();
    component.onComplete = done;
    return component;
});

// 覆盖层模式（实验性）
const result = await ctx.ui.custom<string>(
    (tui, theme, keybindings, done) => new MyOverlayComponent({ onClose: done }),
    { overlay: true, overlayOptions: { anchor: "top-right", width: "50%" } }
);
```

---

## 3. 扩展通信机制

### 3.1 与核心的通信

扩展通过 `ExtensionAPI` 和 `ExtensionContext` 与核心通信：

```mermaid
graph LR
    subgraph Extension
        H[Event Handler]
        T[Tool Execute]
        C[Command Handler]
    end
    
    subgraph ExtensionAPI
        ON[pi.on]
        RT[pi.registerTool]
        RC[pi.registerCommand]
        SM[pi.sendMessage]
        SUM[pi.sendUserMessage]
    end
    
    subgraph ExtensionContext
        UI[ctx.ui]
        SM2[ctx.sessionManager]
        MR[ctx.modelRegistry]
        AB[ctx.abort]
        SD[ctx.shutdown]
    end
    
    H --> ON
    T --> RT
    C --> RC
    H --> SM
    H --> SUM
    T --> UI
    H --> SM2
    H --> MR
```

### 3.2 扩展间通信

通过共享事件总线 `pi.events` 实现扩展间通信：

```typescript
// 扩展 A：监听事件
pi.events.on("my:event", (data) => {
    console.log("收到事件:", data);
});

// 扩展 B：发射事件
pi.events.emit("my:event", { message: "Hello from B" });
```

### 3.3 RPC 机制

在 RPC 模式下，扩展 UI 请求通过 JSON 协议传递给客户端：

```typescript
// RPC 扩展 UI 请求类型
type RpcExtensionUIRequest =
    | { type: "extension_ui_request"; id: string; method: "select"; title: string; options: string[] }
    | { type: "extension_ui_request"; id: string; method: "confirm"; title: string; message: string }
    | { type: "extension_ui_request"; id: string; method: "input"; title: string; placeholder?: string }
    // ...

// RPC 扩展 UI 响应类型
type RpcExtensionUIResponse =
    | { type: "extension_ui_response"; id: string; value: string }
    | { type: "extension_ui_response"; id: string; confirmed: boolean }
    | { type: "extension_ui_response"; id: string; cancelled: true };
```

---

## 4. 典型扩展模式

### 4.1 简单工具扩展

[`hello.ts`](../packages/coding-agent/examples/extensions/hello.ts) - 最简扩展示例：

```typescript
import { Type } from "@mariozechner/pi-ai";
import type { ExtensionAPI } from "@mariozechner/pi-coding-agent";

export default function (pi: ExtensionAPI) {
    pi.registerTool({
        name: "hello",
        label: "Hello",
        description: "A simple greeting tool",
        parameters: Type.Object({
            name: Type.String({ description: "Name to greet" }),
        }),
        async execute(_toolCallId, params, _signal, _onUpdate, _ctx) {
            const { name } = params as { name: string };
            return {
                content: [{ type: "text", text: `Hello, ${name}!` }],
                details: { greeted: name },
            };
        },
    });
}
```

### 4.2 状态持久化扩展

[`tools.ts`](../packages/coding-agent/examples/extensions/tools.ts) - 带状态持久化的工具管理：

```typescript
interface ToolsState {
    enabledTools: string[];
}

export default function toolsExtension(pi: ExtensionAPI) {
    let enabledTools: Set<string> = new Set();
    
    // 持久化状态
    function persistState() {
        pi.appendEntry<ToolsState>("tools-config", {
            enabledTools: Array.from(enabledTools),
        });
    }
    
    // 从会话分支恢复状态
    function restoreFromBranch(ctx: ExtensionContext) {
        const branchEntries = ctx.sessionManager.getBranch();
        for (const entry of branchEntries) {
            if (entry.type === "custom" && entry.customType === "tools-config") {
                const data = entry.data as ToolsState | undefined;
                if (data?.enabledTools) {
                    enabledTools = new Set(data.enabledTools);
                }
            }
        }
    }
    
    // 在会话事件时恢复状态
    pi.on("session_start", async (_event, ctx) => {
        restoreFromBranch(ctx);
    });
}
```

### 4.3 交互式命令扩展

[`commands.ts`](../packages/coding-agent/examples/extensions/commands.ts) - 带参数补全的命令：

```typescript
export default function commandsExtension(pi: ExtensionAPI) {
    pi.registerCommand("commands", {
        description: "List available slash commands",
        getArgumentCompletions: (prefix) => {
            const sources = ["extension", "prompt", "skill"];
            const filtered = sources.filter((s) => s.startsWith(prefix));
            return filtered.map((s) => ({ value: s, label: s }));
        },
        handler: async (args, ctx) => {
            const commands = pi.getCommands();
            const selected = await ctx.ui.select("Available Commands", items);
            // ...
        },
    });
}
```

### 4.4 事件总线扩展

[`event-bus.ts`](../packages/coding-agent/examples/extensions/event-bus.ts) - 扩展间通信：

```typescript
export default function (pi: ExtensionAPI) {
    let currentCtx: ExtensionContext | undefined;
    
    pi.on("session_start", async (_event, ctx) => {
        currentCtx = ctx;
    });
    
    // 监听其他扩展的事件
    pi.events.on("my:notification", (data) => {
        const { message, from } = data as { message: string; from: string };
        currentCtx?.ui.notify(`Event from ${from}: ${message}`, "info");
    });
    
    // 发射事件的命令
    pi.registerCommand("emit", {
        description: "Emit my:notification event",
        handler: async (args, _ctx) => {
            pi.events.emit("my:notification", { 
                message: args.trim() || "hello", 
                from: "/emit command" 
            });
        },
    });
}
```

---

## 5. 最佳实践建议

### 5.1 扩展设计原则

1. **单一职责**：每个扩展应专注于一个明确的功能
2. **状态持久化**：使用 `pi.appendEntry()` 和工具结果 `details` 存储状态
3. **错误处理**：所有异步操作应有 try-catch，错误通过 `ctx.ui.notify()` 通知用户
4. **资源清理**：在 `session_shutdown` 事件中清理资源

### 5.2 工具开发建议

1. **输出截断**：工具输出必须截断（默认 50KB/2000 行）
   ```typescript
   import { truncateHead, DEFAULT_MAX_BYTES, DEFAULT_MAX_LINES } from "@mariozechner/pi-coding-agent";
   
   const truncation = truncateHead(output, {
       maxLines: DEFAULT_MAX_LINES,
       maxBytes: DEFAULT_MAX_BYTES,
   });
   ```

2. **使用 StringEnum**：字符串枚举参数必须使用 `StringEnum`（Google API 兼容）
   ```typescript
   import { StringEnum } from "@mariozechner/pi-ai";
   
   action: StringEnum(["list", "add"] as const)  // 正确
   action: Type.Union([Type.Literal("list"), Type.Literal("add")])  // 错误
   ```

3. **取消支持**：检查 `signal.aborted` 支持取消
   ```typescript
   async execute(toolCallId, params, signal, onUpdate, ctx) {
       if (signal?.aborted) {
           return { content: [{ type: "text", text: "Cancelled" }] };
       }
   }
   ```

### 5.3 事件处理建议

1. **阻塞操作**：`tool_call` 事件可阻止工具执行，用于权限控制
2. **结果修改**：`tool_result` 事件可修改工具结果，形成中间件链
3. **消息转换**：`input` 事件可转换用户输入，支持命令快捷方式

### 5.4 UI 扩展建议

1. **检查 hasUI**：非交互模式下 UI 方法为空操作
   ```typescript
   if (ctx.hasUI) {
       ctx.ui.notify("消息", "info");
   }
   ```

2. **使用主题**：通过 `theme` 参数保持视觉一致性
   ```typescript
   renderResult(result, options, theme) {
       return new Text(theme.fg("success", "✓ 完成"), 0, 0);
   }
   ```

3. **快捷键提示**：使用 `keyHint()` 显示用户配置的快捷键
   ```typescript
   import { keyHint } from "@mariozechner/pi-coding-agent";
   
   text += ` (${keyHint("expandTools", "to expand")})`;
   ```

---

## 6. 架构图总结

```mermaid
graph TB
    subgraph 发现与加载
        CFG[settings.json<br/>packages/extensions]
        DIR[~/.pi/agent/extensions/<br/>.pi/extensions/]
        JL[Jiti Loader<br/>TypeScript运行时]
    end
    
    subgraph 扩展运行时
        ER[ExtensionRunner<br/>事件分发/状态管理]
        RT[ExtensionRuntime<br/>共享状态]
        EB[EventBus<br/>扩展间通信]
    end
    
    subgraph 扩展能力
        TOOLS[Custom Tools<br/>LLM可调用]
        CMDS[Commands<br/>斜杠命令]
        EVENTS[Event Handlers<br/>生命周期钩子]
        UI[UI Extensions<br/>对话框/组件]
    end
    
    subgraph 集成点
        AGENT[AgentSession<br/>代理循环]
        TUI[InteractiveMode<br/>终端UI]
        RPC[RpcMode<br/>JSON协议]
    end
    
    CFG --> JL
    DIR --> JL
    JL --> ER
    ER --> RT
    ER --> EB
    
    ER --> TOOLS
    ER --> CMDS
    ER --> EVENTS
    ER --> UI
    
    TOOLS --> AGENT
    CMDS --> TUI
    EVENTS --> AGENT
    EVENTS --> TUI
    UI --> TUI
    UI --> RPC
```

---

## 7. 关键文件索引

| 文件 | 职责 |
|------|------|
| [`src/core/extensions/loader.ts`](../packages/coding-agent/src/core/extensions/loader.ts) | 扩展加载、模块解析、API 创建 |
| [`src/core/extensions/types.ts`](../packages/coding-agent/src/core/extensions/types.ts) | 类型定义、事件类型、API 接口 |
| [`src/core/extensions/runner.ts`](../packages/coding-agent/src/core/extensions/runner.ts) | 事件分发、上下文创建、生命周期管理 |
| [`src/core/extensions/wrapper.ts`](../packages/coding-agent/src/core/extensions/wrapper.ts) | 工具包装器、拦截逻辑 |
| [`src/core/resource-loader.ts`](../packages/coding-agent/src/core/resource-loader.ts) | 资源发现、冲突检测 |
| [`docs/extensions.md`](../packages/coding-agent/docs/extensions.md) | 完整扩展文档 |
| [`examples/extensions/README.md`](../packages/coding-agent/examples/extensions/README.md) | 示例索引 |

---

## 8. 结论

packages/coding-agent 的扩展系统是一个设计良好的插件架构，具有以下特点：

1. **完整的生命周期管理**：从发现、加载到运行时事件分发
2. **丰富的扩展能力**：工具、命令、事件、UI 全覆盖
3. **灵活的状态管理**：支持会话持久化和分支恢复
4. **多模式支持**：交互模式、RPC 模式、打印模式
5. **类型安全**：完整的 TypeScript 类型定义

该系统为开发者提供了强大的扩展能力，可以通过简单的 TypeScript 模块实现从简单工具到复杂 UI 覆盖层的各种功能。
