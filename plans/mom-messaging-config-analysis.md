# packages/mom 模块分析报告：消息处理与配置部署

## 概述

`packages/mom` 是一个功能完整的 Slack 聊天机器人，集成了 LLM Agent 能力，能够自主管理工具、执行命令、处理文件，并通过事件系统实现定时任务和外部触发。本报告深入分析其消息处理流程、工具系统、配置部署和会话管理机制。

---

## 1. 消息处理流程

### 1.1 整体架构

```mermaid
flowchart TD
    subgraph Slack[Slack Platform]
        SM[Slack Message]
        DM[Direct Message]
        EV[Event Files]
    end
    
    subgraph Mom[mom Core]
        SB[SlackBot - slack.ts]
        CQ[ChannelQueue]
        HD[MomHandler - main.ts]
        AR[AgentRunner - agent.ts]
    end
    
    subgraph Storage[Data Layer]
        LOG[log.jsonl]
        CTX[context.jsonl]
        MEM[MEMORY.md]
        ATT[attachments/]
    end
    
    subgraph Execution[Execution Layer]
        EX[Executor - sandbox.ts]
        DOCKER[Docker Container]
        HOST[Host Machine]
    end
    
    SM --> SB
    DM --> SB
    EV --> SB
    
    SB --> CQ
    CQ --> HD
    HD --> AR
    
    AR --> LOG
    AR --> CTX
    AR --> MEM
    AR --> EX
    
    EX --> DOCKER
    EX --> HOST
```

### 1.2 消息接收到响应的完整流程

#### 入口点：[`main.ts`](../packages/mom/src/main.ts)

1. **启动初始化** (第 293-322 行)
   ```typescript
   // 解析命令行参数
   const parsedArgs = parseArgs();
   
   // 验证环境变量
   if (!MOM_SLACK_APP_TOKEN || !MOM_SLACK_BOT_TOKEN) {
       console.error("Missing env: MOM_SLACK_APP_TOKEN, MOM_SLACK_BOT_TOKEN");
       process.exit(1);
   }
   
   // 验证沙箱配置
   await validateSandbox(sandbox);
   
   // 创建 SlackBot 实例
   const bot = new SlackBotClass(handler, {
       appToken: MOM_SLACK_APP_TOKEN,
       botToken: MOM_SLACK_BOT_TOKEN,
       workingDir,
       store: sharedStore,
   });
   
   // 启动事件监听器
   const eventsWatcher = createEventsWatcher(workingDir, bot);
   eventsWatcher.start();
   ```

2. **SlackContext 适配器** (第 114-230 行)
   
   `createSlackContext` 函数创建了一个上下文适配器，提供：
   - **消息信息**：文本、用户、频道、时间戳、附件
   - **响应方法**：`respond()`, `replaceMessage()`, `respondInThread()`
   - **状态管理**：`setTyping()`, `setWorking()`, `deleteMessage()`
   - **文件上传**：`uploadFile()`

   关键设计模式：
   ```typescript
   // 增量更新机制 - 使用 Promise 队列确保顺序
   let updatePromise = Promise.resolve();
   
   respond: async (text: string, shouldLog = true) => {
       updatePromise = updatePromise.then(async () => {
           accumulatedText = accumulatedText ? `${accumulatedText}\n${text}` : text;
           const displayText = isWorking ? accumulatedText + workingIndicator : accumulatedText;
           
           if (messageTs) {
               await slack.updateMessage(event.channel, messageTs, displayText);
           } else {
               messageTs = await slack.postMessage(event.channel, displayText);
           }
       });
       await updatePromise;
   }
   ```

#### Slack 集成：[`slack.ts`](../packages/mom/src/slack.ts)

1. **事件处理** (第 272-410 行)
   - `app_mention`: 处理频道中的 @提及
   - `message`: 处理 DM 和记录所有消息

2. **消息队列机制**
   ```typescript
   class ChannelQueue {
       private queue: QueuedWork[] = [];
       private processing = false;
   
       enqueue(work: QueuedWork): void {
           this.queue.push(work);
           this.processNext();
       }
   
       private async processNext(): Promise<void> {
           if (this.processing || this.queue.length === 0) return;
           this.processing = true;
           const work = this.queue.shift()!;
           try {
               await work();
           } catch (err) {
               log.logWarning("Queue error", err instanceof Error ? err.message : String(err));
           }
           this.processing = false;
           this.processNext();
       }
   }
   ```

3. **历史回填** (第 529-556 行)
   - 启动时自动回填错过的消息
   - 只回填已有 `log.jsonl` 的频道
   - 增量获取（只获取最新时间戳之后的消息）

### 1.3 上下文构建

#### 双文件设计

| 文件 | 用途 | 内容 |
|------|------|------|
| `log.jsonl` | 消息历史源 | 用户消息 + 机器人响应（无工具结果） |
| `context.jsonl` | LLM 上下文 | 完整对话 + 工具调用 + 工具结果 |

#### 同步机制：[`context.ts`](../packages/mom/src/context.ts)

```typescript
export function syncLogToSessionManager(
    sessionManager: SessionManager,
    channelDir: string,
    excludeSlackTs?: string,
): number {
    // 1. 构建已存在消息的集合（用于去重）
    const existingMessages = new Set<string>();
    for (const entry of sessionManager.getEntries()) {
        // 提取消息文本并标准化
    }
    
    // 2. 读取 log.jsonl 并找出新消息
    const logLines = logContent.trim().split("\n").filter(Boolean);
    const newMessages: Array<{ timestamp: number; message: UserMessage }> = [];
    
    for (const line of logLines) {
        const logMsg: LogMessage = JSON.parse(line);
        // 跳过已存在的消息和机器人消息
        if (existingMessages.has(messageText)) continue;
        if (logMsg.isBot) continue;
        
        newMessages.push({ timestamp: msgTime, message: userMessage });
    }
    
    // 3. 按时间排序并添加到会话
    newMessages.sort((a, b) => a.timestamp - b.timestamp);
    for (const { message } of newMessages) {
        sessionManager.appendMessage(message);
    }
    
    return newMessages.length;
}
```

### 1.4 增量响应机制

#### 消息状态指示器

```typescript
// 在 createSlackContext 中
let isWorking = true;
const workingIndicator = " ...";

// 初始状态：显示 "Thinking..."
await ctx.setTyping(true);

// 工作中：消息后附加 " ..."
const displayText = isWorking ? accumulatedText + workingIndicator : accumulatedText;

// 完成后：移除指示器
await ctx.setWorking(false);
```

#### 消息更新流程

```mermaid
sequenceDiagram
    participant User
    participant Slack
    participant SlackBot
    participant AgentRunner
    participant LLM
    
    User->>Slack: @mom help me with X
    Slack->>SlackBot: app_mention event
    SlackBot->>SlackBot: Log to log.jsonl
    SlackBot->>AgentRunner: handleEvent
    
    AgentRunner->>Slack: Post "Thinking..."
    
    loop Streaming Response
        LLM->>AgentRunner: Text chunk
        AgentRunner->>Slack: Update message with "..."
    end
    
    AgentRunner->>Slack: Final update (no "...")
    AgentRunner->>SlackBot: Log response to log.jsonl
```

---

## 2. 工具系统

### 2.1 可用工具列表

| 工具 | 文件 | 功能描述 |
|------|------|----------|
| `bash` | [`bash.ts`](../packages/mom/src/tools/bash.ts) | 执行 shell 命令 |
| `read` | [`read.ts`](../packages/mom/src/tools/read.ts) | 读取文件内容（支持图片） |
| `write` | [`write.ts`](../packages/mom/src/tools/write.ts) | 创建/覆盖文件 |
| `edit` | [`edit.ts`](../packages/mom/src/tools/edit.ts) | 精确文本替换 |
| `attach` | [`attach.ts`](../packages/mom/src/tools/attach.ts) | 分享文件到 Slack |

### 2.2 工具实现模式

#### 统一接口定义

```typescript
// 来自 @mariozechner/pi-agent-core
interface AgentTool<TSchema> {
    name: string;
    label: string;
    description: string;
    parameters: TSchema;  // TypeBox schema
    execute: (
        toolCallId: string,
        args: InferSchema<TSchema>,
        signal?: AbortSignal
    ) => Promise<ToolResult>;
}
```

#### Bash 工具示例

```typescript
export function createBashTool(executor: Executor): AgentTool<typeof bashSchema> {
    return {
        name: "bash",
        label: "bash",
        description: `Execute a bash command...`,
        parameters: Type.Object({
            label: Type.String({ description: "Brief description..." }),
            command: Type.String({ description: "Bash command to execute" }),
            timeout: Type.Optional(Type.Number({ description: "Timeout in seconds" })),
        }),
        execute: async (_toolCallId, { command, timeout }, signal) => {
            const result = await executor.exec(command, { timeout, signal });
            
            // 输出截断处理
            const truncation = truncateTail(output);
            
            // 超过限制时写入临时文件
            if (totalBytes > DEFAULT_MAX_BYTES) {
                tempFilePath = getTempFilePath();
                tempFileStream = createWriteStream(tempFilePath);
                tempFileStream.write(output);
            }
            
            if (result.code !== 0) {
                throw new Error(`${outputText}\n\nCommand exited with code ${result.code}`);
            }
            
            return { content: [{ type: "text", text: outputText }], details };
        },
    };
}
```

#### 输出截断策略

```typescript
// 默认限制
export const DEFAULT_MAX_LINES = 2000;
export const DEFAULT_MAX_BYTES = 50 * 1024; // 50KB

// 两种截断模式
truncateHead(content)  // 保留开头 - 用于文件读取
truncateTail(content)  // 保留结尾 - 用于命令输出
```

### 2.3 沙箱执行

#### 执行器接口

```typescript
export interface Executor {
    exec(command: string, options?: ExecOptions): Promise<ExecResult>;
    getWorkspacePath(hostPath: string): string;
}

export type SandboxConfig = 
    | { type: "host" } 
    | { type: "docker"; container: string };
```

#### Host 执行器

```typescript
class HostExecutor implements Executor {
    async exec(command: string, options?: ExecOptions): Promise<ExecResult> {
        const shell = process.platform === "win32" ? "cmd" : "sh";
        const shellArgs = process.platform === "win32" ? ["/c"] : ["-c"];
        
        const child = spawn(shell, [...shellArgs, command], {
            detached: true,
            stdio: ["ignore", "pipe", "pipe"],
        });
        
        // 超时处理
        const timeoutHandle = options?.timeout 
            ? setTimeout(() => killProcessTree(child.pid!), options.timeout * 1000)
            : undefined;
        
        // 中止信号处理
        if (options?.signal) {
            options.signal.addEventListener("abort", () => {
                if (child.pid) killProcessTree(child.pid);
            }, { once: true });
        }
        
        // 输出限制（10MB）
        if (stdout.length > 10 * 1024 * 1024) {
            stdout = stdout.slice(0, 10 * 1024 * 1024);
        }
    }
    
    getWorkspacePath(hostPath: string): string {
        return hostPath;  // 主机模式：直接返回原路径
    }
}
```

#### Docker 执行器

```typescript
class DockerExecutor implements Executor {
    constructor(private container: string) {}
    
    async exec(command: string, options?: ExecOptions): Promise<ExecResult> {
        // 包装为 docker exec 命令
        const dockerCmd = `docker exec ${this.container} sh -c ${shellEscape(command)}`;
        const hostExecutor = new HostExecutor();
        return hostExecutor.exec(dockerCmd, options);
    }
    
    getWorkspacePath(_hostPath: string): string {
        return "/workspace";  // Docker 模式：返回容器内路径
    }
}
```

---

## 3. 配置和部署

### 3.1 环境变量配置

| 变量 | 必需 | 描述 |
|------|------|------|
| `MOM_SLACK_APP_TOKEN` | ✓ | Slack App-Level Token (xapp-...) |
| `MOM_SLACK_BOT_TOKEN` | ✓ | Slack Bot Token (xoxb-...) |
| `ANTHROPIC_API_KEY` | 可选 | Anthropic API 密钥 |

### 3.2 命令行参数

```bash
mom [options] <working-directory>

Options:
  --sandbox=host              # 直接在主机执行（不推荐）
  --sandbox=docker:<name>     # 在 Docker 容器中执行（推荐）
  --download <channel-id>     # 下载频道历史
```

### 3.3 Docker 部署方式

#### 容器创建

```bash
# 使用 docker.sh 脚本
./docker.sh create ./data

# 等效的 docker 命令
docker run -d \
  --name mom-sandbox \
  -v $(pwd)/data:/workspace \
  alpine:latest \
  tail -f /dev/null
```

#### 容器管理

```bash
./docker.sh start    # 启动容器
./docker.sh stop     # 停止容器
./docker.sh status   # 查看状态
./docker.sh shell    # 进入容器 shell
./docker.sh remove   # 删除容器
```

#### 验证流程

```typescript
export async function validateSandbox(config: SandboxConfig): Promise<void> {
    if (config.type === "host") return;
    
    // 检查 Docker 是否可用
    await execSimple("docker", ["--version"]);
    
    // 检查容器是否运行
    const result = await execSimple("docker", [
        "inspect", "-f", "{{.State.Running}}", config.container
    ]);
    if (result.trim() !== "true") {
        console.error(`Error: Container '${config.container}' is not running.`);
        process.exit(1);
    }
}
```

### 3.4 认证管理

#### 方式一：环境变量

```bash
export ANTHROPIC_API_KEY=sk-ant-...
```

#### 方式二：OAuth 登录（推荐）

```typescript
// AuthStorage 存储在用户主目录外
const authStorage = new AuthStorage(join(homedir(), ".pi", "mom", "auth.json"));

async function getAnthropicApiKey(authStorage: AuthStorage): Promise<string> {
    const key = await authStorage.getApiKey("anthropic");
    if (!key) {
        throw new Error(
            "No API key found for anthropic.\n\n" +
            "Set an API key environment variable, or use /login..."
        );
    }
    return key;
}
```

### 3.5 数据目录结构

```
./data/                         # 工作目录
├── MEMORY.md                   # 全局记忆（跨频道共享）
├── settings.json               # 设置（压缩、重试等）
├── skills/                     # 全局自定义工具
├── events/                     # 事件文件目录
└── C123ABC/                    # 频道目录
    ├── MEMORY.md               # 频道特定记忆
    ├── log.jsonl               # 完整消息历史
    ├── context.jsonl           # LLM 上下文
    ├── last_prompt.jsonl       # 调试用：最后提示
    ├── attachments/            # 用户分享的文件
    ├── scratch/                # 工作目录
    └── skills/                 # 频道特定工具
```

---

## 4. 会话管理

### 4.1 会话持久化

#### ChannelStore 实现

```typescript
export class ChannelStore {
    private workingDir: string;
    private botToken: string;
    private pendingDownloads: PendingDownload[] = [];
    private recentlyLogged = new Map<string, number>();  // 去重缓存
    
    // 消息日志格式
    async logMessage(channelId: string, message: LoggedMessage): Promise<boolean> {
        // 去重检查
        const dedupeKey = `${channelId}:${message.ts}`;
        if (this.recentlyLogged.has(dedupeKey)) {
            return false;
        }
        
        // 60秒后清理去重缓存
        this.recentlyLogged.set(dedupeKey, Date.now());
        setTimeout(() => this.recentlyLogged.delete(dedupeKey), 60000);
        
        // 追加到 log.jsonl
        const logPath = join(this.getChannelDir(channelId), "log.jsonl");
        const line = `${JSON.stringify(message)}\n`;
        await appendFile(logPath, line, "utf-8");
        return true;
    }
}
```

#### LoggedMessage 格式

```typescript
interface LoggedMessage {
    date: string;        // ISO 8601 日期
    ts: string;          // Slack 时间戳
    user: string;        // 用户 ID 或 "bot"
    userName?: string;   // 用户名
    displayName?: string;
    text: string;
    attachments: Attachment[];
    isBot: boolean;
}
```

### 4.2 上下文压缩

#### 设置管理

```typescript
export interface MomCompactionSettings {
    enabled: boolean;
    reserveTokens: number;     // 默认 16384
    keepRecentTokens: number;  // 默认 20000
}

class MomSettingsManager {
    getCompactionSettings(): MomCompactionSettings {
        return {
            ...DEFAULT_COMPACTION,
            ...this.settings.compaction,
        };
    }
}
```

#### 压缩事件处理

```typescript
// 在 agent.ts 事件订阅中
if (event.type === "auto_compaction_start") {
    log.logInfo(`Auto-compaction started (reason: ${(event as any).reason})`);
    queue.enqueue(() => ctx.respond("_Compacting context..._", false), "compaction start");
}

if (event.type === "auto_compaction_end") {
    if (compEvent.result) {
        log.logInfo(`Auto-compaction complete: ${compEvent.result.tokensBefore} tokens compacted`);
    }
}
```

### 4.3 多频道支持

#### 频道状态管理

```typescript
interface ChannelState {
    running: boolean;
    runner: AgentRunner;
    store: ChannelStore;
    stopRequested: boolean;
    stopMessageTs?: string;
}

const channelStates = new Map<string, ChannelState>();

function getState(channelId: string): ChannelState {
    let state = channelStates.get(channelId);
    if (!state) {
        const channelDir = join(workingDir, channelId);
        state = {
            running: false,
            runner: getOrCreateRunner(sandbox, channelId, channelDir),
            store: new ChannelStore({ workingDir, botToken: MOM_SLACK_BOT_TOKEN! }),
            stopRequested: false,
        };
        channelStates.set(channelId, state);
    }
    return state;
}
```

#### Runner 缓存

```typescript
// 每个频道一个 Runner，持久化跨消息
const channelRunners = new Map<string, AgentRunner>();

export function getOrCreateRunner(
    sandboxConfig: SandboxConfig, 
    channelId: string, 
    channelDir: string
): AgentRunner {
    const existing = channelRunners.get(channelId);
    if (existing) return existing;
    
    const runner = createRunner(sandboxConfig, channelId, channelDir);
    channelRunners.set(channelId, runner);
    return runner;
}
```

---

## 5. 事件系统

### 5.1 事件类型

```typescript
// 立即事件 - 文件创建时触发
interface ImmediateEvent {
    type: "immediate";
    channelId: string;
    text: string;
}

// 一次性事件 - 指定时间触发后删除
interface OneShotEvent {
    type: "one-shot";
    channelId: string;
    text: string;
    at: string;  // ISO 8601 带时区
}

// 周期性事件 - cron 调度
interface PeriodicEvent {
    type: "periodic";
    channelId: string;
    text: string;
    schedule: string;  // cron 语法
    timezone: string;  // IANA 时区
}
```

### 5.2 事件监听器

```typescript
export class EventsWatcher {
    private timers: Map<string, NodeJS.Timeout> = new Map();  // 一次性定时器
    private crons: Map<string, Cron> = new Map();             // cron 任务
    private debounceTimers: Map<string, NodeJS.Timeout> = new Map();
    private watcher: FSWatcher | null = null;
    private knownFiles: Set<string> = new Set();
    
    start(): void {
        // 扫描现有文件
        this.scanExisting();
        
        // 监听文件变化
        this.watcher = watch(this.eventsDir, (_eventType, filename) => {
            if (!filename || !filename.endsWith(".json")) return;
            this.debounce(filename, () => this.handleFileChange(filename));
        });
    }
}
```

### 5.3 事件处理流程

```mermaid
flowchart LR
    subgraph Input[事件输入]
        FILE[创建 JSON 文件]
    end
    
    subgraph Watcher[EventsWatcher]
        WATCH[文件监听]
        PARSE[解析事件]
        SCHEDULE[调度]
    end
    
    subgraph Types[事件类型处理]
        IMM[立即执行]
        ONESHOT[定时器]
        PERIODIC[Cron 任务]
    end
    
    subgraph Output[执行输出]
        EXEC[执行事件]
        DELETE[删除文件]
        ENQUEUE[加入队列]
    end
    
    FILE --> WATCH
    WATCH --> PARSE
    PARSE --> SCHEDULE
    
    SCHEDULE --> IMM
    SCHEDULE --> ONESHOT
    SCHEDULE --> PERIODIC
    
    IMM --> EXEC
    ONESHOT --> EXEC
    PERIODIC --> EXEC
    
    EXEC --> ENQUEUE
    EXEC --> DELETE
```

### 5.4 静默完成机制

```typescript
// 在 agent.ts 中处理 [SILENT] 标记
if (finalText.trim() === "[SILENT]" || finalText.trim().startsWith("[SILENT]")) {
    try {
        await ctx.deleteMessage();
        log.logInfo("Silent response - deleted message and thread");
    } catch (err) {
        log.logWarning("Failed to delete message for silent response", errMsg);
    }
}
```

---

## 6. 最佳实践建议

### 6.1 聊天机器人设计模式

#### 1. 双文件历史管理
- **源文件** (`log.jsonl`): 只追加，永不压缩，作为历史源
- **上下文文件** (`context.jsonl`): 可压缩，包含完整工具结果

#### 2. 增量响应机制
```typescript
// 使用 Promise 队列确保消息顺序
let updatePromise = Promise.resolve();
updatePromise = updatePromise.then(async () => {
    // 更新消息
});
await updatePromise;
```

#### 3. 工作状态指示
- 初始：显示 "Thinking..."
- 工作中：消息后附加 " ..."
- 完成：移除指示器

#### 4. 频道隔离
- 每个频道独立目录
- 独立的会话状态和 Runner
- 独立的内存和工具

### 6.2 安全最佳实践

#### 1. 沙箱隔离
```typescript
// 始终使用 Docker 模式
mom --sandbox=docker:mom-sandbox ./data
```

#### 2. 凭证隔离
- API 密钥存储在工作目录外
- 使用专用 bot 账户
- 只读令牌优先

#### 3. 访问控制
```bash
# 为不同团队运行独立实例
mom --sandbox=docker:mom-general ./data-general
mom --sandbox=docker:mom-exec ./data-exec
```

### 6.3 工具设计模式

#### 1. 统一接口
```typescript
interface AgentTool<TSchema> {
    name: string;
    label: string;
    description: string;
    parameters: TSchema;
    execute: (toolCallId, args, signal?) => Promise<ToolResult>;
}
```

#### 2. 输出截断
- 行数限制：2000 行
- 字节限制：50KB
- 超限时保存到临时文件

#### 3. 中止支持
```typescript
// 所有工具支持 AbortSignal
if (options?.signal?.aborted) {
    throw new Error("Operation aborted");
}
```

### 6.4 事件系统设计

#### 1. 防抖处理
```typescript
private debounce(filename: string, fn: () => void): void {
    const existing = this.debounceTimers.get(filename);
    if (existing) clearTimeout(existing);
    
    this.debounceTimers.set(filename, setTimeout(() => {
        this.debounceTimers.delete(filename);
        fn();
    }, DEBOUNCE_MS));
}
```

#### 2. 队列限制
```typescript
// 每频道最多 5 个待处理事件
if (queue.size() >= 5) {
    log.logWarning(`Event queue full for ${event.channel}, discarding`);
    return false;
}
```

#### 3. 静默完成
- 周期性检查无结果时返回 `[SILENT]`
- 避免频道垃圾信息

### 6.5 可扩展性建议

#### 1. 技能系统
```markdown
---
name: skill-name
description: Short description
---

# Skill Name
Usage instructions...
```

#### 2. 记忆管理
- 全局记忆：跨频道共享
- 频道记忆：特定上下文

#### 3. 上下文压缩
- 保留最近 20000 tokens
- 预留 16384 tokens
- 自动触发压缩

---

## 7. 关键代码引用

| 功能 | 文件 | 关键函数/类 |
|------|------|-------------|
| 主入口 | [`main.ts`](../packages/mom/src/main.ts) | `createSlackContext()`, `handler` |
| Agent 集成 | [`agent.ts`](../packages/mom/src/agent.ts) | `getOrCreateRunner()`, `createRunner()` |
| Slack 集成 | [`slack.ts`](../packages/mom/src/slack.ts) | `SlackBot`, `ChannelQueue` |
| 上下文管理 | [`context.ts`](../packages/mom/src/context.ts) | `syncLogToSessionManager()`, `MomSettingsManager` |
| 消息存储 | [`store.ts`](../packages/mom/src/store.ts) | `ChannelStore` |
| 沙箱执行 | [`sandbox.ts`](../packages/mom/src/sandbox.ts) | `Executor`, `HostExecutor`, `DockerExecutor` |
| 事件系统 | [`events.ts`](../packages/mom/src/events.ts) | `EventsWatcher` |
| Bash 工具 | [`tools/bash.ts`](../packages/mom/src/tools/bash.ts) | `createBashTool()` |
| 读取工具 | [`tools/read.ts`](../packages/mom/src/tools/read.ts) | `createReadTool()` |
| 截断工具 | [`tools/truncate.ts`](../packages/mom/src/tools/truncate.ts) | `truncateHead()`, `truncateTail()` |

---

## 8. 总结

`packages/mom` 展示了一个生产级聊天机器人的完整架构：

1. **消息处理**：双文件设计 + 增量同步 + 队列化处理
2. **工具系统**：统一接口 + 沙箱执行 + 输出截断
3. **配置部署**：Docker 隔离 + 环境变量 + OAuth 认证
4. **会话管理**：频道隔离 + 持久化 + 自动压缩
5. **事件系统**：文件监听 + cron 调度 + 静默完成

这些设计模式和安全实践对于构建类似的企业级聊天机器人具有重要的参考价值。
