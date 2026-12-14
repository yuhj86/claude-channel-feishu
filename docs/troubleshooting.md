# 问题排查

## 给机器人发消息没反应

按顺序检查：

1. **Claude Code 是否在运行，且是用 channel 参数启动的**
   ```bash
   ps -eo pid,args | grep -E "claude|server.ts" | grep -v grep
   ```
   应该能看到 `claude --dangerously-load-development-channels plugin:feishu@...`，以及它下面的 `bun server.ts`。

2. **插件是否连上** —— 在 Claude Code 里运行 `/mcp`，看 `plugin:feishu:feishu` 的状态。
   失败的话选中它重连。

3. **消息是否到达插件** —— 看 `~/.claude/channels/feishu/access.json`：
   未配对的人发消息后，`pending` 里会出现一条记录。有记录 = 收消息正常，问题在发送；没有 = 收消息有问题（检查事件订阅和版本发布）。

4. **可能只是延迟** —— 飞书客户端有时会晚一点显示消息，稍等或切换一下会话再看。

## `/mcp` 显示连接失败 / "Skipping connection (recent failure cached…)"

Claude Code 会把 MCP 服务启动失败的结果**缓存 15 分钟**，期间重启会话也会直接跳过。
常见情况：第一次启动时还没配凭证 → 失败 → 配好凭证后重启仍然是失败。

解决：在 `/mcp` 里选中 `plugin:feishu:feishu` 手动重连。

查看启动错误：

```bash
ls -t ~/.cache/claude-cli-nodejs/*/mcp-logs-plugin-feishu-feishu/ | head -1
# 打开最新的 .jsonl，搜索 "stderr"
```

常见错误：

| 错误 | 原因 |
|---|---|
| `FEISHU_APP_ID and FEISHU_APP_SECRET required` | 还没运行 `/feishu:configure` |
| `failed to get tenant_access_token, code: 10003` | App ID / Secret 错误 |
| `not started as a Feishu channel in this session — idle` | 不是错误：当前会话没带 channel 参数，插件保持空闲 |

## 晚了很久才收到一条旧消息

飞书长连接在没收到确认时会**重新投递**事件。如果发消息时插件没在线，之后连上时这条消息可能会被补投进来。消息不会丢，只是会晚到。

## 没收到配对码

- 同一个人配对前最多收到两次配对码，之后会被静默忽略 —— 直接在终端用 `/feishu:access` 查看 `pending` 里的码
- 策略是 `allowlist` 或 `disabled` 时不会发配对码 —— 临时切回 `/feishu:access policy pairing`

## 群里 @机器人 没反应

1. 是否开通了 `im:message.group_at_msg:readonly`，**开通后是否重新发布了版本**
2. @ 是否是从弹出列表**点选**的（手打 "@名字" 不是真正的 @）
3. 这个群是否已接入：`/feishu:access` 查看 `groups`
   - 未接入时，只有**已配对的人** @ 它才会收到接入提示，其他人 @ 没有任何反应
4. 群是否设置了 `--allow`，发消息的人是否在其中

## 收不到审批卡片

- 只有**私聊白名单**里的人会收到，而且插件要先知道这个人的私聊会话：用 `allow` 直接加入的人，需要先私聊机器人一次
- 用 `--dangerously-skip-permissions` 启动时不会有审批请求
- 点按钮没反应：检查是否配置了回调 `card.action.trigger`（长连接模式）并重新发布版本

## 卡片显示异常 / 收到的是纯文本

卡片发送失败时插件会自动退回纯文本。常见原因是飞书客户端版本太旧，升级客户端即可。

## 消息时有时无 / 部分消息丢失

同一个飞书应用有多个连接在线（比如另一台机器、另一个会话也带着 channel 参数启动了），飞书把事件随机分给了其中一个。

- 检查是否有多个 `bun server.ts` 进程连着同一个应用
- 一个应用只对应一个 Claude 实例；多个项目用多个应用，见[使用文档第 9 节](usage.md#9-多个项目)

## 保存长连接配置时提示"未检测到应用连接"

先启动 Claude Code（带 channel 参数）并确认插件已连接，再回开放平台保存。
