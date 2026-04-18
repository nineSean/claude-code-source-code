# 项目调用图

## 目录

- [1. 总体结构](#1-总体结构)
- [2. 总体调用图](#2-总体调用图)
- [3. 启动链](#3-启动链)
- [4. REPL 输入链](#4-repl-输入链)
- [5. `query()` 主循环](#5-query-主循环)
- [6. 工具执行链](#6-工具执行链)
- [7. `commands / skills / plugins / MCP` 装配链](#7-commands--skills--plugins--mcp-装配链)
- [8. tools 装配链](#8-tools-装配链)
- [9. MCP 注入链](#9-mcp-注入链)
- [10. 非交互/SDK 路径：`QueryEngine`](#10-非交互sdk-路径queryengine)
- [11. 关键边界总结](#11-关键边界总结)
- [12. 最短路径记忆法](#12-最短路径记忆法)
- [13. REPL 内部状态装配链](#13-repl-内部状态装配链)
- [14. MCP 深入调用链](#14-mcp-深入调用链)
- [15. AgentTool / 子代理深入调用链](#15-agenttool--子代理深入调用链)
- [16. 一张更完整的深层调用图](#16-一张更完整的深层调用图)
- [17. `services/api/claude.ts` 深入调用链](#17-servicesapiclaudets-深入调用链)
- [18. BashTool + 权限系统 深入调用链](#18-bashtool--权限系统-深入调用链)
- [19. `yoloClassifier` 深入调用链](#19-yoloclassifier-深入调用链)
- [20. `runShellCommand()` 与 Bash 后台任务链](#20-runshellcommand-与-bash-后台任务链)
- [21. 再往下看时，整个项目最深的闭环是什么](#21-再往下看时整个项目最深的闭环是什么)
- [22. slash command 真正落地执行链](#22-slash-command-真正落地执行链)
- [23. `queryLoop` 的 compact / 恢复 / stop hooks 状态机](#23-queryloop-的-compact--恢复--stop-hooks-状态机)
- [24. `StreamingToolExecutor` 深入调用链](#24-streamingtoolexecutor-深入调用链)
- [25. `tasks/LocalShellTask/LocalShellTask.tsx` 深入调用链](#25-taskslocalshelltasklocalshelltasktsx-深入调用链)
- [26. `services/compact/compact.ts` 深入调用链](#26-servicescompactcompactts-深入调用链)
- [27. `services/tools/toolExecution.ts` 深入调用链](#27-servicestoolstoolexecutionts-深入调用链)
- [28. `query/stopHooks.ts` 深入调用链](#28-querystophooksts-深入调用链)
- [29. `services/compact/sessionMemoryCompact.ts` 深入调用链](#29-servicescompactsessionmemorycompactts-深入调用链)
- [30. 开放问题：被引用但未在当前仓库提供实现的链路](#30-开放问题被引用但未在当前仓库提供实现的链路)

## 1. 总体结构

这个项目可以理解成一个以 [`main.tsx`](../main.tsx) 为总入口的大型单体应用。它负责：

- 初始化配置、权限、会话、远程设置、策略限制、插件和技能
- 装配 `commands`、`tools`、`agents`、`mcp`
- 根据启动模式进入交互式 REPL 或非交互/SDK 执行路径

核心枢纽文件：

- [`main.tsx`](../main.tsx)：总入口，负责启动和装配
- [`entrypoints/init.ts`](../entrypoints/init.ts)：初始化环境、配置、网络、遥测
- [`commands.ts`](../commands.ts)：命令注册中心
- [`tools.ts`](../tools.ts)：工具注册中心
- [`screens/REPL.tsx`](../screens/REPL.tsx)：交互主控
- [`utils/handlePromptSubmit.ts`](../utils/handlePromptSubmit.ts)：输入提交调度器
- [`utils/processUserInput/processUserInput.ts`](../utils/processUserInput/processUserInput.ts)：输入解析与消息构造
- [`query.ts`](../query.ts)：模型主循环
- [`services/api/claude.ts`](../services/api/claude.ts)：模型 API 适配层
- [`services/tools/toolOrchestration.ts`](../services/tools/toolOrchestration.ts)：工具批量调度
- [`services/tools/toolExecution.ts`](../services/tools/toolExecution.ts)：单工具执行
- [`Tool.ts`](../Tool.ts)：工具协议与运行时上下文
- [`QueryEngine.ts`](../QueryEngine.ts)：SDK/非交互对话引擎

## 2. 总体调用图

```mermaid
flowchart TD
    A["main.tsx"] --> B["entrypoints/init.ts:init()"]
    A --> C["setup.ts:setup()"]
    A --> D["commands.ts:getCommands()"]
    A --> E["tools.ts:getTools()"]
    A --> F["agents / mcp / plugins / skills 装配"]

    A --> G{"运行模式"}
    G -->|交互模式| H["replLauncher.tsx:launchRepl()"]
    H --> I["screens/REPL.tsx"]
    I --> J["handlePromptSubmit()"]
    J --> K["processUserInput()"]
    K --> L["query()"]

    G -->|非交互/SDK| M["QueryEngine.submitMessage()"]
    M --> K

    L --> N["services/api/claude.ts"]
    N --> O{"assistant 是否返回 tool_use"}
    O -->|否| P["产出 assistant / system / progress 事件"]
    O -->|是| Q["runTools()"]
    Q --> R["runToolUse()"]
    R --> S["tools/* 或 MCP tool"]
    S --> T["tool_result message"]
    T --> L
```

## 3. 启动链

启动链是“进程启动后，怎样把运行时环境装好”的路径。

主调用关系：

```text
main.tsx
-> init()
-> setup()
-> getTools()
-> getCommands()
-> getAgentDefinitionsWithOverrides()
-> 进入 REPL 或 QueryEngine
```

### 3.1 `main.tsx`

[`main.tsx`](../main.tsx) 是总启动入口，负责：

- 提前触发若干启动优化副作用
  - `startMdmRawRead()`
  - `startKeychainPrefetch()`
- 解析 CLI 参数
- 判断交互模式与非交互模式
- 构建 `toolPermissionContext`
- 调 `init()`
- 调 `setup()`
- 加载 commands、agents、tools、MCP、plugins、skills
- 最终进入 `launchRepl(...)` 或 headless/query 路径

### 3.2 `init()`

[`entrypoints/init.ts`](../entrypoints/init.ts) 的 `init()` 负责系统级初始化：

- 启用配置系统 `enableConfigs()`
- 先应用安全环境变量 `applySafeConfigEnvironmentVariables()`
- 应用证书设置 `applyExtraCACertsFromConfig()`
- 配置优雅退出 `setupGracefulShutdown()`
- 初始化第一方事件日志与 GrowthBook
- 初始化 OAuth 账户信息缓存
- 初始化 JetBrains 检测、仓库检测
- 预先建立 remote managed settings / policy limits 的 loading promise
- 配置 mTLS 与全局 HTTP agent
- 在远端模式下初始化 upstream proxy
- 准备 Windows shell
- 注册 LSP cleanup、team cleanup
- 初始化 scratchpad 目录

这里的职责边界很明确：`init()` 不做业务流程推进，只做“环境和基础设施准备”。

### 3.3 `setup()`

`setup()` 在 `main.tsx` 里动态导入自 [`setup.ts`](../setup.ts)，其职责偏向会话级准备：

- 根据当前 cwd / worktree 调整工作目录
- 初始化与会话相关的状态
- 某些模式下初始化消息通道、tmux、remote session 等

`main.tsx` 中的一个关键优化是：

- 先启动 `setupPromise`
- 并行触发 `getCommands(preSetupCwd)`
- 并行触发 `getAgentDefinitionsWithOverrides(preSetupCwd)`
- 最后 `await setupPromise` 后再统一 `Promise.all(...)`

这说明启动期已经做了明显的性能导向拆分。

### 3.4 启动阶段的装配结果

启动链的最终产物主要有四类：

- `commands`
- `tools`
- `agentDefinitions`
- `mcpClients / mcp commands / mcp tools / mcp resources`

这些对象后面会贯穿到 REPL、`processUserInput()`、`query()`、Tool runtime 全流程。

## 4. REPL 输入链

这一条回答“用户在终端里敲一段文本之后，系统怎么把它变成一次模型回合”。

### 4.1 时序图

```mermaid
sequenceDiagram
    participant U as 用户
    participant R as REPL
    participant H as handlePromptSubmit
    participant P as processUserInput
    participant Q as query
    participant A as Claude API
    participant T as Tool Runtime

    U->>R: 输入 prompt 或 slash command
    R->>H: handlePromptSubmit(...)
    H->>P: processUserInput(...)
    P-->>H: messages / shouldQuery / allowedTools / model / effort
    H->>R: onQuery(...)
    R->>Q: query(...)
    Q->>A: 发起流式请求
    A-->>Q: assistant delta / tool_use / stop
    Q->>T: runTools(...)
    T-->>Q: tool_result
    Q-->>R: stream events / messages
    R-->>U: 渲染输出
```

### 4.2 `launchRepl()`

[`replLauncher.tsx`](../replLauncher.tsx) 的 `launchRepl(...)` 很薄，只做两件事：

- 动态导入 `App`
- 动态导入 `REPL`

然后通过 `renderAndRun(...)` 挂到 Ink 根节点上。

也就是说，REPL 真正复杂的行为基本都在 [`screens/REPL.tsx`](../screens/REPL.tsx)。

### 4.3 `REPL.tsx`

[`screens/REPL.tsx`](../screens/REPL.tsx) 是交互模式总控，主要负责：

- 维护消息列表、输入状态、焦点、通知、队列、权限、MCP、background tasks
- 组装 `toolUseContext`
- 在提交输入时调 `handlePromptSubmit(...)`
- 在真正发起模型回合时调 `query(...)`
- 监听 query 流式事件并更新 UI

可以把它理解成“会话运行时壳层”。

### 4.4 `handlePromptSubmit()`

[`utils/handlePromptSubmit.ts`](../utils/handlePromptSubmit.ts#L120) 的职责是提交调度，而不是语义解析。

它做的关键事情：

- 给本次提交加 guard，避免并发重入
- 处理 `queuedCommands`
- 遍历每个待执行输入，统一调用 `processUserInput(...)`
- 合并本轮新消息 `newMessages`
- 收集：
  - `shouldQuery`
  - `allowedTools`
  - `model`
  - `effort`
  - `nextInput`
- 如需查询，则调用 `onQuery(...)`

这里的边界很重要：

- `handlePromptSubmit()` 决定“本轮要不要发起 query”
- `processUserInput()` 决定“怎么把用户输入翻成消息”

### 4.5 `processUserInput()`

[`utils/processUserInput/processUserInput.ts`](../utils/processUserInput/processUserInput.ts#L85) 是输入语义处理中心。

它的输出结构是：

- `messages`
- `shouldQuery`
- `allowedTools`
- `model`
- `effort`
- `resultText`
- `nextInput`
- `submitNextInput`

真正的分流发生在 `processUserInputBase(...)`：
[`utils/processUserInput/processUserInput.ts`](../utils/processUserInput/processUserInput.ts#L281)

这个阶段会处理：

- prompt 文本
- slash command
- pasted contents
- 图片缩放与存储
- IDE selection
- attachments
- hooks
- bridge 模式中的输入特殊规则

### 4.6 slash command 分支

关键判断点：
[`utils/processUserInput/processUserInput.ts`](../utils/processUserInput/processUserInput.ts#L430)

逻辑是：

```text
inputString
-> parseSlashCommand(...)
-> findCommand(commandName, context.options.commands)
-> 如果命中命令，走命令处理分支
-> 否则走普通文本处理分支
```

这里说明一件重要的事：slash command 本质上是从“当前已装配好的 commands 列表”里匹配出来的，而不是只扫描 `commands/` 目录。

### 4.7 普通文本分支

普通文本最终进入：
[`utils/processUserInput/processTextPrompt.ts`](../utils/processUserInput/processTextPrompt.ts#L19)

它负责把文本输入和附件打包成标准消息对象，供后面的 `query(...)` 使用。

### 4.8 `onQuery(...)`

[`screens/REPL.tsx`](../screens/REPL.tsx#L2855) 里的 `onQuery(...)` 是 REPL 到 query 主循环的桥接层。

它会在调用 `query(...)` 之前准备：

- 最新 tools
- 最新 mcp clients
- `getSystemPrompt(...)`
- `getUserContext()`
- `getSystemContext()`
- `buildEffectiveSystemPrompt(...)`

然后进入：

- [`screens/REPL.tsx`](../screens/REPL.tsx#L2793)
- `for await (const event of query(...))`

也就是：REPL 本身不执行模型循环，它只是消费 `query()` 产生的流式事件。

## 5. `query()` 主循环

这一条是整个项目最核心的执行链。

### 5.1 总体结构图

```mermaid
flowchart TD
    A["query()"] --> B["queryLoop()"]
    B --> C["buildQueryConfig()"]
    C --> D["normalizeMessagesForAPI() / system prompt / user context"]
    D --> E["services/api/claude.ts:queryModelWithStreaming()"]
    E --> F{"流中是否出现 tool_use"}
    F -->|否| G["输出 assistant / progress / stop"]
    F -->|是| H["runTools()"]
    H --> I["runToolUse()"]
    I --> J["具体 Tool / MCP Tool"]
    J --> K["tool_result message"]
    K --> B
```

### 5.2 `query()`

[`query.ts`](../query.ts#L219) 的 `query()` 是一个外层异步生成器。

它的职责较薄：

- 建立 `consumedCommandUuids`
- 调用 `queryLoop(...)`
- 正常结束后发送命令生命周期完成通知

### 5.3 `queryLoop()`

[`query.ts`](../query.ts#L241) 的 `queryLoop()` 才是真正的状态机。

它维护的重要状态包括：

- `messages`
- `toolUseContext`
- `autoCompactTracking`
- `maxOutputTokensRecoveryCount`
- `hasAttemptedReactiveCompact`
- `pendingToolUseSummary`
- `stopHookActive`
- `turnCount`
- `transition`

每一轮大概按这个顺序推进：

1. 基于当前上下文构建 query 配置 `buildQueryConfig()`
2. 准备要发给 API 的消息、工具、system prompt
3. 调用流式 API
4. 解析模型流式输出
5. 如果没有工具调用，继续输出 assistant 消息并根据 stop reason 结束或继续
6. 如果出现 `tool_use`，则执行工具
7. 把 `tool_result` 加回 `messages`
8. 再进入下一轮 query

### 5.4 `buildQueryConfig()`

`query.ts` 中调用了 `buildQueryConfig()`，它的角色是把当前运行时状态折叠成一次“可执行 query 配置”，例如：

- 当前模型
- token budget
- compact 策略
- 继续条件
- hook / stop hook 配置

所以 `queryLoop()` 是运行时状态机，`buildQueryConfig()` 是状态机读配置的一层抽象。

### 5.5 API 层：`services/api/claude.ts`

[`services/api/claude.ts`](../services/api/claude.ts) 是模型协议适配层，不直接负责业务推进。

关键职责：

- `toolToAPISchema(...)`
  - 把内部 `Tool` 类型转成 API 可识别 schema
- `normalizeMessagesForAPI(...)`
  - 把内部消息对象转成 API 请求结构
- 根据 model、betas、effort、thinking、cache 等构造参数
- 通过 `withRetry(...)` 包装请求和重试/fallback
- 将流式响应标准化回内部事件

关键入口：

- `queryModelWithStreaming(...)`
  [`services/api/claude.ts`](../services/api/claude.ts#L752)

重试/fallback 关键点：

- `withRetry(...)`
  [`services/api/claude.ts`](../services/api/claude.ts#L843)

这里的职责边界可以概括为：

- `query.ts`：决定“何时调模型、何时执行工具、消息如何推进”
- `claude.ts`：决定“请求怎么发、参数长什么样、流怎么读、失败怎么重试”

## 6. 工具执行链

工具执行是 query 主循环里的一个子状态机。

### 6.1 `runTools()`

当 assistant 消息里出现 `tool_use` block 时，`query.ts` 会调用：

- [`services/tools/toolOrchestration.ts`](../services/tools/toolOrchestration.ts#L19)

调用关系：

```text
query()
-> runTools(toolUseBlocks, assistantMessages, canUseTool, toolUseContext)
-> partitionToolCalls(...)
-> runToolsConcurrently(...) 或 runToolsSerially(...)
-> runToolUse(...)
```

### 6.2 `partitionToolCalls(...)`

`toolOrchestration.ts` 先会对工具调用分批：

- 连续只读、可并发的工具放一组
- 非只读或不安全并发的工具单独串行跑

判定依据是：

- 先通过 `findToolByName(...)` 找到对应 Tool
- 再校验 input schema
- 再调用该 Tool 的 `isConcurrencySafe(...)`

这一步很关键，因为它决定工具层是否能并发提速。

### 6.3 并发和串行两种执行方式

`runTools(...)` 内部分成两条路径：

- `runToolsConcurrently(...)`
- `runToolsSerially(...)`

并发路径：

- 适合 read-only 或显式允许并发的工具
- 通过 `all(...)` 控制并发度
- 并发度默认取环境变量 `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY`，默认 10

串行路径：

- 对上下文修改敏感
- 每个工具执行后立即更新 `ToolUseContext`
- 确保后一个工具看到前一个工具的副作用

### 6.4 `runToolUse()`

单个工具执行落在：

- [`services/tools/toolExecution.ts`](../services/tools/toolExecution.ts)

它的职责非常重，基本就是工具系统的执行内核：

- 根据 name 定位具体 Tool：`findToolByName(...)`
- 做权限检查：`canUseTool(...)`
- 执行 pre-tool hooks / post-tool hooks
- 处理 tool progress
- 真正调用具体工具
- 统一格式化错误
- 记录 telemetry、duration、OTel span
- 产出标准 `tool_result` message

也就是说：

- `toolOrchestration.ts` 负责调度
- `toolExecution.ts` 负责执行

### 6.5 `Tool.ts` 和 `ToolUseContext`

[`Tool.ts`](../Tool.ts) 定义了工具系统的通用契约。

最关键的是 `ToolUseContext`，里面装着工具执行所需的完整运行时：

- `commands`
- `tools`
- `mcpClients`
- `mcpResources`
- `agentDefinitions`
- `abortController`
- `readFileState`
- `getAppState()` / `setAppState()`
- `setToolJSX`
- `appendSystemMessage`
- `addNotification`
- `messages`
- `fileReadingLimits`
- `globLimits`
- attribution、file history、compact、SDK status 等回调

这也是为什么工具不只是“纯函数”，而是 deeply integrated 到整个应用状态里。

### 6.6 具体工具实现

工具实现分布在 `tools/*` 目录，例如：

- `BashTool`
- `FileReadTool`
- `FileEditTool`
- `FileWriteTool`
- `SkillTool`
- `AgentTool`
- `WebFetchTool`
- `TodoWriteTool`
- `ListMcpResourcesTool`
- `ReadMcpResourceTool`

这些工具统一由 [`tools.ts`](../tools.ts) 注册，再由 `query -> runTools -> runToolUse` 调用。

## 7. `commands / skills / plugins / MCP` 装配链

这一条关注的是“能力注册表如何生成”，而不是一次具体会话如何推进。

### 7.1 commands 装配总览

核心流程：

```text
commands.ts
-> COMMANDS()
-> getSkills(cwd)
-> getPluginCommands()
-> getWorkflowCommands(cwd)
-> loadAllCommands(cwd)
-> getCommands(cwd)
```

### 7.2 `COMMANDS()`

[`commands.ts`](../commands.ts) 顶部静态导入了大量 `commands/*`，比如：

- `help`
- `config`
- `context`
- `mcp`
- `permissions`
- `plan`
- `tasks`
- `skills`
- `plugin`
- `review`
- `session`

这些命令组成内建命令表 `COMMANDS()`。

同时这里还夹着大量 feature-gated 命令，比如：

- `assistant`
- `bridge`
- `voice`
- `fork`
- `buddy`
- `workflows`

所以 `COMMANDS()` 不是简单的固定列表，而是“固定导入 + feature gate 裁剪”的结果。

### 7.3 `getSkills(cwd)`

`getSkills(cwd)` 会从多个来源装配 skill 型命令：

- `getSkillDirCommands(cwd)`
- `getPluginSkills()`
- `getBundledSkills()`
- `getBuiltinPluginSkillCommands()`

这说明在这个项目里，skill 本质上也是 `Command`，只是来源不同、用途不同。

### 7.4 `loadAllCommands(cwd)`

关键位置：
[`commands.ts`](../commands.ts#L449)

它会把这些来源统一合并：

- bundled skills
- builtin plugin skills
- skill dir commands
- workflow commands
- plugin commands
- plugin skills
- builtin commands

这是完整命令装配的总汇点。

### 7.5 `getCommands(cwd)`

关键位置：
[`commands.ts`](../commands.ts#L476)

`getCommands(cwd)` 在 `loadAllCommands(cwd)` 基础上继续做：

- `meetsAvailabilityRequirement(...)`
  - 按账号/提供商过滤命令可见性
- `isCommandEnabled(...)`
  - 按命令自身开关过滤
- 注入 `dynamicSkills`
- 去重
- 把 dynamic skills 插到 builtin commands 之前

所以，运行时看到的 `context.options.commands` 是一个多来源、按策略过滤、带动态注入的命令列表。

### 7.6 面向 `SkillTool` 的 skill 子集

两个关键函数：

- `getSkillToolCommands(...)`
  [`commands.ts`](../commands.ts#L563)
- `getSlashCommandToolSkills(...)`
  [`commands.ts`](../commands.ts#L586)

它们都是在总命令表上做子集过滤，只是用途不同：

- 给 `SkillTool` 暴露可模型调用的 prompt 型能力
- 给 slash command 体系暴露 skill 型命令

所以 skill 不是一套平行协议，而是建立在命令系统之上的二次筛选。

## 8. tools 装配链

工具系统和命令系统相互配合，但装配过程是独立的。

### 8.1 `getAllBaseTools()`

[`tools.ts`](../tools.ts) 的 `getAllBaseTools()` 是工具注册总表。

这里会收集：

- `AgentTool`
- `BashTool`
- `FileReadTool`
- `FileEditTool`
- `FileWriteTool`
- `NotebookEditTool`
- `WebFetchTool`
- `WebSearchTool`
- `SkillTool`
- `TodoWriteTool`
- `AskUserQuestionTool`
- `Task*` 工具
- `LSPTool`
- `ListMcpResourcesTool`
- `ReadMcpResourceTool`
- 若干 feature-gated 工具

### 8.2 `getTools(permissionContext)`

`getTools(...)` 基于 `getAllBaseTools()` 做运行时过滤：

- simple mode 限制工具集
- deny rules 过滤
- REPL mode 下隐藏 primitive tools
- `tool.isEnabled()` 过滤

所以 `getTools(...)` 返回的是“当前权限和模式下真正可用的 built-in tools”。

### 8.3 `assembleToolPool(...)`

当需要同时使用 built-in tools 和 MCP tools 时，会走：

- `assembleToolPool(permissionContext, mcpTools)`

它做三件事：

- 先取 built-in tools
- 再过滤 MCP tools
- 按名称排序并去重，built-in 优先

这就是完整工具池的装配总入口。

## 9. MCP 注入链

虽然本文没有把 `services/mcp/*` 每个子文件逐个展开，但主调用入口已经足够说明 MCP 的地位。

在 [`main.tsx`](../main.tsx) 中，MCP 相关能力会注入三类对象：

- MCP tools
- MCP commands
- MCP resources

其运行时表现是：

- MCP tools 进入 `assembleToolPool(...)`
- MCP commands 进入 `getCommands(...)` 的结果集
- MCP resources 通过
  - `ListMcpResourcesTool`
  - `ReadMcpResourceTool`
  暴露给模型和界面

因此 MCP 不是外围插件，而是主调用链中的一等公民。

## 10. 非交互/SDK 路径：`QueryEngine`

除了 REPL 交互路径，项目还有一条 headless/SDK 路径。

主链路：

```text
QueryEngine.submitMessage()
-> processUserInput(...)
-> query(...)
-> runTools(...)
-> 维护 mutableMessages / usage / permissionDenials / readFileState
```

关键文件：

- [`QueryEngine.ts`](../QueryEngine.ts)

`QueryEngine` 的定位是：

- 把 query 会话包装成一个可复用的类
- 在没有 REPL UI 的情况下，维持消息、文件缓存、usage、权限拒绝记录
- 让 SDK / headless 模式也走同一套核心执行链

所以它并没有重写 query 逻辑，而是复用了：

- `processUserInput(...)`
- `query(...)`

这说明项目核心逻辑被设计成“UI 层可替换，执行层复用”。

## 11. 关键边界总结

如果只记住最重要的职责分层，可以记这几个边界：

- `main.tsx`
  - 启动、装配、模式分流
- `REPL.tsx`
  - 交互壳层，管理会话 UI 和状态
- `handlePromptSubmit.ts`
  - 提交调度
- `processUserInput.ts`
  - 输入语义解析与消息构造
- `query.ts`
  - 多轮对话状态机
- `services/api/claude.ts`
  - 模型协议适配层
- `toolOrchestration.ts`
  - 多工具调度
- `toolExecution.ts`
  - 单工具执行
- `commands.ts`
  - 命令装配中心
- `tools.ts`
  - 工具装配中心
- `Tool.ts`
  - 工具系统公共契约

## 12. 最短路径记忆法

如果你只是想先记住一条最核心的调用链，可以记这一句：

```text
main.tsx
-> REPL
-> handlePromptSubmit
-> processUserInput
-> query
-> services/api/claude.ts
-> toolOrchestration
-> toolExecution
-> tools/*
-> tool_result
-> query
```

而能力装配则是另一条独立主线：

```text
main.tsx
-> commands.ts:getCommands()
-> tools.ts:getTools()/assembleToolPool()
-> agents / plugins / skills / MCP
-> 注入 REPL 与 query 运行时
```

## 13. REPL 内部状态装配链

上一节的 REPL 输入链只覆盖了“提交一次输入之后怎么走”。这一节继续往前追，回答：

- `REPL.tsx` 在提交之前，怎么把 commands、tools、mcp、remote、队列这些状态装配起来
- 哪些 hooks 是“会话基础设施”
- `getToolUseContext(...)` 是怎么把整个运行时打包给 `processUserInput()` 和 `query()`

### 13.1 装配顺序

在 [`screens/REPL.tsx`](../screens/REPL.tsx) 里，核心装配顺序大致是：

```text
initialMcpClients + appState.mcp.clients
-> useMergedClients()

localTools + initialTools + appState.mcp.tools
-> useMergedTools()
-> 如有 mainThreadAgentDefinition，再 resolveAgentTools()

localCommands + plugin commands + mcp commands
-> useMergedCommands()
-> 如 disableSlashCommands，则清空

以上结果
-> getToolUseContext()
-> handlePromptSubmit() / onQuery()
```

对应关键点：

- `useMergedClients(...)`
  [`hooks/useMergedClients.ts`](../hooks/useMergedClients.ts)
- `useMergedTools(...)`
  [`hooks/useMergedTools.ts`](../hooks/useMergedTools.ts)
- `useMergedCommands(...)`
  [`hooks/useMergedCommands.ts`](../hooks/useMergedCommands.ts)

### 13.2 `useMergedTools(...)`

`useMergedTools(...)` 的职责非常清晰：

```text
initialTools
+ dynamic mcpTools
+ permissionContext
-> assembleToolPool(...)
-> mergeAndFilterTools(...)
```

其中：

- `assembleToolPool(...)` 负责把 built-in tools 和 MCP tools 合并
- `mergeAndFilterTools(...)` 负责把初始化时传入的额外 tools 再叠加上去，并按当前模式做过滤

这意味着 REPL 使用的是一份“会随 MCP 动态连接实时变化的工具池”，而不是启动时的静态快照。

### 13.3 `useMergedCommands(...)`

命令的合并比工具简单很多：

```text
initialCommands + mcpCommands
-> uniqBy(name)
```

但它仍然是运行时动态的，因为：

- plugin commands 会变
- MCP commands 会随连接结果进入状态
- `disableSlashCommands` 可以最终把它整体屏蔽掉

### 13.4 `useMergedClients(...)`

客户端合并也很简单：

```text
initialClients + appState.mcp.clients
-> uniqBy(name)
```

它的意义主要是：

- 启动期就有一批初始客户端
- 运行时 `useManageMCPConnections()` 会继续往 `appState.mcp.clients` 填充连接状态
- REPL 再统一拿到一份最新客户端视图

### 13.5 `getToolUseContext(...)`

[`screens/REPL.tsx`](../screens/REPL.tsx#L2392) 的 `getToolUseContext(...)` 是 REPL 内部最关键的桥梁函数之一。

它负责把“当前完整运行时”打包成一个 `ProcessUserInputContext` / `ToolUseContext`，供：

- `processUserInput(...)`
- `query(...)`
- 工具执行链

它做了几个重要设计：

1. 不直接闭包捕获旧状态，而是 `store.getState()` 动态读取
2. `computeTools()` 每次现算
3. `mcpClients`、`mcpResources`、`agentDefinitions` 都从最新 store 拼装
4. `refreshTools()` 再暴露回去，支持 mid-query 工具列表更新

所以 `getToolUseContext(...)` 的本质是：

```text
React UI state
+ store state
+ 动态 MCP 状态
+ 权限状态
+ 当前消息
-> ToolUseContext
```

### 13.6 REPL 内的“基础设施 hooks”

`REPL.tsx` 中除了 query 相关逻辑，还挂了很多基础设施型 hooks。比较关键的有：

- `useManagePlugins(...)`
  - 管理插件加载与安装
- `useSwarmInitialization(...)`
  - 初始化 swarm / teammate 上下文
- `useRemoteSession(...)`
  - 远端 session transport
- `useDirectConnect(...)`
  - direct connect transport
- `useSSHSession(...)`
  - SSH 远程 transport
- `useQueueProcessor(...)`
  - 处理排队命令
- `useInboxPoller(...)`
  - 轮询 inbox / mailbox
- `useMailboxBridge(...)`
  - 把 mailbox 消息桥接成新 prompt
- `useScheduledTasks(...)`
  - 调度 cron / scheduled tasks

这里能看出 REPL 的定位：它不是单纯渲染组件，而是整个“交互态会话内核”。

### 13.7 `useQueueProcessor(...)`、`handleIncomingPrompt(...)`、`useMailboxBridge(...)`

三者共同构成“非键盘输入进入 query”的链路：

```text
队列中的 queuedCommands
-> useQueueProcessor(...)
-> executeQueuedInput
-> handlePromptSubmit(...)

mailbox / teammate / task / scheduled prompt
-> handleIncomingPrompt(...)
-> onQuery(...)
-> query(...)
```

也就是说，用户键盘输入只是 REPL 的一个来源，系统内部的很多自动事件最终也会汇合到同一条 `onQuery -> query` 主链。

## 14. MCP 深入调用链

这一节只聚焦 MCP，回答三个问题：

- 配置从哪来
- 连接是怎么建立和维护的
- tools / commands / resources 是怎么注入到系统里的

### 14.1 MCP 总图

```mermaid
flowchart TD
    A["main.tsx / useManageMCPConnections"] --> B["services/mcp/config.ts:getClaudeCodeMcpConfigs()"]
    A --> C["services/mcp/claudeai.ts:fetchClaudeAIMcpConfigsIfEligible()"]
    B --> D["合并 enterprise/user/project/local/plugin/dynamic 配置"]
    C --> E["claude.ai connectors"]
    D --> F["去重 / 策略过滤 / disabled 处理"]
    E --> F
    F --> G["services/mcp/client.ts:getMcpToolsCommandsAndResources()"]
    G --> H["connectToServer()"]
    H --> I["fetchToolsForClient()"]
    H --> J["fetchCommandsForClient()"]
    H --> K["fetchResourcesForClient()"]
    I --> L["注入 appState.mcp.tools"]
    J --> M["注入 appState.mcp.commands"]
    K --> N["注入 appState.mcp.resources"]
    K --> O["必要时附加 List/ReadMcpResourceTool"]
    L --> P["REPL/useMergedTools"]
    M --> Q["REPL/useMergedCommands"]
    N --> R["ToolUseContext.options.mcpResources"]
```

### 14.2 配置来源：`getClaudeCodeMcpConfigs()`

关键入口：

- [`services/mcp/config.ts`](../services/mcp/config.ts#L1071)

它会按 scope 拉取配置：

- enterprise
- user
- project
- local
- plugin
- dynamic servers

其中有几条重要规则：

1. 如果存在 enterprise MCP config，则它拥有排他控制权
2. 如果 policy 锁定为 plugin-only，则 user/project/local 会被抑制
3. project servers 只有 approved 才会进入
4. plugin MCP servers 会和手工配置做内容级去重，而不是只按名字去重
5. 最终再统一做 policy filtering

所以 `getClaudeCodeMcpConfigs()` 的角色不是“读一个文件”，而是“生成 Claude Code 自身允许的 MCP 配置视图”。

### 14.3 `getAllMcpConfigs()`

如果需要包括 claude.ai connectors 的完整视图，则会走：

- `getAllMcpConfigs()`

它会：

- 并行启动 `fetchClaudeAIMcpConfigsIfEligible()`
- 先拿 `getClaudeCodeMcpConfigs()`
- 再把 claude.ai servers 叠上来
- 再做 claude.ai vs manual server 的内容级去重

这说明 claude.ai connectors 在架构上属于“额外一层低优先级来源”。

### 14.4 `main.tsx` 中的 MCP 启动策略

在 [`main.tsx`](../main.tsx#L1788) 附近，MCP 启动策略分成两部分：

1. 提前异步 kick off
   - `claudeaiConfigPromise`
   - `mcpConfigPromise`
2. 但不在最早阶段立刻 `prefetchAllMcpResources(...)`
   - 资源预取会延后到 trust dialog 之后

这样做的目的很明显：

- 尽早并行文件读取和网络请求
- 但把真正连接与资源加载延后到信任边界之后

### 14.5 headless 路径里的 MCP 连接

在非交互/headless 模式下，`main.tsx` 里有一个 `connectMcpBatch(...)`：

- 先把服务器以 `pending` 状态写入 `headlessStore`
- 然后调用 `getMcpToolsCommandsAndResources(...)`
- 每个 server 连接完成后，把返回的 `client/tools/commands` 合并回 store

也就是说 headless 模式下 MCP 不是另起一套逻辑，而是把连接结果直接写回 headless store。

### 14.6 `getMcpToolsCommandsAndResources(...)`

关键入口：

- [`services/mcp/client.ts`](../services/mcp/client.ts#L2226)

这是真正的 MCP 接入核心。

它会：

1. 拿到所有 config entries
2. 把 disabled servers 单独标记为 `disabled`
3. 按是否 local server 分组
   - local servers：较低并发
   - remote servers：较高并发
4. 对每个 server 执行 `processServer(...)`

而 `processServer(...)` 会继续做：

- 跳过 cached needs-auth 的 server
- `connectToServer(...)`
- 如果不是 `connected`，按 `needs-auth` / `failed` 等状态回传
- 如果成功连接：
  - `fetchToolsForClient(client)`
  - `fetchCommandsForClient(client)`
  - `fetchMcpSkillsForClient(client)`，若启用
  - `fetchResourcesForClient(client)`，若支持 resources
- 如果某个 server 支持 resources，并且全局还没加过资源工具，则把
  - `ListMcpResourcesTool`
  - `ReadMcpResourceTool`
  一并塞进 tools

这一步非常关键，因为它说明：

- MCP resource 工具不是每个 server 都各带一份
- 而是在“系统首次发现支持 resources 的 server 时”统一注入一次

### 14.7 `prefetchAllMcpResources(...)`

`prefetchAllMcpResources(...)` 是个包装器，它内部还是调用 `getMcpToolsCommandsAndResources(...)`，只是把所有结果聚合起来，最后 resolve：

- `clients`
- `tools`
- `commands`

它更像“启动期预热器”，不是新的连接实现。

### 14.8 交互态的连接管理：`MCPConnectionManager` + `useManageMCPConnections()`

REPL 交互态下，MCP 的主入口不是 `main.tsx`，而是：

- [`services/mcp/MCPConnectionManager.tsx`](../services/mcp/MCPConnectionManager.tsx)
- [`services/mcp/useManageMCPConnections.ts`](../services/mcp/useManageMCPConnections.ts)

`MCPConnectionManager` 本身只是个 Provider，把：

- `reconnectMcpServer`
- `toggleMcpServer`

挂到 context 里。

真正重活都在 `useManageMCPConnections()`。

### 14.9 `useManageMCPConnections()` 的两阶段连接

`useManageMCPConnections()` 里有两个关键 effect。

第一阶段，初始化 pending 状态：

- `getClaudeCodeMcpConfigs(dynamicMcpConfig)`
- 根据当前配置把 server 放进 `appState.mcp.clients`
- stale 的 plugin servers 会被清理掉

第二阶段，真正连接：

1. Phase 1：连 Claude Code configs
   - `getClaudeCodeMcpConfigs(dynamicMcpConfig, claudeaiPromise)`
   - `getMcpToolsCommandsAndResources(onConnectionAttempt, enabledConfigs)`
2. Phase 2：等 claude.ai configs
   - `fetchClaudeAIMcpConfigsIfEligible()`
   - policy filtering
   - 和 manual configs 去重
   - 把 claude.ai servers 先写成 `pending`
   - 再调用 `getMcpToolsCommandsAndResources(...)`

所以交互态的 MCP 是一个明显的“双阶段渐进加载”模型：

- 先快的本地/Claude Code 配置
- 再慢的 claude.ai connectors

### 14.10 MCP 怎么进入 REPL 和 query

最终 MCP 结果会进入 app state：

- `appState.mcp.clients`
- `appState.mcp.tools`
- `appState.mcp.commands`
- `appState.mcp.resources`

然后通过：

- `useMergedClients(...)`
- `useMergedTools(...)`
- `useMergedCommands(...)`
- `getToolUseContext(...).options.mcpResources`

进入 REPL 和 query 主循环。

所以 MCP 并不是“工具系统外的一条旁路”，而是“不断更新 appState，再被 REPL/tool runtime 吸收”的主路径成员。

## 15. AgentTool / 子代理深入调用链

这一节回答：

- `AgentTool` 是怎么决定一个子代理该怎么跑的
- `runAgent()` 如何复用主 query 链
- 后台 agent 与恢复是如何实现的

### 15.1 AgentTool 总图

```mermaid
flowchart TD
    A["AgentTool.call()"] --> B["选择 selectedAgent / fork path / teammate path"]
    B --> C["resolveAgentTools()"]
    C --> D["组装 worker tool pool"]
    D --> E{"sync 还是 async"}
    E -->|sync| F["runAgent()"]
    E -->|async| G["registerAsyncAgent()"]
    G --> H["runAsyncAgentLifecycle()"]
    H --> F
    F --> I["createSubagentContext()"]
    I --> J["query()"]
    J --> K["子代理 tools / MCP / hooks"]
    K --> L["sidechain transcript / metadata / progress"]
    L --> M["finalizeAgentTool()"]
    M --> N["同步结果或后台任务结果"]
```

### 15.2 `AgentTool.call()`

入口：

- [`tools/AgentTool/AgentTool.tsx`](../tools/AgentTool/AgentTool.tsx)

`AgentTool.call()` 是总入口，首先做的是“分流”而不是“执行”。

它会依次判断：

1. 是否是 team spawn
2. 是否是 fork path
3. 选中哪个 `selectedAgent`
4. 是否后台运行 `shouldRunAsync`
5. 是否启用 worktree isolation

然后才准备 `runAgentParams`。

### 15.3 `resolveAgentTools(...)`

关键函数：

- [`tools/AgentTool/agentToolUtils.ts`](../tools/AgentTool/agentToolUtils.ts#L122)

它负责把 agent frontmatter / definition 里的：

- `tools`
- `disallowedTools`
- `permissionMode`

解析成真正可用工具集。

其逻辑是：

1. 先基于 `filterToolsForAgent(...)` 过滤当前可见工具
2. 再按 `disallowedTools` 去掉明确禁用项
3. 如果 `tools` 是 `undefined` 或 `['*']`，则允许全部剩余工具
4. 否则逐个解析 tool spec，只保留有效工具
5. 如果 spec 里有 `Agent(...)` 规则，则同时抽取 `allowedAgentTypes`

因此 `resolveAgentTools(...)` 的定位是：

- 从“全量可见工具池”
- 变成“该 agent 真正允许使用的工具子集”

### 15.4 `AgentTool.call()` 如何准备 worker tool pool

在 `AgentTool.call()` 中，会先构造 worker 自己的 permission context：

```text
appState.toolPermissionContext
-> mode: selectedAgent.permissionMode ?? 'acceptEdits'
-> assembleToolPool(workerPermissionContext, appState.mcp.tools)
```

这说明一个关键设计：

- worker 的工具池独立于 parent 当前对工具的临时限制
- 它按 worker 自己的 permission mode 重新装配

fork path 是特殊例外：

- 为了 prompt cache 命中，需要保留 parent 的 exact tools 和 system prompt 前缀

### 15.5 sync / async 分叉

`AgentTool.call()` 的大分叉在这里：

- `shouldRunAsync === true`
- 否则 sync

#### sync path

同步路径直接：

- 创建 `syncAgentId`
- 调 `runAgent(...)`
- 在本线程里消费消息
- 通过 `onProgress(...)` 把 agent 进度回灌 UI
- 最终 `finalizeAgentTool(...)`

#### async path

异步路径则：

- `registerAsyncAgent(...)`
- 如果有名字则写入 `agentNameRegistry`
- `runAsyncAgentLifecycle(...)`
- 生命周期内部再调用 `runAgent(...)`
- 结果进入 background task 系统

也就是说，`runAgent(...)` 是 sync 和 async 共用的执行核心；两者主要差异在外围调度和生命周期管理。

### 15.6 `runAgent(...)`

入口：

- [`tools/AgentTool/runAgent.ts`](../tools/AgentTool/runAgent.ts#L248)

`runAgent(...)` 是子代理执行链的核心状态机。

它做的关键事情包括：

1. 解析 agent model
2. 生成 `agentId`
3. 处理 forkContextMessages
4. 准备 agent 专属 `readFileState`
5. 获取 `userContext` / `systemContext`
6. 根据 agent 类型裁剪 context
   - 例如 Explore / Plan 会裁掉 `claudeMd` 或 `gitStatus`
7. 计算 agent 专属 permission mode
8. `resolveAgentTools(...)`
9. 构建 agent system prompt
10. 运行 SubagentStart hooks
11. 预加载 agent frontmatter 里的 skills
12. 初始化 agent-specific MCP servers
13. `createSubagentContext(...)`
14. 调 `query(...)`
15. 把子代理消息写 sidechain transcript 和 metadata

最重要的一点是：`runAgent(...)` 没有发明新执行模型，它只是把主 query 链再跑一遍，但换成“子代理自己的上下文”。

### 15.7 `createSubagentContext(...)`

关键入口：

- [`utils/forkedAgent.ts`](../utils/forkedAgent.ts#L345)

它的职责是从 parent `ToolUseContext` 派生一个 child context。

默认策略是：

- `readFileState` 克隆
- `contentReplacementState` 克隆
- `nestedMemoryAttachmentTriggers` / `dynamicSkillDirTriggers` / `discoveredSkillNames` 新建
- `setAppState` 默认变成 no-op
- `setAppStateForTasks` 仍然指向 root store
- `abortController` 默认派生 child controller
- 默认给 child 打开 `shouldAvoidPermissionPrompts`

这说明它的核心目标是：

- 保证子代理有运行时隔离
- 但仍保留必要的 root task 通道

### 15.8 `runAgent()` 和 `query()` 的关系

`runAgent()` 末尾其实就是：

```text
query({
  messages: initialMessages,
  systemPrompt: agentSystemPrompt,
  userContext: resolvedUserContext,
  systemContext: resolvedSystemContext,
  canUseTool,
  toolUseContext: agentToolUseContext,
  querySource,
})
```

也就是说：

- 子代理执行不是另一套 LLM loop
- 它就是复用了主 `query()` 状态机

所以项目里最深的执行核心始终只有一套：`query()`

### 15.9 后台 agent 恢复：`resumeAgentBackground(...)`

关键入口：

- [`tools/AgentTool/resumeAgent.ts`](../tools/AgentTool/resumeAgent.ts#L42)

恢复流程：

1. 根据 `agentId` 读取 transcript 和 metadata
2. 清理 transcript 中不完整的 tool_use / orphaned thinking
3. 重建 content replacement state
4. 恢复 worktree path
5. 重新找到原 agent definition
6. 重新构造 worker tools
7. 用“历史消息 + 新 prompt”作为 `runAgent(...)` 的 `promptMessages`
8. 再次注册 async agent task
9. 再次进入 `runAgent(...)`

因此 resume 本质上不是“从中断点原地继续协程”，而是：

- 从 sidechain transcript 重建上下文
- 再重新发起一条新的 `runAgent(...)`

### 15.10 AgentTool / SkillTool / slash command 的关系

一个容易混淆但很重要的点是：

- `AgentTool` 是模型可直接调用的工具
- `SkillTool` 内部也会借用 `runAgent(...)`
- 某些 slash command 处理逻辑里也会用 `runAgent(...)`

换句话说，`runAgent(...)` 并不只服务于 `AgentTool`，它是“代理执行能力”的统一内核。

## 16. 一张更完整的深层调用图

```mermaid
flowchart TD
    A["REPL.tsx"] --> B["useMergedClients / useMergedTools / useMergedCommands"]
    B --> C["getToolUseContext()"]
    C --> D["handlePromptSubmit()"]
    D --> E["processUserInput()"]
    E --> F["query()"]

    F --> G["services/api/claude.ts"]
    G --> H["tool_use?"]
    H -->|yes| I["runTools()"]
    I --> J["runToolUse()"]
    J --> K["AgentTool / SkillTool / BashTool / MCP tool"]

    K --> L["AgentTool.call()"]
    L --> M["resolveAgentTools()"]
    M --> N["runAgent()"]
    N --> O["createSubagentContext()"]
    O --> F

    A --> P["MCPConnectionManager"]
    P --> Q["useManageMCPConnections()"]
    Q --> R["getClaudeCodeMcpConfigs() + fetchClaudeAIMcpConfigsIfEligible()"]
    R --> S["getMcpToolsCommandsAndResources()"]
    S --> T["appState.mcp.clients/tools/commands/resources"]
    T --> B
    T --> C
```

## 17. `services/api/claude.ts` 深入调用链

这一节聚焦“`query()` 到底是如何变成一次真实 API 请求的”，重点看：

- 请求参数怎样被构造
- tool schema 和 message 怎样标准化
- streaming 如何消费
- `withRetry(...)` 和 non-streaming fallback 怎样接管失败

### 17.1 入口关系

在 `query.ts` 里，模型调用最终会走到：

- [`services/api/claude.ts`](../services/api/claude.ts#L752)
  - `queryModelWithStreaming(...)`

它本身只是一个薄封装：

```text
queryModelWithStreaming(...)
-> withStreamingVCR(...)
-> queryModel(...)
```

所以真正复杂的逻辑都在 `queryModel(...)` 这一层。

### 17.2 从 `query()` 传入的核心输入

API 层拿到的关键输入有：

- `messages`
- `systemPrompt`
- `thinkingConfig`
- `tools`
- `signal`
- `options`

其中 `options` 里又包含：

- `model`
- `fallbackModel`
- `querySource`
- `maxOutputTokensOverride`
- `taskBudget`
- `toolChoice`
- `temperatureOverride`
- `getToolPermissionContext`
- `agents`
- `allowedAgentTypes`

所以 API 层并不是简单“拿消息发请求”，它还同时掌握：

- 当前工具池
- 当前权限模式
- 当前 agent 约束
- 当前 caching / beta / effort / task budget 策略

### 17.3 tool 过滤与 schema 构造

API 层先会决定 `filteredTools`。

关键逻辑：

```text
tools
-> 如果 useToolSearch：
   - deferred tools 默认不全量发送
   - 只保留已在消息历史中被 discover 的 deferred tools
   - ToolSearchTool 自己永远保留
-> 否则剔除 ToolSearchTool
```

然后进一步计算：

- 哪些工具 `defer_loading`
- 是否需要 tool-search beta header
- 是否需要跳过 global cache marker

最后才构造 API 真正看到的 tool schema：

```text
filteredTools
-> toolToAPISchema(tool, { ...上下文... })
-> toolSchemas
-> extraToolSchemas
-> allTools
```

这里有个很重要的细节：

- 发送给 API 的工具列表是 `filteredTools`
- 但 `toolToAPISchema(...)` 里仍然会拿到完整 `tools`

这么做是为了让 ToolSearchTool 的描述里仍能“知道所有可发现工具”，即：

- 真正暴露给本轮 API 的工具集合
- 和工具描述里参考的潜在工具全集

并不完全相同。

### 17.4 message 标准化链

在构造请求时，消息会走一条比较长的标准化链：

```text
messages
-> normalizeMessagesForAPI(messages, filteredTools)
-> 若 model 不支持 tool search，再剥离 tool_reference / caller
-> ensureToolResultPairing(...)
-> stripAdvisorBlocks(...)
-> stripExcessMediaItems(...)
-> messagesForAPI
```

其中最关键的几个步骤：

1. `normalizeMessagesForAPI(...)`
   - 把内部消息结构转换成 API 可接受的消息数组
2. [`ensureToolResultPairing(...)`](../utils/messages.ts#L5133)
   - 修补 resume/teleport 场景可能出现的 tool_use / tool_result 对不齐问题
3. [`stripAdvisorBlocks(...)`](../utils/messages.ts#L5466)
   - 剥离 advisor 专属内容块，避免发送给不支持该特性的模型
4. [`stripExcessMediaItems(...)`](../services/api/claude.ts#L956)
   - 避免 API 因媒体数量过多直接报错

所以 `messagesForAPI` 是一份经过多轮“容错修复 + 协议标准化”的产物，而不是消息历史原样直传。

### 17.5 system prompt 拼装链

system prompt 在这一层也会被重新加工：

```text
原始 systemPrompt
+ attribution header
+ CLI sysprompt prefix
+ advisor instructions
+ chrome tool search instructions
-> buildSystemPromptBlocks(...)
-> system
```

其中还会叠加 prompt caching 策略：

- `enablePromptCaching`
- `global cache scope`
- `cache breakpoints`

也就是说，最终 API 看到的 `system` 并不只是一个字符串，而是一组带 cache 策略的 system blocks。

### 17.6 动态 beta / output / thinking / task budget 参数

API 层通过 `paramsFromContext(retryContext)` 动态构造参数。这个函数是整个请求装配的核心。

它会基于当前：

- model
- retryContext
- thinkingConfig
- tool search
- structured outputs
- task budget
- fast mode
- cached microcompact
- auto mode / afk mode

来生成最终请求参数：

- `messages`
- `system`
- `tools`
- `tool_choice`
- `betas`
- `metadata`
- `max_tokens`
- `thinking`
- `temperature`
- `context_management`
- `output_config`
- `speed`

这意味着很多 header/beta 不是静态配置，而是“每次请求按上下文即时装配”的。

### 17.7 `withRetry(...)` 包住了 streaming 请求

streaming 主请求不是裸调，而是：

```text
withRetry(
  () => getAnthropicClient(...),
  async (anthropic, attempt, context) => {
    const params = paramsFromContext(context)
    anthropic.beta.messages.create({ ...params, stream: true }).withResponse()
  },
  retryPolicy
)
```

所以 retry 能调整的不只是“重新打一遍请求”，还包括：

- `fallbackModel`
- `maxTokensOverride`
- `fastMode`
- 其他跟 `RetryContext` 绑定的参数

这也解释了为什么 `paramsFromContext(...)` 要设计成闭包函数，而不是先算好一个固定请求对象。

### 17.8 streaming 读取链

一旦拿到 stream，后面就是标准的流式消费：

```text
withRetry(...) 返回 stream
-> for await (const event of stream)
-> 维护 partialMessage / contentBlocks / usage / stopReason
-> 持续 yield stream events / assistant message
```

这里还有一层 watchdog：

- 若长时间没有 stream chunk
- 会触发 idle timeout
- 主动 abort 流，避免请求无期限挂住

所以 streaming 链并不是“等 SDK 自己超时”，而是项目自己加了一层主动 watchdog。

### 17.9 non-streaming fallback

当 streaming 中途出错时，不一定直接失败。

还会进入：

- `executeNonStreamingRequest(...)`

它同样被 `withRetry(...)` 包住，只是改成 non-streaming 的 `anthropic.beta.messages.create(...)`。

这一层的作用是：

- 从 streaming 错误里恢复
- 在某些失败类型下用 bounded timeout 的 non-streaming 请求兜底

但它并不是永远启用：

- 某些 feature flag / env 打开时会禁用 fallback
- 避免 mid-stream fallback 导致 tool 执行重复

所以 streaming fallback 是“有保护、有条件、有代价”的恢复策略，而不是无脑兜底。

### 17.10 API 链总结

如果把 API 层压成一条链，可以记成：

```text
query()
-> queryModelWithStreaming()
-> 过滤 tools / 构造 tool schemas
-> normalizeMessagesForAPI()
-> build system prompt blocks
-> paramsFromContext()
-> withRetry(streaming create)
-> stream loop
-> 失败时可选 executeNonStreamingRequest()
```

它的本质定位是：

- 不是“业务对话状态机”
- 而是“请求构造、协议适配、流式消费、失败恢复”的统一执行层

## 18. BashTool + 权限系统 深入调用链

这一节聚焦整个项目里最复杂也最有代表性的工具链：

- `BashTool`
- `useCanUseTool`
- `hasPermissionsToUseTool`
- classifier
- hooks
- 交互式权限弹窗

### 18.1 总图

```mermaid
flowchart TD
    A["toolExecution.ts:runToolUse()"] --> B["runPreToolUseHooks()"]
    B --> C["resolveHookPermissionDecision()"]
    C --> D["useCanUseTool / hasPermissionsToUseTool"]
    D --> E{"allow / deny / ask"}
    E -->|allow| F["BashTool.call()"]
    E -->|deny| G["生成 tool_result error + PermissionDenied hooks"]
    E -->|ask| H["interactive / swarm / coordinator permission handler"]
    H --> I{"用户或自动化批准?"}
    I -->|yes| F
    I -->|no| G

    F --> J["runShellCommand()"]
    J --> K["stdout/stderr/背景任务/沙箱处理"]
    K --> L["BashTool.mapToolResultToToolResultBlockParam()"]
    L --> M["tool_result message"]
```

### 18.2 权限上下文从哪里来

权限模式不是到了工具调用时才临时决定的，而是在启动期就初始化了。

关键入口在 [`main.tsx`](../main.tsx#L1392) 到 [`main.tsx`](../main.tsx#L1778) 这一段。

主链是：

```text
initialPermissionModeFromCLI(...)
-> initializeToolPermissionContext(...)
-> removeDangerousPermissions(...)
-> stripDangerousPermissionsForAutoMode(...)
-> toolPermissionContext
-> getTools(toolPermissionContext)
-> REPL / ToolUseContext / query
```

也就是说，权限系统从一开始就在影响：

- 可见工具池
- 运行时工具调用策略
- UI 中的权限模式状态

### 18.3 `useCanUseTool(...)`

REPL 里真正传给 `query()` 和 `toolExecution.ts` 的 `canUseTool`，来自：

- [`hooks/useCanUseTool.tsx`](../hooks/useCanUseTool.tsx)

它相当于权限系统的“前端控制器”。

主逻辑是：

```text
useCanUseTool(...)
-> createPermissionContext(...)
-> hasPermissionsToUseTool(...)
-> 如果 allow，直接返回
-> 如果 deny，记录日志/通知后返回
-> 如果 ask：
   - coordinator handler
   - swarm worker handler
   - speculative bash classifier 快速批准
   - interactive permission handler
```

所以 `useCanUseTool(...)` 并不自己做策略判断，它负责：

- 调策略层
- 处理 ask 分支下的不同交互通道
- 把结果包装成统一 `PermissionDecision`

### 18.4 `hasPermissionsToUseTool(...)`

真正的策略判断核心在：

- [`utils/permissions/permissions.ts`](../utils/permissions/permissions.ts)

在你这次关心的链路里，它最重要的逻辑是：

1. 先走工具自己的 `checkPermissions(...)`
2. 如果结果是 `allow`，直接通过
3. 如果结果是 `ask`：
   - `dontAsk` 模式转成 `deny`
   - `auto` 模式尝试 classifier
   - 否则保留 `ask`

auto mode 下又有多层快速路径：

- 某些 safety check 不允许 classifier 接管
- `requiresUserInteraction()` 的工具不能自动放行
- PowerShell 有特殊逻辑
- 如果 `acceptEdits` 模式下本来就会 `allow`，则跳过 classifier
- 如果工具在 auto-mode allowlist 里，也直接放行
- 否则才真正调用 `classifyYoloAction(...)`

所以权限判断并不是“一次性 if/else”，而是一条层层短路的判定链。

### 18.5 auto mode classifier 链

当进入 auto mode classifier 时，主路径是：

```text
formatActionForClassifier(tool.name, input)
-> classifyYoloAction(
     context.messages,
     action,
     context.options.tools,
     toolPermissionContext,
     abortSignal
   )
-> classifierResult
-> allow / deny / unavailable / transcriptTooLong
```

这一层还会：

- 记录 classifier token / latency / cost telemetry
- 更新 denial tracking
- 在 denial limit hit 时回退到人工 review

所以 auto mode classifier 本质上是一条“有状态的权限副回路”，而不是纯粹 stateless 的模型判断。

### 18.6 `runToolUse()` 是怎么串权限和工具执行的

在 [`services/tools/toolExecution.ts`](../services/tools/toolExecution.ts) 里，权限和工具执行的顺序大致是：

```text
runToolUse(...)
-> schema parse
-> 若是 Bash，startSpeculativeClassifierCheck(...)
-> runPreToolUseHooks(...)
-> resolveHookPermissionDecision(...)
-> canUseTool(...)
-> 若 deny/ask 未通过，直接构造失败 tool_result
-> 若 allow，才真正 tool.call(...)
-> runPostToolUseHooks(...)
```

所以权限判断发生在：

- pre hooks 之后
- 真正 `tool.call(...)` 之前

这是项目里工具执行的统一协议。

### 18.7 Bash 的 speculative classifier

`runToolUse()` 对 Bash 做了一个特殊优化：

- 在真正 permission dialog 之前，先 `startSpeculativeClassifierCheck(...)`
- 让 bash allow classifier 提前并行跑起来

然后 `useCanUseTool(...)` 的 `ask` 分支里会：

- `peekSpeculativeClassifierCheck(...)`
- 在一个短暂 grace period 内等它
- 如果 high confidence match，则直接批准
- 避免 permission dialog 闪出来再消失

这说明 Bash 的权限链专门做过“交互体验优化”，不是简单串行审批。

### 18.8 `BashTool` 自身的权限与只读判定

[`tools/BashTool/BashTool.tsx`](../tools/BashTool/BashTool.tsx#L420) 里定义了 BashTool 的几个关键点：

- `isConcurrencySafe(input)`
  - 依赖 `isReadOnly(input)`
- `isReadOnly(input)`
  - 通过 `checkReadOnlyConstraints(...)` 判断
- `toAutoClassifierInput(input)`
  - 把 `command` 提供给 auto classifier
- `preparePermissionMatcher({ command })`
  - 为 hooks / permission matcher 准备 compound command 级别的匹配器
- `checkPermissions(input, context)`
  - 调 `bashToolHasPermission(input, context)`

也就是说，BashTool 把“shell 命令级安全语义”封装在工具自身，而不是全塞进通用权限系统里。

### 18.9 `bashToolHasPermission(...)`

真正的 Bash 专属权限逻辑在：

- [`tools/BashTool/bashPermissions.ts`](../tools/BashTool/bashPermissions.ts)

它负责：

- 解析 shell command
- 提取 command prefix / subcommand prefix
- 匹配 allow/ask/deny 规则
- 跑 bash classifier，若启用
- 路径、sed、mode、sandbox 等特定约束检查

这层的定位是：

- 它不是 UI 权限系统
- 它是“Bash 语义感知的权限判断器”

也因此，Bash 的 `checkPermissions(...)` 会比别的工具复杂得多。

### 18.10 `BashTool.call(...)`

权限通过后，才真正进入：

- [`tools/BashTool/BashTool.tsx`](../tools/BashTool/BashTool.tsx#L624)

核心链路：

```text
BashTool.call(input, toolUseContext, ...)
-> 如是 simulated sed edit，直接 applySedEdit(...)
-> runShellCommand(...)
-> 持续产生 bash_progress
-> interpretCommandResult(...)
-> sandbox/failure 注解
-> 若失败则 throw ShellError
-> 若成功则整理 stdout / persisted output
-> 记录 bash telemetry
-> 返回标准工具结果
```

这里要注意几点：

1. `runShellCommand(...)` 是真正执行 shell 的地方
2. `onProgress(...)` 会把 stdout 增量回推给 UI
3. 大输出会持久化到文件，再把路径包装进 tool result
4. BashTool 还内建了 background task 语义

所以 `BashTool.call(...)` 不只是“spawn 一个进程”，而是一个带：

- 流式输出
- 中断处理
- sandbox 注解
- 大输出持久化
- 后台任务管理

的完整命令执行 runtime。

### 18.11 deny / ask 未通过时系统怎么收束

如果 permission 没通过，`runToolUse()` 不会进入 `tool.call(...)`，而是直接构造：

- 带 `tool_result` 的 user message
- `is_error: true`
- 可选附加 image blocks

并且在 auto mode classifier deny 时，还会：

- 跑 `PermissionDenied hooks`
- 如果 hook 表示可重试，再给模型追加一条 meta message

所以工具失败不只是“抛个异常”，而是会被转写成后续模型可消费的消息。

### 18.12 这条链的本质

把整个 Bash 权限执行链压缩成一句话就是：

```text
runToolUse()
-> pre hooks
-> hook/permission/classifier/coordinator/swarm/interactive 多层决策
-> BashTool.call()
-> runShellCommand()
-> tool_result
```

这条链也能代表整个项目的工具执行哲学：

- 策略判断尽量前置
- 交互审批和自动审批共存
- 具体工具保留自己的领域安全语义
- 所有结果最后都回到统一 message / tool_result 协议

## 19. `yoloClassifier` 深入调用链

这一层已经不是“某个工具能不能用”的简单判断，而是 auto mode 下的一次独立小型模型调用。

入口仍然在：

- [`utils/permissions/permissions.ts`](../utils/permissions/permissions.ts)

当 `hasPermissionsToUseTool(...)` 进入 auto mode，且：

- 不是 allowlist 可直接放行
- 不是 `acceptEdits` 可直接放行
- 不是明确必须人工交互的场景

就会调用：

- [`utils/permissions/yoloClassifier.ts`](../utils/permissions/yoloClassifier.ts)

核心主链如下：

```text
hasPermissionsToUseTool(...)
-> classifyYoloAction(action, messages, context)
-> buildToolLookup(tools)
-> toCompact(action, lookup)
-> buildYoloSystemPrompt(context)
-> buildTranscriptEntries(messages)
-> buildClaudeMdMessage()
-> 组 classifier user blocks
-> 选择 classifier model / mode
-> sideQuery(...)
-> 解析 allow / deny / ask / reason
-> 返回给 hasPermissionsToUseTool(...)
```

### 19.1 classifier 输入不是原始工具入参，而是 compact action

`classifyYoloAction(...)` 先做两步规整：

1. `buildToolLookup(tools)`
2. `toCompact(action, lookup)`

目的不是为了业务功能，而是为了把工具调用压缩成更稳定、更短的“判定材料”。  
例如 bash 不会把整套 `ToolUseContext` 扔给 classifier，而是尽量只给：

- 工具名
- 关键参数
- 压缩后的命令摘要

这样做有两个直接收益：

- classifier prompt 更短，降低成本
- 相似请求更容易吃到 prompt cache

### 19.2 classifier 会重建一份“更适合安全判断”的上下文

`classifyYoloAction(...)` 不直接复用主对话 prompt，而是单独构建：

- `buildYoloSystemPrompt(context)`
- `buildTranscriptEntries(messages)`
- `buildClaudeMdMessage()`

也就是说 classifier 看到的不是主模型那套完整 system prompt，而是一份面向“是否允许自动执行”的专用上下文。  
它重点抽取的是：

- 最近对话里用户到底要求了什么
- 当前工具动作是什么
- 项目规则里有哪些限制
- `CLAUDE.md` / 本地约束里有没有补充要求

这一步本质上是在做“安全判定视角下的上下文重写”。

### 19.3 classifier 也做 token / 长度预算和 telemetry

在发请求前，`classifyYoloAction(...)` 会记录：

- `mainLoopTokens`
- `classifierChars`
- `classifierTokensEst`

并上报 prompt 长度相关 telemetry。  
这里的目的不是展示给用户，而是为了回答两个内部问题：

1. classifier 相比主循环到底多花了多少上下文
2. transcript 太长时，auto mode 判定是否开始失真或退化

所以 classifier 不是“顺手问一下另一个模型”，而是一个被显式观测和调优的执行子系统。

### 19.4 model 选择链：不一定跟主模型完全一致

`getClassifierModel()` 的优先级大致是：

1. 特定环境变量覆盖
2. GrowthBook / 远程实验配置
3. 主循环当前使用的 model

这说明 classifier 在产品设计上被视为一条可独立实验和替换的链路。  
也就是说：

- 主模型可以偏能力
- classifier 可以偏成本、稳定性或延迟

两者并不必须强绑定。

### 19.5 两阶段 XML classifier：这是 auto mode 的真正深层分支

如果 `isTwoStageClassifierEnabled()` 为真，`classifyYoloAction(...)` 不走旧的单阶段 tool schema 分类，而会转去：

- `classifyYoloActionXml(...)`

主链如下：

```text
classifyYoloAction(...)
-> isTwoStageClassifierEnabled()
-> classifyYoloActionXml(...)
-> resolveTwoStageClassifier()
-> getTwoStageMode()
-> stage 1 fast classifier
-> 如结论明确则直接返回
-> 否则 stage 2 thinking classifier
-> parseXmlClassifierResponse(...)
-> maybeDumpAutoMode(...)
-> setLastClassifierRequests(...)
-> logAutoModeOutcome(...)
```

它支持三种模式：

- `both`
- `fast`
- `thinking`

其中默认最重要的是 `both`：

1. 先跑一个低成本、低 token 的 fast stage
2. 如果 fast stage 已能明确 allow 或 deny，就直接结束
3. 如果不够确定，再进入更长上下文、更高 token 的 thinking stage

这条链的核心思想很像“分层推理”：

- 大部分简单请求用便宜路径解决
- 复杂边界请求再升级成本

### 19.6 stage 1 / stage 2 的职责分工

stage 1 的特点：

- `max_tokens` 很小
- 更偏快速判定
- 可以配置 `stop_sequences`
- 适合明显安全或明显危险的命令

stage 2 的特点：

- token 预算更大
- 允许更复杂的推理展开
- 更适合依赖上下文、用户意图和项目约束综合判断的场景

所以它不是两个模型随便串起来，而是“快速门卫 + 深度复核”的结构。

### 19.7 旧链路：单阶段 tool-use classifier

如果两阶段模式没开，系统会走旧链：

```text
classifyYoloAction(...)
-> sideQuery(...)
-> 传入 YOLO_CLASSIFIER_TOOL_SCHEMA
-> tool_choice 指向 classifier tool
-> 解析 tool input
-> 映射成 allow / deny / ask / reason
```

这条链的设计特点是：

- 把“分类结论”包装成一个结构化 tool 返回
- 解析逻辑简单
- 但相对 XML 两阶段方案，策略空间和可调优性更弱

因此从代码结构上看，项目正在把 classifier 从“工具化小判断器”演进成“独立安全推理子回路”。

### 19.8 classifier 结果如何回流到主权限判定

`classifyYoloAction(...)` 的结果会回到：

- `hasPermissionsToUseTool(...)`

然后再映射成：

- 直接 `allow`
- 直接 `deny`
- `ask`
- classifier unavailable 的降级结果
- transcript too long 的保守拒绝或回退逻辑

也就是说，classifier 本身不直接执行工具。  
它只是给权限系统提供一个高置信度判定，再由权限系统统一决定：

- 放行
- 拒绝
- 交互确认

### 19.9 这一层的本质

把 `yoloClassifier` 压缩成一句话就是：

```text
auto mode 无法直接判定时
-> 单独构造安全判定上下文
-> 发起一轮 sideQuery
-> 用结构化分类结果反哺权限系统
```

所以它在整个项目里的定位，不是附属工具，而是：

- auto mode 的安全裁决器
- 权限系统和模型系统之间的桥
- 一个可独立演进、可独立实验的子模型回路

## 20. `runShellCommand()` 与 Bash 后台任务链

这一层是 Bash 真正落到本地 runtime 的地方。

入口在：

- [`tools/BashTool/BashTool.tsx`](../tools/BashTool/BashTool.tsx)

从 `BashTool.call(...)` 往下的主链如下：

```text
BashTool.call(...)
-> runShellCommand(...)
-> exec(command, signal, "bash", options)
-> onProgress(...)
-> 前台执行 / 超时自动后台化 / 显式后台化
-> LocalShellTask 状态注册
-> TaskOutput 轮询
-> 完成后 flush / cleanup / notification
-> BashTool 整理 tool_result
```

### 20.1 `BashTool.call(...)` 只是壳，真正 runtime 在 `runShellCommand(...)`

`BashTool.call(...)` 负责的更多是协议适配：

- 处理 `_simulatedSedEdit`
- 调用 `runShellCommand(...)`
- 接收 `bash_progress`
- 对结果做 `interpretCommandResult(...)`
- 整理 stdout / persisted output / telemetry
- 生成标准工具结果

真正“怎样执行命令、怎样后台化、怎样轮询输出”的逻辑，基本都在 `runShellCommand(...)`。

### 20.2 `runShellCommand(...)` 是一个 async generator

这一点很关键。  
它不是返回一个一次性的 Promise，而是持续 `yield`：

- 进度事件
- 最终结果
- 后台任务切换结果

所以 `BashTool.call(...)` 能一边把输出回推给上层 UI，一边继续等待命令结束。  
这也是它能同时支持：

- 流式终端输出
- 前后台切换
- 最终结构化结果

的根本原因。

### 20.3 真正的底层执行从 `exec(...)` 开始

在 `runShellCommand(...)` 里，会调用底层：

```text
exec(command, abortController.signal, "bash", {
  onProgress,
  preventCwdChanges,
  shouldUseSandbox(...),
  shouldAutoBackground,
})
```

也就是说，传给底层 shell runtime 的，不只是命令字符串，还包括：

- 中断信号
- 是否阻止修改 cwd
- 是否使用 sandbox
- 是否允许自动后台化
- 进度回调

所以这里已经不再是“child_process.exec 的轻封装”，而是一层产品化 shell 调度接口。

### 20.4 前台短命令优化：先赌一把它能很快跑完

`runShellCommand(...)` 一开始不会立刻把任务注册成后台任务。  
它会先做一次竞争：

1. 等待命令正常完成
2. 同时等待一个短时间阈值

如果命令很快结束，就直接按前台结果返回。  
这样可以避免把大量短命令都走一遍后台任务注册和轮询系统。

所以它实际上做了一个典型的 runtime 优化：

- 短命令走轻路径
- 长命令再进入重管理路径

### 20.5 三种后台化来源

`runShellCommand(...)` 支持三种不同来源的后台化：

1. 用户或模型显式请求 `run_in_background: true`
2. 命令执行超时，触发 `shellCommand.onTimeout(...)`
3. assistant/kairos 模式下，超过 blocking budget 自动后台化

这三种来源最后都会汇到同一套后台任务系统，但它们的触发语义不同：

- 显式后台化：一开始就不阻塞当前回合
- 超时后台化：先尝试前台执行，超时后转后台
- budget 后台化：为了保持交互流畅，主动把长任务挪走

### 20.6 进入后台后，控制权交给 `LocalShellTask`

后台任务的核心在：

- [`tasks/LocalShellTask/LocalShellTask.tsx`](../tasks/LocalShellTask/LocalShellTask.tsx)

关键入口有：

- `spawnShellTask(...)`
- `registerForeground(...)`
- `backgroundTask(...)`
- `backgroundAll(...)`

它们的职责分工是：

- `spawnShellTask(...)`
  - 直接以后台任务方式托管 shellCommand
- `registerForeground(...)`
  - 先把一个仍在前台的长任务登记进任务表
- `backgroundTask(...)`
  - 把已经登记的前台任务原地切成后台
- `backgroundAll(...)`
  - 在需要统一卸载阻塞时，一次性后台化所有前台 bash / agent 任务

所以后台系统不是“命令执行完以后顺手记一笔”，而是一个独立任务表。

### 20.7 `TaskOutput` 轮询是 Bash 输出持续可见的关键

进入重路径后，`runShellCommand(...)` 会：

- `TaskOutput.startPolling(taskId)`

并在结束时：

- `TaskOutput.stopPolling(taskId)`

轮询系统负责把：

- 新增输出
- 累积行数
- 累积字节数

持续反馈回来。  
因此上层看到的 `bash_progress` 并不是来自单次 stdout dump，而是来自持续轮询后的增量投递。

### 20.8 stall watchdog：后台任务不是放着不管

`LocalShellTask` 在后台化时会启动：

- `startStallWatchdog(...)`

它会观察任务输出尾部，检测命令是否疑似卡在：

- 等待交互输入
- pager
- 密码提示
- 其它阻塞式终端状态

一旦命中，就会安排通知。  
所以后台化并不意味着系统放弃理解这个任务，而是转成“低打扰、持续观察”的模式。

### 20.9 完成后的清理链

后台任务完成时，大致会经历：

```text
shellCommand.result resolve
-> flushAndCleanup(shellCommand)
-> 更新 task state completed / failed
-> enqueueShellNotification(...)
-> evictTaskOutput(taskId)
```

这里的几个重点分别是：

- `flushAndCleanup(...)`
  - 把底层输出和临时资源收尾
- task state 更新
  - 让前端 / REPL 能看到任务状态变化
- `enqueueShellNotification(...)`
  - 往消息系统里塞一条可被后续回合消费的通知
- `evictTaskOutput(...)`
  - 从轮询缓存中移除旧输出，避免持续占内存

这说明 Bash 后台任务最终也会重新回到“消息驱动”的主系统里。

### 20.10 背景 Bash 任务和 query 主循环如何重新接上

这一条链在产品层面很重要：

```text
query
-> BashTool.call
-> runShellCommand
-> 后台化
-> LocalShellTask 完成
-> task notification 入队
-> REPL / appState 收到任务状态更新
-> 后续 query 回合可感知到这条结果
```

也就是说，一个后台 Bash 任务虽然暂时脱离当前 `tool_use` 回合同步完成，但并没有脱离整个 agent runtime。  
它只是从：

- 同步 tool result 路径

切换成了：

- 异步任务通知路径

### 20.11 这一层的本质

把 `runShellCommand(...)` 压缩成一句话就是：

```text
把一次 bash tool 调用升级成
“可流式输出、可中断、可后台化、可通知、可持久化”的本地任务运行时
```

因此在这个项目里，Bash 不是普通工具，而更像：

- 一个嵌入式终端 runtime
- 一个带任务系统的执行后端
- Agent 能力里最接近操作系统调度层的一环

## 21. 再往下看时，整个项目最深的闭环是什么

如果把前面所有细化内容重新压缩成一条最深闭环，可以写成：

```text
用户输入
-> REPL / processUserInput
-> query
-> 模型返回 tool_use(BashTool)
-> runToolUse
-> hasPermissionsToUseTool
-> auto mode 下 classifyYoloAction
-> allow 后进入 BashTool.call
-> runShellCommand
-> exec / LocalShellTask / TaskOutput
-> tool_result 或 task notification
-> 回流到 query / REPL / appState
-> 下一轮模型继续消费新的世界状态
```

这条闭环说明，这个项目最核心的并不是“聊天”本身，而是三套运行时彼此咬合：

- 对话运行时：`query / messages / streaming`
- 权限运行时：`permission / classifier / approval`
- 执行运行时：`BashTool / LocalShellTask / task output`

前两层决定“该不该做”，后一层负责“怎么做完并把结果带回来”。

## 22. slash command 真正落地执行链

第 4 节的输入链虽然已经写到：

```text
REPL
-> handlePromptSubmit(...)
-> processUserInput(...)
```

但真正“slash command 到底怎么分发、哪些分支会继续 query、哪些分支直接在本地结束”，还没有拆完整。  
这一层主要在：

- [`utils/processUserInput/processSlashCommand.tsx`](../utils/processUserInput/processSlashCommand.tsx)
- [`screens/REPL.tsx`](../screens/REPL.tsx)

主链可以细化成：

```text
processUserInputBase(...)
-> parseSlashCommand(inputString)
-> processSlashCommand(...)
-> hasCommand(...) / getCommand(...)
-> getMessagesForSlashCommand(...)
-> 按 command.type 分支
   1. local-jsx
   2. local
   3. prompt
-> 返回 messages / shouldQuery / allowedTools / model / effort / nextInput
-> REPL.onQuery(...)
-> REPL.onQueryImpl(...)
-> shouldQuery ? 进入 query() : 本地结束
```

### 22.1 `processSlashCommand(...)` 先做“到底是不是命令”判定

这一层很重要，因为输入长得像 `/xxx`，不代表它一定真是 slash command。

`processSlashCommand(...)` 先做：

- `parseSlashCommand(inputString)`
- `hasCommand(commandName, context.options.commands)`

然后分成三类：

1. 不是合法 slash 格式
   - 直接回一条错误消息
   - `shouldQuery: false`
2. 看起来像命令名，但根本没注册
   - 回 `Unknown skill/command`
   - `shouldQuery: false`
3. 虽然以 `/` 开头，但更像普通文本或路径
   - 回退成普通 user prompt
   - `shouldQuery: true`

这说明 slash command 解析器不是一个生硬路由器，而是带“回退到普通 prompt”的容错层。

### 22.2 `getMessagesForSlashCommand(...)` 才是真正的分发中心

一旦确认命令存在，核心分发会进入：

- `getMessagesForSlashCommand(commandName, args, ...)`

这里先做两个前置判断：

1. `getCommand(commandName, context.options.commands)`
2. 如果是 `prompt` 且可用户调用，就 `recordSkillUsage(commandName)`

然后还会检查：

- `command.userInvocable === false`

这类命令只能给模型通过 `SkillTool` 用，用户手敲 `/name` 不允许直接执行。  
因此 slash command 系统和 skill 系统虽然共用 `Command` 抽象，但入口权限并不一样。

### 22.3 `local-jsx` 分支：命令先渲染 UI，再通过 `onDone(...)` 产出消息

`command.type === 'local-jsx'` 时，链路是：

```text
getMessagesForSlashCommand(...)
-> command.load()
-> mod.call(onDone, context, args)
-> 可能返回 JSX
-> setToolJSX(...)
-> 等 onDone(result, options)
-> resolve messages / shouldQuery / nextInput / submitNextInput
```

这里的关键点有三个：

1. `local-jsx` 不是同步返回字符串
   - 它可能先弹一个本地 Ink UI
   - 用户在 UI 内部再做交互
2. 真正结束信号是 `onDone(...)`
   - 文档里此前没覆盖这层
3. `display` / `metaMessages` / `nextInput` / `submitNextInput`
   - 允许命令决定：
     - 是否跳过 transcript
     - 是否给模型塞隐藏消息
     - 是否预填下一条输入
     - 是否自动提交下一条输入

因此 `local-jsx` 本质上是一个“小型本地状态机命令”，不是单次函数调用。

### 22.4 `local` 分支：命令本地执行，但结果会被包装成消息

`command.type === 'local'` 时，链路大致是：

```text
getMessagesForSlashCommand(...)
-> command.load()
-> mod.call(args, context)
-> 返回 skip / compact / 普通结果 / 错误
-> 包装成 user/system/local-command-stdout 消息
-> shouldQuery 通常为 false
```

这里有几个重要子分支：

1. `result.type === 'skip'`
   - 不写消息
   - 直接结束
2. `result.type === 'compact'`
   - 特殊处理
   - `buildPostCompactMessages(...)`
   - `shouldQuery: false`
3. 普通本地命令
   - 生成 `<local-command-stdout>` 风格消息
4. 本地命令异常
   - 包装成错误消息而不是直接把异常炸到 REPL

所以 `local` 命令虽然不进主模型，但结果仍然会被转写进统一消息协议。

### 22.5 `/compact` 是 slash command 和 compact 子系统的连接点

这一点之前文档只在 compact 侧提过，没有从输入侧讲清楚。

当 `local` 命令返回 `result.type === 'compact'` 时，执行链变成：

```text
local slash command
-> 返回 compactionResult
-> resetMicrocompactState()
-> buildPostCompactMessages(compactionResultWithSlashMessages)
-> shouldQuery: false
-> REPL.onQueryImpl(...) 检测 compact boundary
-> conversationId 刷新
-> proactive/context-blocked 状态清理
```

也就是说，`/compact` 并不是：

- 先发给模型，再让模型决定压缩

而是：

- 先作为本地命令触发 compact 子系统
- 直接替换消息面
- 再让后续回合在新上下文上继续

`buildPostCompactMessages(...)` 的具体形状见第 26.1 节，整体 compact 流水线见第 26 节；与 `queryLoop` 的 reactive compact / autocompact 路径在第 23.1–23.3 节展开。

### 22.6 `prompt` 分支：slash command 展开成 prompt，再继续 query

`command.type === 'prompt'` 时，链路会进入 prompt command 的展开逻辑。  
可以把它理解成：

```text
/some-skill args
-> command.load()
-> 生成 prompt 文本 / command message / allowedTools / model / effort
-> createUserMessage(...)
-> shouldQuery: true
-> REPL.onQuery(...)
-> query(...)
```

这一类命令最像“技能注入器”：

- slash command 本身不执行副作用
- 它只是改写下一轮发给模型的提示和权限范围

这也是为什么 skill frontmatter 可以影响：

- `allowedTools`
- `model`
- `effort`

### 22.7 `shouldQuery` 是 slash command 与 query 主循环之间的硬边界

`processSlashCommand(...)` 最终一定会返回：

- `messages`
- `shouldQuery`
- 可选 `allowedTools / model / effort / nextInput / submitNextInput`

然后到 [`screens/REPL.tsx`](../screens/REPL.tsx) 的 `onQueryImpl(...)` 时：

1. 先把 slash-command-scoped `allowedTools` 写入 store
2. 再看 `shouldQuery`

如果：

- `shouldQuery === false`

则：

- 不进入 `query()`
- 若是 compact，则刷新会话视图
- 清 loading / abort 状态后直接返回

如果：

- `shouldQuery === true`

才会：

- 构建 `toolUseContext`
- 带着命令附带的 `model / effort / allowedTools`
- 进入 `query(...)`

所以整个输入系统的真正分界点，不是“是不是 slash command”，而是：

- 这个输入最后是否要进入模型主循环

### 22.8 `nextInput / submitNextInput` 让 slash command 能串起后续输入

这是之前文档里完全没写到的一层。

某些命令在完成后可以返回：

- `nextInput`
- `submitNextInput`

这意味着命令不仅能产出本轮消息，还能安排：

- 下一条输入框预填什么
- 要不要自动提交下一条输入

所以有些 slash command 实际上是在编排多步交互，而不是只完成当前一步。

### 22.9 这一层补完后的结论

把 slash command 执行链压缩成一句话：

```text
slash command 系统不是简单路由，
而是一个把“本地 UI 命令 / 本地副作用命令 / prompt 技能命令”
统一转换成消息、状态更新和可选 query 继续执行的输入调度层
```

## 23. `queryLoop` 的 compact / 恢复 / stop hooks 状态机

前面的文档已经写了：

- `query -> API -> tool_use -> runTools`
- `services/api/claude.ts`
- `BashTool / permission / classifier`

但还有一块关键横切逻辑此前没有系统讲清楚：  
`queryLoop()` 不是一条“调 API 然后结束”的直线，而是一个多阶段恢复状态机。

入口仍然是：

- [`query.ts`](../query.ts)

这里最值得补的主链如下：

```text
queryLoop(state)
-> applyToolResultBudget(...)
-> snipCompactIfNeeded(...)
-> microcompact(...)
-> contextCollapse.applyCollapsesIfNeeded(...)
-> autocompact(...)
-> 如 compact 成功则 buildPostCompactMessages(...)
-> 调模型流式请求
-> 如 413 / media / max_output_tokens
   -> collapse drain / reactive compact / retry / meta resume
-> 如正常 assistant 响应
   -> post-sampling hooks
   -> stop hooks
-> 如 stop hooks 阻塞
   -> 注入 blockingErrors
   -> state = next
   -> continue
-> 如 tool_use
   -> runTools(...)
   -> 下一轮
```

### 23.1 进入 API 前，`queryLoop` 先跑四层上下文治理

在真正请求模型前，`queryLoop()` 会依次处理：

1. `applyToolResultBudget(...)`
2. `snipCompactIfNeeded(...)`
3. `microcompact(...)`
4. `contextCollapse.applyCollapsesIfNeeded(...)`
5. `autocompact(...)`

这几层不是互斥关系，而是递进关系：

- tool result budget
  - 先限制超大工具结果
- snip
  - 剪掉部分历史
- microcompact
  - 细粒度处理 tool results
- context collapse
  - 把历史折叠成投影视图
- autocompact
  - 真正做摘要式压缩

所以 `query()` 每轮真正送给模型的 `messagesForQuery`，通常已经不是 REPL 原始消息数组。

### 23.2 `autocompact` 成功后，不是“结束本轮”，而是“在新消息面上继续本轮”

这一点很容易误解。

当 `autocompact(...)` 返回 `compactionResult` 时，`queryLoop()` 会：

```text
buildPostCompactMessages(compactionResult)
-> yield postCompactMessages
-> messagesForQuery = postCompactMessages
-> 继续当前 queryLoop 这一次调用
```

也就是说，compact 不是一个额外旁路，而是当前回合内部的一次状态替换。  
这就是为什么压缩后模型还能无缝继续当前任务。

### 23.3 withheld error 恢复链：413 和 media error 不会立刻浮到用户面前

在流式响应完成后，如果最后一条 assistant message 是：

- prompt-too-long
- media-size error

`queryLoop()` 不会马上把它暴露出去，而是优先尝试恢复。

恢复优先级大致是：

```text
prompt-too-long
-> 先尝试 contextCollapse.recoverFromOverflow(...)
-> 不行再 tryReactiveCompact(...)
-> 还不行才 surface error

media-size error
-> 直接 tryReactiveCompact(...)
-> 还不行才 surface error
```

这意味着用户看到的很多“没报错但系统自己继续了一轮”，底层其实是 `queryLoop` 在做自动恢复。

### 23.4 max_output_tokens 也有自己的重试子链

如果最后一条是 `max_output_tokens` 相关错误，链路又不一样：

1. 若当前还没做过 slot escalation
   - 先把 `maxOutputTokensOverride` 提升
   - 同样请求再跑一次
2. 如果已经提升过，仍然被截断
   - 注入一条 meta recovery message
   - 提示模型“直接续写，不要道歉，不要 recap”
3. 超过恢复次数上限
   - 才真正把错误浮出来

所以 `queryLoop` 自己内含了一套“截断续跑协议”。

### 23.5 `stop hooks` 是“模型回复后、是否允许继续”的最后一道闸

正常 assistant 响应结束后，`queryLoop()` 会跑：

- `executePostSamplingHooks(...)`
- `handleStopHooks(...)`

其中：

- post-sampling hooks
  - 更像观察和后处理
- stop hooks
  - 直接决定当前回合能不能继续往下走

`handleStopHooks(...)` 的结果分三种：

1. `preventContinuation`
   - 当前回合直接结束
2. `blockingErrors.length > 0`
   - 把 blocking errors 作为新消息注入
   - 重新进入下一轮 `queryLoop`
3. 无阻塞
   - 正常继续 tool_use 或结束

所以 stop hooks 在语义上很像：

- “模型响应后的策略审查器”

### 23.6 stop-hook blocking 为什么会形成新一轮 query

当 stop hook 返回 blocking errors 时，`queryLoop()` 会构造一个新的 `State`：

- `messages = [...messagesForQuery, ...assistantMessages, ...blockingErrors]`
- `stopHookActive = true`
- `transition.reason = 'stop_hook_blocking'`

然后：

- `state = next`
- `continue`

也就是说，stop hook 并不是把错误显示完就结束，而是把错误写回消息历史，让模型下一轮基于这条“阻塞原因”继续修正。

这一步很关键，它解释了为什么某些 hook 看起来像“自动打回重做”。

### 23.7 中断和 streamingToolExecutor 也有补全逻辑

如果流式阶段中途中断，`queryLoop()` 会先处理：

- `streamingToolExecutor.getRemainingResults()`

或者：

- `yieldMissingToolResultBlocks(...)`

目的只有一个：

- 避免 assistant 已经发出了 `tool_use`
- 但 transcript 里缺失对应 `tool_result`

所以即使用户打断，本轮消息协议也尽量保持闭合。

### 23.8 这一块补完后，`queryLoop` 的本质更准确了

之前可以把它粗略说成“模型主循环”，但补完整后更准确的说法应该是：

```text
queryLoop 不是单纯的 LLM 调用循环，
而是一个负责上下文治理、错误恢复、hook 审查、工具协议闭合的多回合状态机
```

如果把这一层和前面的工具链拼起来，最完整的理解应该是：

- 输入层决定这次要不要进入模型
- `queryLoop` 决定这次如何安全、可恢复地跑完整轮
- 工具层决定真实副作用如何执行并回流

## 24. `StreamingToolExecutor` 深入调用链

此前文档已经提到：

- `queryLoop()` 在 streaming 模式下会创建 `StreamingToolExecutor`
- 中断时会调用 `getRemainingResults()` 补齐 `tool_result`

但还没有把它内部的并发和顺序策略拆开。  
对应文件：

- [`services/tools/StreamingToolExecutor.ts`](../services/tools/StreamingToolExecutor.ts)

主链可以压成：

```text
queryLoop()
-> new StreamingToolExecutor(tools, canUseTool, toolUseContext)
-> assistant 流中不断出现 tool_use block
-> addTool(block, assistantMessage)
-> processQueue()
-> executeTool(tool)
-> runToolUse(...)
-> 收集 progress / final tool_result / contextModifier
-> 按收到顺序依次 yield
-> 若中断/错误/fallback
   -> getRemainingResults()
   -> 生成 synthetic tool_result
```

### 24.1 `StreamingToolExecutor` 维护的是“按接收顺序排列的工具队列”

内部核心状态是：

- `tools: TrackedTool[]`
- `toolUseContext`
- `hasErrored`
- `erroredToolDescription`
- `siblingAbortController`
- `discarded`

每个 `TrackedTool` 又带：

- `id`
- `block`
- `assistantMessage`
- `status`
- `isConcurrencySafe`
- `pendingProgress`
- `results`
- `contextModifiers`

所以它不是“来一个工具就立刻 fire-and-forget”，而是：

- 先把所有流式到达的工具块登记进一个有序执行表

### 24.2 `addTool(...)` 先判断工具是否存在，再推断并发安全性

调用链是：

```text
addTool(block, assistantMessage)
-> findToolByName(...)
-> inputSchema.safeParse(block.input)
-> toolDefinition.isConcurrencySafe(parsedInput)
-> push TrackedTool(status='queued')
-> processQueue()
```

如果工具名根本不存在，它不会抛异常，而是直接构造一条已完成的错误 `tool_result`。  
所以 streaming 执行器本身就承担了一部分“协议自愈”责任。

### 24.3 并发策略不是全局并发，而是“并发安全工具可以并跑，非并发工具必须独占”

核心判定在：

- `canExecuteTool(isConcurrencySafe)`

规则是：

1. 当前没有正在执行的工具
   - 任何工具都可以启动
2. 当前已有执行中的工具
   - 只有当新工具 `isConcurrencySafe === true`
   - 且所有正在执行的工具也都 `isConcurrencySafe === true`
   - 才允许并发启动

所以这里不是简单的“最大并发数 N”，而是：

- 基于工具语义的并发隔离

### 24.4 `processQueue()` 的关键不是快，而是保证顺序语义

`processQueue()` 会顺序遍历 `tools`：

- `queued` 就尝试启动
- 如果遇到一个不能启动的非并发工具，就直接停止往后看

这意味着后面的并发安全工具，也不会越过前面的独占工具抢跑。  
因此它保证的是：

- 结果输出顺序不打乱
- 独占工具不会被后来的安全工具“穿透”

### 24.5 `executeTool(...)` 会把工具执行变成三类产物

内部可以把结果分成三类：

1. `pendingProgress`
   - 进度消息
   - 需要尽快往外吐
2. `results`
   - 最终 `tool_result`
3. `contextModifiers`
   - 对 `ToolUseContext` 的增量修改

也就是说，流式工具执行器不仅要处理“消息”，还要处理：

- 工具对后续上下文的累积影响

### 24.6 sibling abort：一个 Bash 并发失败时，要尽快杀掉兄弟进程

执行器专门创建了：

- `siblingAbortController = createChildAbortController(toolUseContext.abortController)`

注释里写得很明确：

- 当某个 Bash 工具报错时
- 并发中的同级子进程要尽快停掉
- 但不能直接把父级 `abortController` 也打掉

所以它做的是：

- 同批工具间的局部熔断
- 而不是整轮 query 级别的硬中断

### 24.7 synthetic error message 是 streaming 失败恢复的关键

当某个工具不该继续真实执行时，执行器不会让 transcript 留空，而会造一条 synthetic `tool_result`。  
来源主要有三类：

1. `sibling_error`
2. `user_interrupted`
3. `streaming_fallback`

其中：

- `user_interrupted`
  - 会用 `REJECT_MESSAGE`
- `streaming_fallback`
  - 明确写成“tool execution discarded”

这保证了即使 streaming 失败或被打断，assistant 先前发出的 `tool_use` 也不会悬空。

### 24.8 `discard()` 不是取消父流程，而是放弃这次 streaming 尝试的结果

`discard()` 只会把：

- `discarded = true`

后续 `getAbortReason(...)` 就会把尚未完成的工具映射成：

- `streaming_fallback`

所以它的语义不是：

- “整轮结束”

而是：

- “这次 streaming attempt 的工具结果不要再信了，补 synthetic result 收尾”

### 24.9 中断语义还会区分工具自己的 `interruptBehavior()`

`getAbortReason(...)` 里对用户中断做了细分：

- 如果 `abortController.reason === 'interrupt'`
- 只有 `interruptBehavior() === 'cancel'` 的工具才会被取消

否则：

- 返回 `null`
- 让这类工具继续执行

所以流式工具执行器不是简单响应 Esc，而是尊重工具本身声明的中断语义。

### 24.10 这一层补完后的准确定位

把 `StreamingToolExecutor` 压缩成一句话：

```text
它是 query 流式 tool_use 模式下的“有序并发执行器 + 协议修复器”，
负责在不打乱 transcript 语义的前提下并跑安全工具，并在错误、
中断或 fallback 时补齐 synthetic tool_result
```

## 25. `tasks/LocalShellTask/LocalShellTask.tsx` 深入调用链

前面的文档已经提到：

- `runShellCommand(...)` 会把长命令接到 `LocalShellTask`
- `LocalShellTask` 负责后台任务、watchdog、notification、cleanup

但那一层更多还是职责概览。  
如果继续往文件内部拆，这个模块本质上是在维护一个“本地 shell 任务状态机”。

对应文件：

- [`tasks/LocalShellTask/LocalShellTask.tsx`](../tasks/LocalShellTask/LocalShellTask.tsx)

把这条链压成总图，大致是：

```text
runShellCommand(...)
-> registerForeground(...) 或 spawnShellTask(...)
-> registerTask(taskState)
-> 任务运行中写 TaskOutput
-> backgroundTask(...) / backgroundExistingForegroundTask(...)
-> startStallWatchdog(...)
-> shellCommand.result.then(...)
-> flushAndCleanup(shellCommand)
-> updateTaskState(...)
-> enqueueShellNotification(...)
-> evictTaskOutput(taskId)
```

### 25.1 这个文件真正维护的是 `AppState.tasks` 里的 shell 任务状态

无论前台还是后台，`LocalShellTask` 都会把任务实体注册进：

- `AppState.tasks`

状态对象大致包含：

- `taskId`
- `type: 'local_bash'`
- `status`
- `command`
- `description`
- `toolUseId`
- `shellCommand`
- `unregisterCleanup`
- `isBackgrounded`
- `lastReportedTotalLines`
- `agentId`
- `kind`

所以这个模块不是“命令执行器”，而是：

- shell 任务在全局状态树里的注册与迁移中心

### 25.2 `spawnShellTask(...)`：一开始就按后台任务托管

这条链对应“显式后台化”或“直接后台 spawn”的路径：

```text
spawnShellTask(input, context)
-> 取 shellCommand.taskOutput.taskId 作为 taskId
-> registerCleanup(...)
-> 构造 LocalShellTaskState
   - status: 'running'
   - isBackgrounded: true
   - shellCommand 挂上去
-> registerTask(taskState, setAppState)
-> shellCommand.background(taskId)
-> startStallWatchdog(...)
-> shellCommand.result.then(...)
```

这里有两个很关键的设计点：

1. `taskId` 直接复用 `taskOutput.taskId`
   - 这样磁盘输出和任务表天然对齐
2. 一开始就 `isBackgrounded: true`
   - 这不是“先前台再切换”
   - 而是直接进入后台托管路径

### 25.3 `registerForeground(...)`：只登记，不接管完成态

这条链比 `spawnShellTask(...)` 更容易被忽略。

`registerForeground(...)` 做的事情只有：

```text
registerForeground(...)
-> registerCleanup(...)
-> 构造 LocalShellTaskState
   - status: 'running'
   - isBackgrounded: false
   - shellCommand 仍挂着
-> registerTask(...)
-> return taskId
```

它**不会**：

- 调 `shellCommand.background(...)`
- 启动 watchdog
- 挂 `shellCommand.result.then(...)`

所以 `registerForeground(...)` 的本质不是后台化，而是：

- 先把一个正在前台跑的长任务记进任务表里
- 为后续可能的后台切换做准备

### 25.4 前台转后台有两条不同子链

当前台命令后来决定转后台时，有两个入口：

1. `backgroundTask(taskId, getAppState, setAppState)`
2. `backgroundExistingForegroundTask(taskId, shellCommand, description, setAppState, toolUseId?)`

两者都做“原地后台化”，但适用场景不同。

#### 25.4.1 `backgroundTask(...)`

它更依赖任务表中的现有状态：

```text
backgroundTask(taskId, ...)
-> 从 getAppState().tasks[taskId] 取 task
-> 校验 isLocalShellTask / !isBackgrounded / shellCommand 存在
-> shellCommand.background(taskId)
-> setAppState(...) 把 isBackgrounded 设为 true
-> startStallWatchdog(...)
-> 挂 shellCommand.result.then(...)
```

它适合：

- 任务已经完整登记在状态树里
- 后台化时可以直接从 state 把 description / toolUseId / kind / agentId 全拿出来

#### 25.4.2 `backgroundExistingForegroundTask(...)`

这条链是为竞态场景准备的。  
它会直接拿调用方手里的：

- `taskId`
- `shellCommand`
- `description`

然后只从 state 里补一部分字段，比如：

- `agentId`

主链是：

```text
backgroundExistingForegroundTask(...)
-> shellCommand.background(taskId)
-> setAppState(...) 把 isBackgrounded 设为 true
-> startStallWatchdog(...)
-> 挂 shellCommand.result.then(...)
```

和 `backgroundTask(...)` 很像，但它避免了“再从 state 重新找 shellCommand”这一步。  
这条链主要是为了解决：

- auto-background timer 已经触发
- 前台任务早就注册过
- 但不希望重复 registerTask / 重复发 task_started

所以它是一个“避免重复注册和重复副作用”的竞态收束函数。

### 25.5 `backgroundAll(...)`：批量切换不仅管 Bash，还管 Agent

`backgroundAll(...)` 做的不是简单遍历 bash：

```text
backgroundAll(...)
-> 找出所有 foreground bash tasks
-> 对每个 taskId 调 backgroundTask(...)
-> 找出所有 foreground agent tasks
-> 对每个 taskId 调 backgroundAgentTask(...)
```

也就是说，在 UI 上 `Ctrl+B` 这类动作对应的其实是一个跨任务类型的批量迁移器。  
它不只作用于 shell，也同时作用于 agent task。

### 25.6 `startStallWatchdog(...)` 的逻辑比“超时提醒”严格得多

这一层之前只提了用途，没有拆机制。

它的完整判定逻辑大致是：

```text
startStallWatchdog(taskId, ...)
-> 每 5 秒检查一次 outputPath 文件大小
-> 若文件继续增长
   -> 更新 lastSize / lastGrowth
-> 若 45 秒都没有增长
   -> tailFile(outputPath, 1024)
   -> looksLikePrompt(content)
   -> 若像交互提示
      -> enqueuePendingNotification(...)
      -> 停止 watchdog
   -> 若不像交互提示
      -> 重置 lastGrowth，继续观察
```

这里最关键的是：

- “慢”不会触发提醒
- “像卡在交互提示上”才会提醒

### 25.7 `looksLikePrompt(...)` 用的是最后一行模式匹配

`looksLikePrompt(...)` 不分析整段输出，只看 tail 的最后一行，匹配例如：

- `(y/n)`
- `[y/n]`
- `(yes/no)`
- `Press any key`
- `Press Enter`
- `Continue?`
- `Overwrite?`
- 以及一类以问句收尾的 directed question

所以 stall watchdog 的目标不是“所有无输出任务”，而是：

- 可能真的被终端交互卡住、而模型有能力改写命令重试的那一类任务

### 25.8 stall notification 为什么故意不带 `<status>`

watchdog 触发时发的是一条：

- `<task_notification>`

但故意**不带** `<status>`。  
原因在代码注释里写得很清楚：

- SDK emitter 会把 `<status>` 当终态信号
- 如果随便塞一个未知值，消费者可能误把任务当成 completed

所以这类 stall 提醒本质上是：

- “任务还在跑，只是我觉得它卡在交互提示上了”

而不是：

- “任务已经结束”

### 25.9 `enqueueShellNotification(...)` 先做 notified 去重，再发真正的完成通知

完成通知链路不是直接 enqueue，而是先：

```text
enqueueShellNotification(...)
-> updateTaskState(taskId, ...)
-> 如果 task.notified 已经是 true
   -> 直接 return
-> 否则把 notified 设成 true
-> abortSpeculation(setAppState)
-> 生成 summary / outputPath / status XML
-> enqueuePendingNotification(...)
```

这里有两个容易漏掉的关键点：

1. `task.notified` 是原子去重标记
   - 防止重复发送完成通知
2. `abortSpeculation(setAppState)`
   - 背景任务状态一变，prompt suggestion 的 speculative 结果可能就过期了
   - 因此要主动废弃旧推测

所以完成通知不仅影响消息队列，也会影响提示建议系统。

### 25.10 `markTaskNotified(...)` 是专门为竞态抑制准备的

这个函数很小，但语义很重要：

```text
markTaskNotified(taskId, setAppState)
-> 如果 task.notified 已是 true，保持不变
-> 否则设为 true
```

它的用途不是一般完成态，而是：

- 当后台化和任务完成刚好 race 在一起时
- tool result 已经携带了完整输出
- 不希望随后又补发一条 `<task_notification>`

所以这是一个专门用于“通知抑制”的竞态闸门。

### 25.11 完成态真正的收束链

无论是：

- `spawnShellTask(...)`
- `backgroundTask(...)`
- `backgroundExistingForegroundTask(...)`

最终都会收敛到一条共同尾链：

```text
shellCommand.result.then(async result => {
  cancelStallWatchdog()
  await flushAndCleanup(shellCommand)
  updateTaskState(...)
  cleanupFn?.()
  enqueueShellNotification(...)
  evictTaskOutput(taskId)
})
```

其中每一步的职责分别是：

- `cancelStallWatchdog()`
  - 停止继续观察卡顿
- `flushAndCleanup(shellCommand)`
  - 先 `taskOutput.flush()`
  - 再 `shellCommand.cleanup()`
- `updateTaskState(...)`
  - 把 `status/result/endTime` 写回状态树
  - 并清空 `shellCommand`
- `cleanupFn?.()`
  - 释放通过 `registerCleanup(...)` 登记的清理动作
- `enqueueShellNotification(...)`
  - 往消息队列投递完成/失败/被杀通知
- `evictTaskOutput(taskId)`
  - 清理输出缓存

这条链说明，后台任务“结束”并不只是子进程退出，而是一个显式的多步收尾事务。

### 25.12 `flushAndCleanup(...)` 为什么独立抽出来

`flushAndCleanup(...)` 很短，只做：

```text
await shellCommand.taskOutput.flush()
shellCommand.cleanup()
```

但它被单独抽出来的意义是：

- 确保磁盘输出先落完
- 再做底层资源清理

也就是说，通知系统读到的 `outputPath`，默认应当已经是可稳定读取的结果，而不是一份还没 flush 完的半成品。

### 25.13 `unregisterForeground(...)` 说明“没后台化就完成”的任务要从状态树移除

如果前台长任务最后并没有被后台化，而是直接结束，那么：

- `unregisterForeground(taskId, setAppState)`

会把它从 `AppState.tasks` 里删掉，并调用 `cleanupFn`。  
它只在：

- 仍是 foreground
- `isBackgrounded === false`

时才会移除。  
所以这个函数的作用是：

- 避免前台临时任务在状态树里残留成假后台任务

### 25.14 这一层补完后的准确定位

把 `LocalShellTask.tsx` 压缩成一句话：

```text
它不是 BashTool 的附属小工具，
而是负责“本地 shell 任务如何进入全局任务系统、如何从前台迁到后台、
如何识别交互卡顿、如何以去重通知和完整清理结束”的任务状态机
```

所以如果从系统分层看：

- `BashTool`
  - 决定要不要跑命令、如何把命令接入 runtime
- `runShellCommand`
  - 决定前台执行、何时后台化、如何轮询输出
- `LocalShellTask`
  - 决定后台任务怎样在全局状态树里生存、迁移、通知、收尾

## 26. `services/compact/compact.ts` 深入调用链

前面的文档已经从 `queryLoop()` 视角写过：

- `autocompact(...)`
- `reactive compact`
- `buildPostCompactMessages(...)`

但 `compact.ts` 本身内部其实还有一条完整的“压缩生产线”。  
对应文件：

- [`services/compact/compact.ts`](../services/compact/compact.ts)

主链可以压成：

```text
compactConversation(...) / partialCompactConversation(...)
-> executePreCompactHooks(...)
-> streamCompactSummary(...)
-> PTL retry 时 truncateHeadForPTLRetry(...)
-> 清理 readFileState / nested memory
-> createPostCompactFileAttachments(...)
-> createAsyncAgentAttachmentsIfNeeded(...)
-> createPlanAttachment / createPlanModeAttachment / createSkillAttachment
-> 重新追加 deferred tools / agent listing / MCP instruction attachments
-> processSessionStartHooks('compact')
-> createCompactBoundaryMessage(...)
-> summaryMessages
-> executePostCompactHooks(...)
-> buildPostCompactMessages(...)
```

### 26.1 `buildPostCompactMessages(...)` 定义了 compact 后消息面的标准形状

这个函数很小，但很关键：

```text
boundaryMarker
-> summaryMessages
-> messagesToKeep（可选）
-> attachments
-> hookResults
```

所以 compact 结果不是“只剩一条总结”，而是一组结构化消息面重建结果。

### 26.2 `compactConversation(...)` 的第一步不是摘要，而是 pre-compact hooks

真正的入口链是：

```text
compactConversation(...)
-> onCompactProgress(hooks_start: pre_compact)
-> executePreCompactHooks(...)
-> mergeHookInstructions(...)
-> getCompactPrompt(customInstructions)
-> createUserMessage(summaryRequest)
-> streamCompactSummary(...)
```

这说明 compact 的 prompt 并不是固定模板，而是会先经过 hook 层改写。  
因此 compact 子系统本身也是可插拔的。

### 26.3 compact 自己也有 prompt-too-long 重试链

`streamCompactSummary(...)` 返回的内容如果本身就是 PTL 错误，  
`compactConversation(...)` 不会立刻失败，而会：

```text
truncateHeadForPTLRetry(messagesToSummarize, summaryResponse)
-> 缩短待摘要消息
-> 重写 retryCacheSafeParams.forkContextMessages
-> 再次 streamCompactSummary(...)
```

所以 compact 本身也内建了一层“摘要请求的自恢复”。

### 26.4 compact 成功后，第一件事是清理旧上下文缓存

得到 summary 后，链路会先做：

- `preCompactReadFileState = cacheToObject(context.readFileState)`
- `context.readFileState.clear()`
- `context.loadedNestedMemoryPaths?.clear()`

这一步的语义是：

- 旧上下文已经被压缩
- 文件读取缓存和嵌套 memory 路径也要重新建立

所以 compact 不只是消息数组变化，也会重置一部分运行时缓存。

### 26.5 post-compact attachments 是 compact 子系统真正复杂的部分

compact 后不是只保留 summary，还会并行重建一批附件：

1. `createPostCompactFileAttachments(...)`
2. `createAsyncAgentAttachmentsIfNeeded(...)`
3. `createPlanAttachmentIfNeeded(...)`
4. `createPlanModeAttachmentIfNeeded(...)`
5. `createSkillAttachmentIfNeeded(...)`

它们分别保证：

- 最近文件上下文
- 异步 agent 状态
- plan 内容
- 当前 plan mode 约束
- 已调用 skill 的内容

在 compact 后仍然能被模型继续看到。

### 26.6 compact 还会重新广播 delta attachments

除了恢复显式附件，`compactConversation(...)` 还会重新附加：

- `getDeferredToolsDeltaAttachment(...)`
- `getAgentListingDeltaAttachment(...)`
- `getMcpInstructionsDeltaAttachment(...)`

原因是：

- compaction 吃掉了先前的 delta attachments
- post-compact 第一轮需要重新拿到工具、agent、MCP 的最新上下文

所以 compact 后的“新世界状态”不是靠 summary 单独承载，而是靠：

- summary
- attachments
- delta attachments

一起重建。

### 26.7 `processSessionStartHooks('compact')` 说明 compact 后要像“新会话开局”一样重新注入一层钩子结果

这一步在结构上很重要：

```text
onCompactProgress(hooks_start: session_start)
-> processSessionStartHooks('compact', { model })
-> hookMessages
```

这说明 compact 后的下一轮，系统会把压缩后的消息面当作一个“新起点”。  
因此 session-start hooks 不只在启动时跑，也会在 compact 后重新跑一次。

### 26.8 boundary marker 不只是分隔线，还携带恢复元数据

`createCompactBoundaryMessage(...)` 创建的 boundary marker 会被进一步补充：

- `preCompactDiscoveredTools`
- `preservedSegment`（partial compact 路径）

这意味着 compact boundary 不只是 UI 上的一条分隔线，而是：

- 后续恢复 preserved segment
- 保留已发现工具集合
- 维护 transcript 连通性

的元数据承载点。

### 26.9 `partialCompactConversation(...)` 和全量 compact 的差异在于“保哪一段”

部分压缩有两个方向：

1. `from`
   - 总结 pivot 之后
   - 保留前缀
2. `up_to`
   - 总结 pivot 之前
   - 保留后缀

因此它会额外维护：

- `messagesToKeep`
- `annotateBoundaryWithPreservedSegment(...)`

这样 loader 才能把：

- boundary
- kept messages
- 原有 parent/child 关系

重新接起来。

### 26.10 full compact 和 partial compact 共享一条“后处理骨架”

无论是：

- `compactConversation(...)`
- `partialCompactConversation(...)`

都会共享这些后处理步骤：

- 清理 read/memory 状态
- 恢复 file/agent/plan/skill attachments
- 重新广播 delta attachments
- 跑 `processSessionStartHooks('compact')`
- 跑 `executePostCompactHooks(...)`
- 返回标准 `CompactionResult`

也就是说，差别主要在：

- 摘要哪段消息
- 哪段 `messagesToKeep`
- boundary 如何标 preserved segment

而不是后半段恢复链。

### 26.11 `executePostCompactHooks(...)` 是 compact 结束前的最后一层策略注入

在结果返回前还会执行：

```text
executePostCompactHooks({
  trigger,
  compactSummary: summary,
})
```

它产出的 `userDisplayMessage` 会和 pre-compact hooks 的展示信息拼在一起。  
所以 compact 前后都允许 hook 参与：

- 改 prompt
- 改显示
- 改后续行为提示

### 26.12 这一层补完后的准确定位

把 `services/compact/compact.ts` 压缩成一句话：

```text
它不是一个“把历史总结一下”的简单工具，
而是一条负责生成摘要、处理 PTL 重试、清理旧缓存、恢复关键附件、
重新广播系统 delta、并通过 boundary 元数据重建 post-compact 世界状态的上下文重构流水线
```

## 27. `services/tools/toolExecution.ts` 深入调用链

前面的文档已经写过：

- `runToolUse(...)`
- `canUseTool`
- Bash 权限链
- `StreamingToolExecutor`

但真正把：

- 输入校验
- PreToolUse hooks
- permission 决策合流
- tool.call
- PostToolUse / Failure hooks
- tool_result 落盘与消息封装

串起来的核心文件，其实是：

- [`services/tools/toolExecution.ts`](../services/tools/toolExecution.ts)

主链可以压成：

```text
runToolUse(toolUse, assistantMessage, ...)
-> findToolByName(...)
-> streamedCheckPermissionsAndCallTool(...)
-> checkPermissionsAndCallTool(...)
-> inputSchema.safeParse(...)
-> tool.validateInput(...)
-> runPreToolUseHooks(...)
-> resolveHookPermissionDecision(...)
-> canUseTool(...)
-> tool.call(...)
-> processToolResultBlock(...) / processPreMappedToolResultBlock(...)
-> runPostToolUseHooks(...)
-> runPostToolUseFailureHooks(...)
-> 返回 MessageUpdateLazy[]
```

### 27.1 `runToolUse(...)` 先解决“这个工具到底是谁”

入口第一步并不直接执行，而是：

```text
runToolUse(...)
-> findToolByName(toolUseContext.options.tools, toolName)
-> 找不到时再回退到 getAllBaseTools() 别名匹配
```

所以这里除了正常查当前工具池，还会处理：

- deprecated alias
- 旧 transcript 里的历史工具名

这保证了工具系统对旧会话有一定兼容性。

### 27.2 不存在的工具不会抛异常，而会被转写成错误 `tool_result`

如果工具最终还是找不到，`runToolUse(...)` 直接构造：

- `<tool_use_error>Error: No such tool available ...</tool_use_error>`

并作为一条 user message 返回。  
这和前面流式执行器的做法一致，说明整个工具层都坚持：

- transcript 协议必须闭合
- 即使失败，也要给模型一条结构化结果

### 27.3 `streamedCheckPermissionsAndCallTool(...)` 负责把“progress + final result”统一成一个异步流

这一层是桥接层：

```text
streamedCheckPermissionsAndCallTool(...)
-> 创建 Stream<MessageUpdateLazy>()
-> 调 checkPermissionsAndCallTool(...)
-> onToolProgress(...) 时 stream.enqueue(progress message)
-> Promise resolve 后把最终 message 逐条 enqueue
-> finally stream.done()
```

所以它的职责不是业务判断，而是：

- 把底下的 Promise 风格执行流程，包装成上层可逐步消费的异步消息流

### 27.4 `checkPermissionsAndCallTool(...)` 的第一段是“输入合法化”

真正的执行主链开头是：

```text
checkPermissionsAndCallTool(...)
-> tool.inputSchema.safeParse(input)
-> buildSchemaNotSentHint(...)
-> tool.validateInput?.(...)
```

这里分成两层：

1. schema 层
   - Zod 类型结构校验
2. 语义层
   - 每个工具自己的 `validateInput`

所以工具调用不是“只要 JSON 形状对就行”，还会做工具域内的额外合法性验证。

### 27.5 deferred tool schema 缺失时，toolExecution 会主动告诉模型怎么补救

`buildSchemaNotSentHint(...)` 很值得单独提。  
当 deferred tool 的 schema 并没发给 API，模型常会把：

- array
- number
- boolean

错误地生成为 string。  
这时 toolExecution 不只报 Zod 错误，还会补一条提示，明确告诉模型：

- 先调用 `ToolSearch`
- `select:<tool>`
- 再重试

所以这一层不只是报错，还承担“给模型补救路径”的责任。

### 27.6 PreToolUse hooks 会先于权限判断执行

`checkPermissionsAndCallTool(...)` 在真正走权限系统前，会先跑：

- `runPreToolUseHooks(...)`

可能产生的结果包括：

- `message`
- `hookPermissionResult`
- `hookUpdatedInput`
- `preventContinuation`
- `stopReason`
- `additionalContext`
- `stop`

这说明 pre-tool hooks 的能力非常强，不只是“看看日志”，而是能：

- 改输入
- 直接给权限结论
- 附加上下文
- 甚至直接 stop 当前工具

### 27.7 hook 和权限系统在 `resolveHookPermissionDecision(...)` 汇流

pre-hook 结束后，不是直接调用 `canUseTool(...)`，而是先：

- `resolveHookPermissionDecision(...)`

它会把：

- hook 给出的 permissionResult
- 正常的 `canUseTool(...)`
- hook 更新后的输入

合并成一个统一的 `permissionDecision`。  
所以这里是真正的“hook 判断”和“权限系统判断”的汇合点。

### 27.8 permission 被拒绝时，toolExecution 还负责跑 `PermissionDenied` hooks

如果最终 `permissionDecision.behavior !== 'allow'`，链路会：

1. 生成错误 `tool_result`
2. 把审批附带的 `contentBlocks` / `imagePasteIds` 也一起写进去
3. 若是 auto-mode classifier deny
   - 继续跑 `executePermissionDeniedHooks(...)`
   - hook 允许的话，再追加一条 meta message，告诉模型“现在可重试”

也就是说，permission deny 并不是死路，它本身也是一个可被 hooks 改写的阶段。

### 27.9 真正执行工具之前，会把 observable input 和 call input 分开

这一段是 toolExecution 里非常细但很关键的兼容层。

链路大致是：

```text
processedInput = parsedInput.data
-> backfillObservableInput?(clone)
-> hooks / permission 看到 processedInput
-> 真正 tool.call(...) 用 callInput
-> 对 file_path 等字段做回填，避免 transcript hash 漂移
```

这意味着：

- hooks / logging / permission 看到的是“补齐后的可观察输入”
- 具体 tool.call 仍尽量保留模型原始输入语义

这一步主要是为了：

- 避免路径被扩展后影响 transcript
- 避免 VCR fixture / hash 不稳定

### 27.10 `tool.call(...)` 之后，toolExecution 负责把结果重新包装成统一消息协议

成功路径大致是：

```text
tool.call(...)
-> mapToolResultToToolResultBlockParam(...)
-> processPreMappedToolResultBlock(...) 或 processToolResultBlock(...)
-> createUserMessage(tool_result)
-> 如有 structured_output 再补 attachment
-> 如有 newMessages 再追加
```

所以具体工具实现可以各有各的返回结构，但最后都会被压回统一：

- `tool_result`
- `attachment`
- `newMessages`

三种通道。

### 27.11 PostToolUse hooks 在 MCP 工具和普通工具上有一个分叉

跑完工具结果后，会进入：

- `runPostToolUseHooks(...)`

这里有个关键分叉：

1. 普通工具
   - 先落主 `tool_result`
   - hooks 消息直接并入返回结果
2. MCP 工具
   - hooks 可以先更新 `updatedMCPToolOutput`
   - 等 hook 改完后再统一 addToolResult

所以 MCP 工具的 hooks 更像：

- 有机会修改最终输出再写回 transcript

### 27.12 失败路径不是简单 catch，而是独立的 `PostToolUseFailure` 子链

如果 `tool.call(...)` 抛错，链路是：

```text
catch(error)
-> formatError(error)
-> runPostToolUseFailureHooks(...)
-> 返回错误 tool_result
-> 再追加 failure hook messages
```

也就是说，失败路径和成功路径一样，也有自己的 post-hook 处理阶段。  
这保证了：

- 失败同样可被观测
- 失败同样可附加上下文或遥测信息

### 27.13 这一层补完后的准确定位

把 `toolExecution.ts` 压缩成一句话：

```text
它是整个工具系统真正的执行中枢，
负责把“模型发来的 tool_use”变成一条经过输入校验、hooks、权限决策、
真实执行、结果包装、失败恢复后仍保持 transcript 协议闭合的统一执行流水线
```

## 28. `query/stopHooks.ts` 深入调用链

前面的文档已经讲过：

- `queryLoop()` 最后会调用 `handleStopHooks(...)`
- stop hooks 可能阻塞 continuation

但 `handleStopHooks(...)` 本身不只跑 stop hooks，它还串着一批“回合结束后台副链”。  
对应文件：

- [`query/stopHooks.ts`](../query/stopHooks.ts)

主链可以压成：

```text
handleStopHooks(...)
-> 组 stopHookContext
-> saveCacheSafeParams(...)
-> jobClassifier.classifyAndWriteState(...)（可选）
-> executePromptSuggestion(...)（可选）
-> executeExtractMemories(...)（可选）
-> executeAutoDream(...)（可选）
-> cleanupComputerUseAfterTurn(...)（可选）
-> executeStopHooks(...)
-> 汇总 blockingErrors / hook summary / task completed / teammate idle
-> 返回 { blockingErrors, preventContinuation }
```

### 28.1 `handleStopHooks(...)` 一开始先构造的是“完整回合上下文快照”

它会先组一个：

- `stopHookContext`

其中包含：

- `messages`
- `systemPrompt`
- `userContext`
- `systemContext`
- `toolUseContext`
- `querySource`

这说明 stop-hook 阶段看到的不是单条 assistant message，而是：

- 当前回合完整上下文快照

### 28.2 stop-hooks 之前会先把 cache-safe params 落盘

如果 `querySource` 是：

- `repl_main_thread`
- `sdk`

就会：

- `saveCacheSafeParams(createCacheSafeParams(stopHookContext))`

这一步服务的不是 stop hook 本身，而是：

- REPL `/btw`
- side_question SDK control_request
- prompt suggestion 等后续功能

所以 stop-hook 阶段其实也是一轮“回合后快照持久化”。

### 28.3 回合结束时还会触发几条后台副链

在真正跑 `executeStopHooks(...)` 之前，`handleStopHooks(...)` 还可能 fire-and-forget：

1. `jobClassifier.classifyAndWriteState(...)`
2. `executePromptSuggestion(...)`
3. `executeExtractMemories(...)`
4. `executeAutoDream(...)`
5. `cleanupComputerUseAfterTurn(...)`

这些都说明：

- “一个回合结束”不仅是停止生成文本
- 还是很多后台维护任务的触发点

### 28.4 `executeStopHooks(...)` 的输出本身也是一个异步流

`handleStopHooks(...)` 并不是 await 一个简单结果，而是消费：

- `executeStopHooks(...)` 返回的 async generator

这个 generator 里既可能有：

- progress message
- attachment message
- blockingError

因此 stop hook 执行本身也是可流式观察的。

### 28.5 stop hook 的总结消息是聚合后再生成的

在消费 generator 的过程中，`handleStopHooks(...)` 会持续收集：

- `hookCount`
- `hookInfos`
- `hookErrors`
- `hasOutput`
- `preventedContinuation`
- `stopReason`

然后再决定要不要生成：

- `createStopHookSummaryMessage(...)`

所以 UI 里看到的 stop-hook 总结，并不是 hook 本身直接发出来的，而是：

- `handleStopHooks(...)` 二次聚合后的结果

### 28.6 这一层补完后的准确定位

把 `stopHooks.ts` 压缩成一句话：

```text
它不是单纯的“末尾再跑几个 hook”，
而是 query 一轮结束时的后台收口层：既负责真正的 Stop/SubagentStop 审查，
也负责把 prompt suggestion、memory extraction、auto-dream、computer-use cleanup
等回合后副链挂在同一个收尾点上
```

## 29. `services/compact/sessionMemoryCompact.ts` 深入调用链

除了普通 compact 和 reactive compact 视角外，这个项目还有一条专门面向 session memory 的压缩链。  
对应文件：

- [`services/compact/sessionMemoryCompact.ts`](../services/compact/sessionMemoryCompact.ts)

这条链的作用不是“通用压缩”，而是：

- 利用 session memory 作为摘要基底
- 尽量保留最近有意义的消息
- 同时避免打破 API invariants

### 29.1 这条链首先是一套独立配置系统

文件内部维护：

- `DEFAULT_SM_COMPACT_CONFIG`
- `smCompactConfig`
- `configInitialized`

并通过：

- `initSessionMemoryCompactConfig()`
- `setSessionMemoryCompactConfig()`
- `getSessionMemoryCompactConfig()`

从 GrowthBook 拉远程配置。  
所以 session-memory compact 不是硬编码策略，而是一套可远程调参的压缩模式。

### 29.2 它先解决的不是“怎么摘要”，而是“从哪里切才能不破坏消息协议”

这里有一组很关键的辅助函数：

- `hasTextBlocks(...)`
- `getToolResultIds(...)`
- `hasToolUseWithIds(...)`
- `adjustIndexToPreserveAPIInvariants(...)`

尤其是 `adjustIndexToPreserveAPIInvariants(...)`，它会保证：

- 不拆断 `tool_use / tool_result` 对
- 不拆断同一 `message.id` 下的 thinking / tool_use streaming 片段

所以这条链首先是一个：

- “保 API 合法性”的裁剪器

### 29.3 session memory compact 的摘要源不是普通 prompt，而是 session memory 内容

它会结合：

- `getSessionMemoryContent(...)`
- `waitForSessionMemoryExtraction(...)`
- `getLastSummarizedMessageId(...)`
- `truncateSessionMemoryForCompact(...)`

来决定：

- 当前可用的 session memory 是否足够
- 哪些消息已经被 memory 覆盖
- 这次 compact 该从哪里开始

这意味着它依赖的是：

- 持续抽取出来的会话记忆

而不是临时从整段 transcript 再现算一个摘要。

### 29.4 返回结果仍然复用标准 `CompactionResult`

虽然策略不同，但最后它仍然会复用：

- `createCompactBoundaryMessage(...)`
- `annotateBoundaryWithPreservedSegment(...)`
- `buildPostCompactMessages(...)`
- `createPlanAttachmentIfNeeded(...)`
- `processSessionStartHooks('compact')`

这说明 session memory compact 不是另一套消息协议，而是：

- 在“如何决定摘要内容”这一步上不同
- 但最终仍回到统一 compact 结果格式

### 29.5 这一层补完后的准确定位

把 `sessionMemoryCompact.ts` 压缩成一句话：

```text
它是 compact 子系统的一条专门分支：
利用预先抽取的 session memory 来替代一次完整摘要，
同时通过 API invariant 保护逻辑，确保 thinking / tool_use / tool_result
这类敏感结构在裁剪后仍然合法
```

## 30. 开放问题：被引用但未在当前仓库提供实现的链路

下面两条链在当前 checkout 里只能看到调用点，看不到实现文件。它们都在 [`query.ts`](../query.ts) 中以 feature gate + `require(...)` 的方式接入：

| 模块 | require 路径 | 调用入口 | 已知职责 | 待补内容 |
| --- | --- | --- | --- | --- |
| `reactiveCompact` | `./services/compact/reactiveCompact.js` | `queryLoop()` 中 prompt-too-long / media-size 错误恢复路径 | 在 `autocompact` 之后、surface error 之前的最后一道压缩兜底 | strip-retry、media recovery 两条子链的函数级拆解 |
| `contextCollapse` | `./services/contextCollapse/index.js` | `queryLoop()` 在调 API 前的上下文治理阶段 | 把历史折叠成投影视图，并在 overflow 时尝试恢复 | staged collapse、`recoverFromOverflow(...)` 内部状态机 |

它们在 `queryLoop` 恢复链中的位置见第 23.1、23.3 节。

如果后续把这两块源码放进当前 checkout，可以按现有「总图 → 子链 → 本质定位」的三段式继续补章节。
