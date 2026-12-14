# claude-channel-feishu

飞书 / Lark channel for Claude Code。参照官方 Telegram channel 插件实现：

- 飞书**长连接**收消息，不需要公网地址
- 私聊**配对**白名单 + 群组白名单，群里默认只响应 @机器人
- Claude 用 `reply` 工具回复，默认渲染为**markdown 卡片**（代码块、表格、列表）
- 支持话题（thread）回复、图片/文件收发、表情回应、编辑消息
- **权限审批转发**：Claude 要执行需要批准的操作时，白名单用户私聊会收到带「允许 / 拒绝」按钮的卡片

## 1. 飞书开放平台配置

应用能力：**机器人**

权限（权限管理 → 按标识搜索）：

| 标识 | 用途 |
|---|---|
| `im:message:send_as_bot` | 发消息 |
| `im:message.p2p_msg:readonly` | 接收私聊 |
| `im:message.group_at_msg:readonly` | 接收群里 @机器人 的消息 |
| `im:message` | 回复、话题回复、编辑卡片 |
| `im:resource` | 收发图片和文件 |
| `im:message.reactions:write_only` | 表情回应（可选，没有就不显示"处理中"表情） |
| `contact:user.base:readonly` | 显示发送人姓名（可选，没有就显示 open_id；还需在"通讯录权限范围"里勾选成员） |

事件与回调（都选**长连接**）：

- 事件：`im.message.receive_v1` 接收消息
- 回调：`card.action.trigger` 卡片回传交互

最后**创建版本并发布**。之后每次改权限/事件都要重新发布。

> 保存长连接配置时如果提示"未检测到连接"，先按第 3 步启动一次，再回来保存。

## 2. 安装插件

```bash
claude plugin marketplace add /path/to/claude-channel-feishu
claude plugin install feishu@feishu-local
# 装在 user 级别也没问题：只有带 channel 参数并点名 feishu 启动的会话才会连接飞书，
# 其他会话里插件保持空闲（调试时可设 FEISHU_CHANNEL_FORCE=1 跳过检查）
```

启动 Claude Code 后（见第 3 步）配置凭证，和 Telegram 插件的 `/telegram:configure <token>` 一样：

```
/feishu:configure <App ID> <App Secret>          # 海外 Lark 末尾加 lark
```

凭证保存在 `~/.claude/channels/feishu/.env`（权限 600），配置后重启会话生效。

## 3. 启动

在项目目录里：

```bash
claude --dangerously-load-development-channels plugin:feishu@feishu-local
```

第三方 channel 不在官方白名单里，必须用这个开发参数，启动时选 *I am using this for local development*。
Team/Enterprise 账号还需要管理员开启 channels（或把本插件加入 `allowedChannelPlugins`）。

服务器上常驻建议用 tmux：

```bash
tmux new -s claude-feishu -c /path/to/project \
  'claude --dangerously-load-development-channels plugin:feishu@feishu-local'
```

## 4. 配对与接入群

1. 在飞书里**私聊机器人**，它会回一个 6 位配对码
2. 在 Claude Code 终端运行 `/feishu:access pair <配对码>`
3. 把机器人拉进项目群，在群里 **@机器人**，它会回复要运行的命令：`/feishu:access group add oc_xxx`
4. 所有人都配对完后：`/feishu:access policy allowlist` 锁定，不再接受新配对

只限群里部分人使用：`/feishu:access group add oc_xxx --allow ou_a,ou_b`

## 注意

- **一个飞书应用只对应一个 Claude Code 实例。**飞书长连接会把事件随机分给同一应用的某一个连接，多开会丢消息。多个项目 = 多个应用，每个实例用不同的 `FEISHU_STATE_DIR`。
- 所有消息进入同一个会话、串行处理。
- 私聊白名单（`allowFrom`）里的人可以审批 Claude 的工具调用，只放可信的人。
- 群里的人能让 Claude 在这台机器上执行操作，建议跑在独立的机器/容器里。

## 开发

```bash
cd plugins/feishu
bun install
bun run typecheck
```
