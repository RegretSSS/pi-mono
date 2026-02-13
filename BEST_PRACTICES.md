# Pi-Mono 项目最佳实践文档

本文档整合了 pi-mono 项目的架构设计、代码规范、模块最佳实践和开发工作流程，为开发者提供全面的指导。

---

## 目录

1. [项目概述](#1-项目概述)
2. [代码规范](#2-代码规范)
3. [模块最佳实践](#3-模块最佳实践)
4. [测试策略](#4-测试策略)
5. [开发工作流](#5-开发工作流)
6. [扩展开发指南](#6-扩展开发指南)

---

## 1. 项目概述

### 1.1 架构设计理念

Pi-mono 是一个 monorepo 项目，采用分层架构设计，提供从底层 LLM 抽象到上层应用的全栈解决方案：

```
┌─────────────────────────────────────────────────────────────┐
│                      应用层 (Applications)                    │
│  ┌──────────────────┐  ┌──────────────────┐                 │
│  │  coding-agent    │  │       mom        │                 │
│  │  (CLI 编码代理)   │  │  (Slack 机器人)   │                 │
│  └────────┬─────────┘  └────────┬─────────┘                 │
├───────────┼─────────────────────┼───────────────────────────┤
│           │      运行时层 (Runtime)        │                 │
│           └────────┬────────────┘          │                 │
│                    ▼                        │                 │
│           ┌──────────────────┐             │                 │
│           │  agent-core      │             │                 │
│           │  (代理运行时)     │             │                 │
│           └────────┬─────────┘             │                 │
├────────────────────┼───────────────────────┼─────────────────┤
│                    │  基础设施层 (Infrastructure)              │
│   ┌────────────────┴──────────┐   ┌───────┴─────────────┐   │
│   │          ai               │   │         tui         │   │
│   │  (统一 LLM API 抽象)       │   │   (终端 UI 库)       │   │
│   └───────────────────────────┘   └─────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

**核心设计原则：**

1. **分层解耦**：每层只依赖下层，不跨层调用
2. **接口抽象**：通过 TypeScript 接口定义模块边界
3. **事件驱动**：使用事件系统实现松耦合通信
4. **类型安全**：全面使用 TypeScript 类型系统

### 1.2 模块职责划分

| 模块 | 职责 | 依赖 |
|------|------|------|
| [`packages/ai`](packages/ai) | 统一多提供商 LLM API，消息类型定义，流式处理 | 无 |
| [`packages/agent`](packages/agent) | 代理运行时，工具调用，状态管理 | ai |
| [`packages/tui`](packages/tui) | 终端 UI 组件，差分渲染，事件处理 | 无 |
| [`packages/coding-agent`](packages/coding-agent) | CLI 编码代理，扩展系统，会话管理 | ai, agent, tui |
| [`packages/mom`](packages/mom) | Slack 机器人，频道隔离，事件调度 | ai, agent |
| [`packages/web-ui`](packages/web-ui) | Web 聊天组件 | ai |
| [`packages/pods`](packages/pods) | vLLM 部署管理 CLI | 无 |

### 1.3 依赖关系图

```mermaid
graph TB
    subgraph 应用
        CA[coding-agent]
        MOM[mom]
        WUI[web-ui]
        PODS[pods]
    end
    
    subgraph 运行时
        AGENT[agent-core]
    end
    
    subgraph 基础设施
        AI[ai]
        TUI[tui]
    end
    
    CA --> AGENT
    CA --> TUI
    MOM --> AGENT
    WUI --> AI
    
    AGENT --> AI
```

---

## 2. 代码规范

### 2.1 TypeScript 使用规范

#### 类型定义

```typescript
// ✅ 推荐：使用明确的类型定义
export interface StreamOptions {
    model: Model<any>;
    messages: Message[];
    tools?: AgentTool<any>[];
    signal?: AbortSignal;
}

// ❌ 禁止：使用 any 类型（除非绝对必要）
export interface BadOptions {
    data: any;  // 禁止
}
```

#### 类型导入

```typescript
// ✅ 推荐：顶层标准导入
import type { Agent, AgentEvent } from "@mariozechner/pi-agent-core";
import { isContextOverflow, modelsAreEqual } from "@mariozechner/pi-ai";

// ❌ 禁止：内联导入
const data: import("./types").Data = {};  // 禁止
await import("./foo.js");  // 禁止动态导入类型
```

#### 枚举与联合类型

```typescript
// ✅ 推荐：使用 StringEnum（Google API 兼容）
import { StringEnum } from "@mariozechner/pi-ai";

const actionSchema = Type.Object({
    action: StringEnum(["list", "add", "delete"] as const),
});

// ❌ 避免：Type.Union 与 Type.Literal 组合（Google API 不兼容）
const badSchema = Type.Object({
    action: Type.Union([
        Type.Literal("list"),
        Type.Literal("add"),
    ]),
});
```

### 2.2 类型设计模式

#### TypeBox Schema

项目使用 [TypeBox](https://github.com/sinclairzx81/typebox) 定义运行时验证的 JSON Schema：

```typescript
import { Type, Static } from "@sinclair/typebox";

// 定义 Schema
const toolSchema = Type.Object({
    name: Type.String({ description: "Tool name" }),
    timeout: Type.Optional(Type.Number({ description: "Timeout in seconds" })),
    mode: StringEnum(["read", "write"] as const),
});

// 推断类型
type ToolParams = Static<typeof toolSchema>;

// 运行时验证
function validate(params: unknown): ToolParams {
    // 使用 TypeBox 验证器
    if (!Value.Check(toolSchema, params)) {
        throw new Error("Invalid parameters");
    }
    return params;
}
```

#### 事件类型设计

```typescript
// 使用判别联合定义事件类型
export type AgentEvent =
    | { type: "text"; text: string }
    | { type: "tool_call"; toolCallId: string; name: string; args: string }
    | { type: "tool_result"; toolCallId: string; result: ToolResult }
    | { type: "stop"; reason: StopReason };

// 类型守卫
function isTextEvent(event: AgentEvent): event is { type: "text"; text: string } {
    return event.type === "text";
}
```

### 2.3 错误处理策略

#### 分层错误处理

```typescript
// 工具层：抛出具体错误
async function executeCommand(command: string): Promise<string> {
    const result = await exec(command);
    if (result.code !== 0) {
        throw new Error(`Command failed with code ${result.code}: ${result.stderr}`);
    }
    return result.stdout;
}

// Agent 层：捕获并转换为事件
try {
    const output = await executeCommand(command);
    emit({ type: "tool_result", toolCallId, result: { content: [{ type: "text", text: output }] } });
} catch (error) {
    emit({ 
        type: "tool_result", 
        toolCallId, 
        result: { 
            content: [{ type: "text", text: `Error: ${error.message}` }],
            isError: true,
        } 
    });
}
```

#### 输出截断

所有工具输出必须截断以避免上下文溢出：

```typescript
import { truncateHead, truncateTail, DEFAULT_MAX_BYTES, DEFAULT_MAX_LINES } from "@mariozechner/pi-coding-agent";

// 文件读取：保留开头
const fileContent = truncateHead(content, {
    maxLines: DEFAULT_MAX_LINES,  // 2000
    maxBytes: DEFAULT_MAX_BYTES,  // 50KB
});

// 命令输出：保留结尾
const commandOutput = truncateTail(output, {
    maxLines: DEFAULT_MAX_LINES,
    maxBytes: DEFAULT_MAX_BYTES,
});
```

---

## 3. 模块最佳实践

### 3.1 AI 模块

#### 提供商集成模式

每个 LLM 提供商实现统一的接口：

```typescript
// packages/ai/src/providers/anthropic.ts
export function streamAnthropic(
    options: AnthropicStreamOptions
): AssistantMessageEventStream {
    const stream = new AssistantMessageEventStream();
    
    // 1. 转换消息格式
    const anthropicMessages = transformMessages(options.messages, options.model);
    
    // 2. 转换工具定义
    const tools = transformTools(options.tools);
    
    // 3. 发起 API 请求
    const response = await client.messages.create({
        model: options.model.id,
        messages: anthropicMessages,
        tools,
        stream: true,
    });
    
    // 4. 解析响应并发射事件
    for await (const event of response) {
        if (event.type === "content_block_delta") {
            stream.emit({ type: "text", text: event.delta.text });
        }
        // ... 处理其他事件类型
    }
    
    stream.emit({ type: "stop", reason: "end" });
    return stream;
}
```

#### 类型安全的多态模型

```typescript
// packages/ai/src/types.ts
export interface Model<TApi extends Api> {
    id: string;
    provider: string;
    api: TApi;
    contextWindow: number;
    maxTokens: number;
    input: ("text" | "image")[];
    cost: {
        input: number;
        output: number;
        cacheWrite?: number;
        cacheRead?: number;
    };
}

// 使用泛型确保 API 兼容
export type AnthropicModel = Model<"anthropic-messages">;
export type OpenAIModel = Model<"openai-completions" | "openai-responses">;
```

#### 流式处理最佳实践

```typescript
// 使用 AssistantMessageEventStream 处理流式响应
const stream = new AssistantMessageEventStream();

// 订阅事件
stream.on("event", (event) => {
    if (event.type === "text") {
        process.stdout.write(event.text);
    } else if (event.type === "tool_call") {
        handleToolCall(event);
    }
});

// 支持中止
options.signal?.addEventListener("abort", () => {
    stream.abort();
});
```

### 3.2 Agent 模块

#### 状态管理

```typescript
// packages/agent/src/agent.ts
export interface AgentState {
    messages: Message[];
    model: Model<any>;
    thinkingLevel: ThinkingLevel;
    systemPrompt?: string;
    tools: Map<string, AgentTool<any>>;
}

// 不可变更新
function appendMessage(state: AgentState, message: Message): AgentState {
    return {
        ...state,
        messages: [...state.messages, message],
    };
}
```

#### 工具设计模式

```typescript
// 定义工具接口
export interface AgentTool<TSchema> {
    name: string;
    label: string;
    description: string;
    parameters: TSchema;
    execute: (
        toolCallId: string,
        args: Static<TSchema>,
        signal?: AbortSignal,
        onUpdate?: (result: ToolResult) => void,
        ctx?: ToolContext
    ) => Promise<ToolResult>;
}

// 实现示例
export const readTool: AgentTool<typeof readSchema> = {
    name: "read",
    label: "Read",
    description: "Read file contents",
    parameters: Type.Object({
        path: Type.String({ description: "File path" }),
        offset: Type.Optional(Type.Number()),
        limit: Type.Optional(Type.Number()),
    }),
    execute: async (_toolCallId, { path, offset, limit }, signal) => {
        if (signal?.aborted) {
            return { content: [{ type: "text", text: "Cancelled" }] };
        }
        
        const content = await readFile(path);
        const truncated = truncateHead(content, { maxBytes: DEFAULT_MAX_BYTES });
        
        return {
            content: [{ type: "text", text: truncated.content }],
            details: { truncated: truncated.wasTruncated },
        };
    },
};
```

#### 事件系统

```typescript
// packages/agent/src/agent-loop.ts
export type AgentEvent =
    | { type: "agent_start" }
    | { type: "turn_start"; turn: number }
    | { type: "message_start" }
    | { type: "text"; text: string }
    | { type: "tool_call"; toolCallId: string; name: string; args: string }
    | { type: "tool_result"; toolCallId: string; result: ToolResult }
    | { type: "message_end" }
    | { type: "turn_end"; turn: number }
    | { type: "agent_end" }
    | { type: "stop"; reason: StopReason };

// 使用事件发射器
const events = new EventEmitter<AgentEvent>();
events.emit({ type: "text", text: "Hello" });
```

### 3.3 Coding-Agent 模块

#### 扩展开发

```typescript
// packages/coding-agent/examples/extensions/hello.ts
import { Type } from "@mariozechner/pi-ai";
import type { ExtensionAPI } from "@mariozechner/pi-coding-agent";

export default function helloExtension(pi: ExtensionAPI) {
    // 注册工具
    pi.registerTool({
        name: "hello",
        label: "Hello",
        description: "A greeting tool",
        parameters: Type.Object({
            name: Type.String({ description: "Name to greet" }),
        }),
        async execute(_toolCallId, params, _signal, _onUpdate, ctx) {
            const { name } = params as { name: string };
            
            // 使用 UI 上下文
            if (ctx?.hasUI) {
                ctx.ui.notify(`Greeting ${name}`, "info");
            }
            
            return {
                content: [{ type: "text", text: `Hello, ${name}!` }],
            };
        },
    });
    
    // 订阅事件
    pi.on("session_start", async (_event, ctx) => {
        console.log("Session started");
    });
}
```

#### 配置管理

```typescript
// packages/coding-agent/src/core/settings-manager.ts

// 分层配置：默认值 < 全局 < 项目 < CLI < 运行时
const DEFAULT_SETTINGS: Settings = {
    compaction: {
        enabled: true,
        reserveTokens: 16384,
        keepRecentTokens: 20000,
    },
    retry: {
        enabled: true,
        maxRetries: 3,
        baseDelayMs: 2000,
        maxDelayMs: 60000,
    },
};

// 深度合并策略
function deepMerge<T extends Record<string, any>>(base: T, override: Partial<T>): T {
    const result = { ...base };
    for (const key of Object.keys(override) as (keyof T)[]) {
        const value = override[key];
        if (value !== undefined) {
            if (typeof value === "object" && value !== null && !Array.isArray(value)) {
                result[key] = deepMerge(base[key] as any, value as any);
            } else {
                result[key] = value as T[keyof T];
            }
        }
    }
    return result;
}
```

#### 会话管理

```typescript
// packages/coding-agent/src/core/session-manager.ts

// JSONL 格式存储
interface SessionEntry {
    type: string;
    id: string;
    parentId: string | null;
    timestamp: string;
}

// 追加消息
appendMessage(message: Message): void {
    const entry: SessionMessageEntry = {
        type: "message",
        id: generateId(),
        parentId: this.currentParentId,
        timestamp: new Date().toISOString(),
        message,
    };
    
    // 追加到文件
    fs.appendFileSync(this.sessionPath, JSON.stringify(entry) + "\n");
    
    // 更新内存索引
    this.entries.push(entry);
}

// 树形结构支持分支
fork(entryId: string): void {
    this.currentParentId = entryId;
    // 无需创建新文件，原地分支
}
```

### 3.4 MOM 模块

#### Slack 消息处理

```typescript
// packages/mom/src/main.ts

// 创建上下文适配器
function createSlackContext(event: SlackEvent, slack: SlackBot): MomContext {
    let messageTs: string | undefined;
    let accumulatedText = "";
    let updatePromise = Promise.resolve();
    
    return {
        // 增量响应
        respond: async (text: string) => {
            updatePromise = updatePromise.then(async () => {
                accumulatedText += `\n${text}`;
                
                if (messageTs) {
                    await slack.updateMessage(event.channel, messageTs, accumulatedText);
                } else {
                    messageTs = await slack.postMessage(event.channel, accumulatedText);
                }
            });
            await updatePromise;
        },
        
        // 工作状态指示
        setWorking: async (working: boolean) => {
            const displayText = working 
                ? accumulatedText + " ..." 
                : accumulatedText;
            await slack.updateMessage(event.channel, messageTs, displayText);
        },
    };
}
```

#### 频道隔离

```typescript
// packages/mom/src/agent.ts

// 每个频道独立的 Runner
const channelRunners = new Map<string, AgentRunner>();

function getOrCreateRunner(channelId: string, channelDir: string): AgentRunner {
    let runner = channelRunners.get(channelId);
    if (!runner) {
        runner = createRunner(channelDir);
        channelRunners.set(channelId, runner);
    }
    return runner;
}

// 频道目录结构
// data/
// ├── MEMORY.md           # 全局记忆
// ├── C123ABC/            # 频道目录
// │   ├── MEMORY.md       # 频道记忆
// │   ├── log.jsonl       # 消息历史
// │   ├── context.jsonl   # LLM 上下文
// │   └── scratch/        # 工作目录
```

#### 沙箱执行

```typescript
// packages/mom/src/sandbox.ts

interface Executor {
    exec(command: string, options?: ExecOptions): Promise<ExecResult>;
    getWorkspacePath(hostPath: string): string;
}

// Docker 执行器（推荐）
class DockerExecutor implements Executor {
    constructor(private container: string) {}
    
    async exec(command: string, options?: ExecOptions): Promise<ExecResult> {
        // 包装为 docker exec 命令
        const dockerCmd = `docker exec ${this.container} sh -c ${shellEscape(command)}`;
        return hostExecutor.exec(dockerCmd, options);
    }
    
    getWorkspacePath(_hostPath: string): string {
        return "/workspace";  // 容器内路径
    }
}
```

### 3.5 TUI 模块

#### 组件设计

```typescript
// packages/tui/src/component.ts

export abstract class Component {
    abstract width: number;
    abstract height: number;
    
    abstract render(
        containerWidth: number, 
        containerHeight: number
    ): AsyncGenerator<Text[]>;
    
    // 事件处理
    onKey?(key: KeyData): boolean;
    onMouse?(mouse: MouseData): boolean;
    onFocus?(): void;
    onBlur?(): void;
}
```

#### 差分渲染

```typescript
// packages/tui/src/tui.ts

// 双缓冲渲染
class TUI {
    private frontBuffer: string[] = [];
    private backBuffer: string[] = [];
    
    render(): void {
        // 计算差异
        const diff = this.computeDiff(this.frontBuffer, this.backBuffer);
        
        // 只更新变化的行
        for (const change of diff) {
            process.stdout.write(`\x1b[${change.y};1H${change.text}`);
        }
        
        // 交换缓冲区
        [this.frontBuffer, this.backBuffer] = [this.backBuffer, this.frontBuffer];
    }
}
```

#### 事件处理

```typescript
// 键盘事件
export interface KeyData {
    name: string;
    ctrl: boolean;
    shift: boolean;
    alt: boolean;
    sequence: string;
}

// 统一键绑定
export interface KeybindingsConfig {
    [action: string]: string[];
}

// 匹配按键
function matchesKey(key: KeyData, binding: string): boolean {
    const parts = binding.toLowerCase().split("+");
    const keyName = parts.pop();
    
    return parts.includes("ctrl") === key.ctrl &&
           parts.includes("shift") === key.shift &&
           parts.includes("alt") === key.alt &&
           key.name === keyName;
}
```

---

## 4. 测试策略

### 4.1 单元测试模式

#### 使用 Vitest

```typescript
// packages/ai/test/stream.test.ts
import { describe, it, expect, vi } from "vitest";

describe("stream", () => {
    it("should emit text events", async () => {
        const events: AgentEvent[] = [];
        const stream = streamAnthropic({
            model: anthropicModel,
            messages: [{ role: "user", content: [{ type: "text", text: "Hello" }] }],
        });
        
        stream.on("event", (event) => events.push(event));
        await stream.done();
        
        expect(events.some(e => e.type === "text")).toBe(true);
    });
});
```

#### Mock 策略

```typescript
// Mock LLM API 响应
vi.mock("@anthropic-ai/sdk", () => ({
    Anthropic: vi.fn(() => ({
        messages: {
            create: vi.fn().mockResolvedValue({
                content: [{ type: "text", text: "Response" }],
            }),
        },
    })),
}));
```

### 4.2 E2E 测试设计

#### Agent E2E 测试

```typescript
// packages/agent/test/e2e.test.ts
describe("E2E Agent", () => {
    it("should complete multi-turn conversation", async () => {
        const agent = new Agent({
            model: testModel,
            tools: [readTool, bashTool],
        });
        
        // 第一轮
        const result1 = await agent.run("List files in current directory");
        expect(result1.lastMessage).toBeDefined();
        
        // 第二轮（保持上下文）
        const result2 = await agent.run("Read the first file");
        expect(result2.lastMessage).toBeDefined();
    });
});
```

### 4.3 测试运行

```bash
# 运行特定测试
npx tsx ../../node_modules/vitest/dist/cli.js --run test/stream.test.ts

# 从包根目录运行
cd packages/ai
npx tsx ../../node_modules/vitest/dist/cli.js --run test/stream.test.ts
```

---

## 5. 开发工作流

### 5.1 代码提交规范

#### 提交前检查

```bash
# 必须运行检查（修复所有错误、警告、信息）
npm run check
```

#### 提交消息格式

```
<type>(<scope>): <description>

[optional body]

[optional footer]
```

**类型：**
- `feat`: 新功能
- `fix`: Bug 修复
- `docs`: 文档更新
- `refactor`: 代码重构
- `test`: 测试相关
- `chore`: 构建/工具变更

**示例：**

```
feat(ai): add support for DeepSeek provider

- Add DeepSeek API integration
- Support streaming responses
- Add model definitions

Closes #123
```

#### Git 操作规范

```bash
# ✅ 推荐：只添加你修改的文件
git add packages/ai/src/providers/deepseek.ts
git add packages/ai/CHANGELOG.md
git commit -m "feat(ai): add DeepSeek provider"

# ❌ 禁止：批量添加
git add -A  # 禁止
git add .   # 禁止
```

### 5.2 版本发布流程

#### 锁步版本控制

所有包共享同一版本号，每次发布更新所有包。

**版本语义（无 major 版本）：**
- `patch`: Bug 修复和新功能
- `minor`: API 破坏性变更

#### 发布步骤

```bash
# 1. 确保 CHANGELOG 已更新
# 检查每个包的 CHANGELOG.md [Unreleased] 部分

# 2. 运行发布脚本
npm run release:patch    # 修复和添加
npm run release:minor    # API 破坏性变更
```

脚本自动处理：
1. 版本号更新
2. CHANGELOG 定稿
3. Git 提交和标签
4. NPM 发布
5. 创建新的 `[Unreleased]` 部分

### 5.3 文档维护

#### CHANGELOG 格式

```markdown
## [Unreleased]

### Breaking Changes
- Removed deprecated API X

### Added
- New feature Y

### Changed
- Updated behavior of Z

### Fixed
- Bug fix for W

## [0.12.2] - 2024-01-15
...
```

**规则：**
- 新条目始终添加到 `[Unreleased]` 下
- 追加到现有子节，不创建重复
- 已发布版本节不可修改
- 内部变更：`Fixed foo bar ([#123](link))`
- 外部贡献：`Added feature X ([#456](link) by [@user](link))`

---

## 6. 扩展开发指南

### 6.1 新 LLM 提供商添加

#### 步骤概览

1. **核心类型** ([`packages/ai/src/types.ts`](packages/ai/src/types.ts))
   ```typescript
   // 添加 API 标识符
   export type Api = ... | "new-provider-api";
   
   // 创建选项接口
   export interface NewProviderStreamOptions extends StreamOptions {
       // 提供商特定选项
   }
   
   // 添加到映射
   export interface ApiOptionsMap {
       "new-provider-api": NewProviderStreamOptions;
   }
   ```

2. **提供商实现** (`packages/ai/src/providers/new-provider.ts`)
   ```typescript
   export function streamNewProvider(
       options: NewProviderStreamOptions
   ): AssistantMessageEventStream {
       const stream = new AssistantMessageEventStream();
       // 实现流式处理
       return stream;
   }
   ```

3. **流集成** ([`packages/ai/src/stream.ts`](packages/ai/src/stream.ts))
   ```typescript
   import { streamNewProvider } from "./providers/new-provider.js";
   
   // 添加到 streamFunctions 映射
   const streamFunctions: Record<Api, StreamFunction> = {
       "new-provider-api": streamNewProvider,
   };
   ```

4. **模型生成** ([`packages/ai/scripts/generate-models.ts`](packages/ai/scripts/generate-models.ts))
   - 添加模型获取逻辑
   - 映射到标准化 `Model` 接口

5. **测试** (`packages/ai/test/`)
   - 添加到现有测试文件
   - 特别注意 `cross-provider-handoff.test.ts`

6. **文档更新**
   - [`packages/ai/README.md`](packages/ai/README.md): 提供商表、选项、环境变量
   - [`packages/ai/CHANGELOG.md`](packages/ai/CHANGELOG.md): 添加条目

### 6.2 自定义工具开发

#### 工具模板

```typescript
import { Type, Static } from "@sinclair/typebox";
import type { AgentTool, ToolResult } from "@mariozechner/pi-agent-core";
import { StringEnum, truncateHead, DEFAULT_MAX_BYTES, DEFAULT_MAX_LINES } from "@mariozechner/pi-ai";

// 1. 定义 Schema
const myToolSchema = Type.Object({
    action: StringEnum(["list", "create", "delete"] as const, {
        description: "Action to perform",
    }),
    name: Type.String({ description: "Resource name" }),
    options: Type.Optional(Type.Object({
        force: Type.Optional(Type.Boolean()),
    })),
});

type MyToolParams = Static<typeof myToolSchema>;

// 2. 实现工具
export const myTool: AgentTool<typeof myToolSchema> = {
    name: "my_tool",
    label: "My Tool",
    description: "A custom tool for managing resources",
    parameters: myToolSchema,
    
    async execute(
        toolCallId: string,
        params: MyToolParams,
        signal?: AbortSignal,
        onUpdate?: (result: ToolResult) => void,
        ctx?: ToolContext
    ): Promise<ToolResult> {
        // 检查中止
        if (signal?.aborted) {
            return {
                content: [{ type: "text", text: "Operation cancelled" }],
            };
        }
        
        // 流式进度更新
        onUpdate?.({
            content: [{ type: "text", text: `Performing ${params.action}...` }],
        });
        
        try {
            // 执行操作
            let result: string;
            switch (params.action) {
                case "list":
                    result = await listResources();
                    break;
                case "create":
                    result = await createResource(params.name, params.options);
                    break;
                case "delete":
                    result = await deleteResource(params.name, params.options?.force);
                    break;
            }
            
            // 截断输出
            const truncated = truncateHead(result, {
                maxBytes: DEFAULT_MAX_BYTES,
                maxLines: DEFAULT_MAX_LINES,
            });
            
            return {
                content: [{ type: "text", text: truncated.content }],
                details: {
                    action: params.action,
                    name: params.name,
                    truncated: truncated.wasTruncated,
                },
            };
        } catch (error) {
            return {
                content: [{ type: "text", text: `Error: ${error.message}` }],
                isError: true,
            };
        }
    },
};
```

### 6.3 扩展编写

#### 基础扩展结构

```typescript
// my-extension.ts
import { Type } from "@mariozechner/pi-ai";
import type { ExtensionAPI, ExtensionContext } from "@mariozechner/pi-coding-agent";

// 状态管理
interface ExtensionState {
    enabled: boolean;
    data: Map<string, any>;
}

export default function myExtension(pi: ExtensionAPI) {
    const state: ExtensionState = {
        enabled: true,
        data: new Map(),
    };
    
    // 注册工具
    pi.registerTool({
        name: "my_tool",
        label: "My Tool",
        description: "Extension tool",
        parameters: Type.Object({
            input: Type.String(),
        }),
        async execute(_id, params, _signal, _onUpdate, ctx) {
            return {
                content: [{ type: "text", text: `Processed: ${params.input}` }],
            };
        },
    });
    
    // 注册命令
    pi.registerCommand("my-command", {
        description: "My custom command",
        getArgumentCompletions: (prefix) => {
            return ["option1", "option2"]
                .filter(o => o.startsWith(prefix))
                .map(o => ({ value: o, label: o }));
        },
        handler: async (args, ctx) => {
            const selected = await ctx.ui.select("Choose:", ["A", "B"]);
            ctx.ui.notify(`Selected: ${selected}`, "info");
        },
    });
    
    // 事件订阅
    pi.on("session_start", async (_event, ctx) => {
        // 恢复状态
        restoreState(ctx);
    });
    
    pi.on("tool_call", async (event, ctx) => {
        // 拦截工具调用
        if (event.name === "bash" && event.args.includes("rm")) {
            const confirmed = await ctx.ui.confirm(
                "Dangerous command",
                `Allow: ${event.args}?`
            );
            if (!confirmed) {
                return { type: "prevent" };
            }
        }
    });
    
    // 状态持久化
    function persistState(ctx: ExtensionContext) {
        ctx.sessionManager.appendCustomEntry("my-extension-state", {
            enabled: state.enabled,
            data: Array.from(state.data.entries()),
        });
    }
    
    function restoreState(ctx: ExtensionContext) {
        const entries = ctx.sessionManager.getBranch();
        for (const entry of entries) {
            if (entry.type === "custom" && entry.customType === "my-extension-state") {
                const savedState = entry.data as ExtensionState;
                state.enabled = savedState.enabled;
                state.data = new Map(savedState.data);
            }
        }
    }
}
```

#### 扩展间通信

```typescript
// 扩展 A：发射事件
pi.events.emit("my:event", { message: "Hello from A" });

// 扩展 B：监听事件
pi.events.on("my:event", (data) => {
    console.log("Received:", data);
});
```

---

## 附录

### A. 关键文件索引

| 模块 | 关键文件 | 职责 |
|------|----------|------|
| ai | [`src/types.ts`](packages/ai/src/types.ts) | 核心类型定义 |
| ai | [`src/stream.ts`](packages/ai/src/stream.ts) | 流式处理入口 |
| ai | [`src/providers/*.ts`](packages/ai/src/providers) | 提供商实现 |
| agent | [`src/agent.ts`](packages/agent/src/agent.ts) | Agent 核心类 |
| agent | [`src/agent-loop.ts`](packages/agent/src/agent-loop.ts) | 代理循环 |
| agent | [`src/types.ts`](packages/agent/src/types.ts) | Agent 类型 |
| coding-agent | [`src/core/agent-session.ts`](packages/coding-agent/src/core/agent-session.ts) | 会话管理 |
| coding-agent | [`src/core/extensions/`](packages/coding-agent/src/core/extensions) | 扩展系统 |
| coding-agent | [`src/core/tools/`](packages/coding-agent/src/core/tools) | 内置工具 |
| mom | [`src/main.ts`](packages/mom/src/main.ts) | 主入口 |
| mom | [`src/agent.ts`](packages/mom/src/agent.ts) | Agent 集成 |
| mom | [`src/slack.ts`](packages/mom/src/slack.ts) | Slack 集成 |
| tui | [`src/tui.ts`](packages/tui/src/tui.ts) | TUI 框架 |
| tui | [`src/component.ts`](packages/tui/src/component.ts) | 组件基类 |

### B. 环境变量参考

| 变量 | 模块 | 说明 |
|------|------|------|
| `ANTHROPIC_API_KEY` | ai | Anthropic API 密钥 |
| `OPENAI_API_KEY` | ai | OpenAI API 密钥 |
| `GEMINI_API_KEY` | ai | Google Gemini API 密钥 |
| `GROQ_API_KEY` | ai | Groq API 密钥 |
| `XAI_API_KEY` | ai | xAI API 密钥 |
| `MISTRAL_API_KEY` | ai | Mistral API 密钥 |
| `MOM_SLACK_APP_TOKEN` | mom | Slack App-Level Token |
| `MOM_SLACK_BOT_TOKEN` | mom | Slack Bot Token |
| `PI_CODING_AGENT_DIR` | coding-agent | 配置目录覆盖 |
| `PI_SKIP_VERSION_CHECK` | coding-agent | 跳过版本检查 |

### C. 常用命令

```bash
# 开发
npm install              # 安装依赖
npm run build            # 构建所有包
npm run check            # 代码检查

# 测试
./test.sh                # 运行测试
npx tsx ../../node_modules/vitest/dist/cli.js --run test/specific.test.ts

# 运行
./pi-test.sh             # 从源码运行 pi

# 发布
npm run release:patch    # Patch 版本
npm run release:minor    # Minor 版本
```

---

*文档生成于 2026-02-13，基于 pi-mono 项目代码库分析*
