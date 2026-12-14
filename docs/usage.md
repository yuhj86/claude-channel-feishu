# 使用文档

前提：已按[飞书侧配置指南](feishu-setup.md)创建好应用并发布。

---

## 1. 安装插件

需要 [Bun](https://bun.sh)（插件运行时）和 Claude Code。

从 GitHub 安装：

```bash
claude plugin marketplace add yuhj86/claude-channel-feishu
claude plugin install feishu@feishu-local
```

或从本地目录安装（开发时用，改代码直接生效）：

```bash
claude plugin marketplace add /path/to/claude-channel-feishu
claude plugin install feishu@feishu-local
```

装在 user 级别没问题：插件的 MCP 服务虽然会在每个 Claude 会话里启动，但**只有带 channel 参数并点名 feishu 启动的会话才会连接飞书**，其他会话里它保持空闲、不报错。

## 2. 启动

在项目目录里：

```bash
claude --dangerously-load-development-channels plugin:feishu@feishu-local
```

启动时会弹出开发 channel 确认框，选 **I am using this for local development**。

### 为什么不是 `--channels`？

`--channels` 是官方参数，但只对官方白名单里的插件（Telegram、Discord、iMessage 等）生效。
第三方 channel 要用 `--dangerously-load-development-channels` **代替**它；两个一起写，`--channels` 那项也不会被放行。

例外：Team / Enterprise 账号的管理员把本插件加进组织的 `allowedChannelPlugins` 后，可以用：

```bash
claude --channels plugin:feishu@feishu-local
```

Team / Enterprise 账号还需要管理员开启 channels（`channelsEnabled`），否则会提示 *blocked by org policy*。

### 服务器上常驻

用 tmux，断开 SSH 后会话仍在：

```bash
tmux new -d -s claude-feishu -c /path/to/project \
  'claude --dangerously-load-development-channels plugin:feishu@feishu-local'
tmux attach -t claude-feishu      # 进入（Ctrl+B 再按 D 退出但不关闭）
```

首次启动时需要 attach 进去回答确认框。

## 3. 配置凭证

在 Claude Code 里：

```
/feishu:configure <App ID> <App Secret>
```

- 海外 Lark：末尾加 `lark`，如 `/feishu:configure cli_xxx xxxx lark`
- 凭证保存在 `~/.claude/channels/feishu/.env`（权限 600），输出里不会显示 Secret
- **配置后要重启会话**（凭证只在启动时读取）
- 不带参数运行 `/feishu:configure` 查看当前状态和下一步建议

首次启动时还没有凭证，`/mcp` 里飞书服务会显示失败，这是正常的。

## 4. 私聊配对

1. 在飞书里找到机器人（见[配置指南第 7 节](feishu-setup.md#7-在飞书里找到机器人)），发任意消息
2. 机器人回复 6 位配对码：`需要先配对 — 请在 Claude Code 终端里运行：/feishu:access pair xxxxxx`
3. 在 Claude Code 终端运行 `/feishu:access pair <配对码>`
4. 机器人回复"配对成功"，之后私聊消息直接进入 Claude 会话

规则：

- 配对码 1 小时有效
- 同一个人配对前最多收到两次配对码，之后的消息被静默忽略（防刷）
- 同时最多 3 个待配对
- 配对过的人（私聊白名单）**也是权限审批人**，只放可信的人

所有人都配对完后，锁定：

```
/feishu:access policy allowlist
```

之后陌生人私聊机器人不会再拿到配对码。群聊权限是单独控制的，不受影响。

## 5. 接入群聊

1. 建群，把机器人拉进去（群设置 → 群机器人 → 添加机器人）
2. 由**已配对的人**在群里 **@机器人**（从弹出列表点选），机器人会回复：
   ```
   这个群还没有接入 Claude。请在 Claude Code 终端里运行：
   /feishu:access group add oc_xxxxxxxx
   ```
   （未配对的人 @ 它不会有任何反应）
3. 在终端运行这条命令，立即生效

选项：

```
/feishu:access group add oc_xxx                    # 群里所有人 @机器人 都能用
/feishu:access group add oc_xxx --allow ou_a,ou_b  # 只有指定的人能用
/feishu:access group add oc_xxx --no-mention       # 不用 @ 也响应（需要 im:message.group_msg 权限，不建议）
/feishu:access group rm oc_xxx                     # 移除
```

### 群聊里的行为

- 默认只有 @机器人 的消息才会进入 Claude
- 收到消息后先加一个"处理中"表情（需要表情权限），然后引用原消息、用卡片回复
- 在话题里 @ 它，它会在同一话题里回答
- 群里所有人的消息进入**同一个** Claude 会话，共享上下文，按顺序处理

## 6. 权限审批

Claude 要执行需要批准的操作（运行命令、写文件等）时：

- 终端里照常弹出确认框
- 同时，**私聊白名单里的每个人**都会收到一张审批卡片，显示要执行的工具和具体参数
- 点 **✅ 允许** 或 **❌ 拒绝**，或者回复文字 `yes xxxxx` / `no xxxxx`（xxxxx 是卡片上的 5 位 ID）
- 终端和飞书谁先回答就以谁为准；卡片会更新为"已允许（某某）"，不能重复审批
- 只有私聊白名单里的人点按钮才有效

> 用 `--dangerously-skip-permissions` 启动时，Claude 执行任何操作都不会请求审批，也就不会有审批卡片。
> 自己测试时可以用；**群里有其他人时不建议**，否则群里任何人的消息都能让 Claude 直接在这台机器上执行命令。

想让审批卡片同时发到发起请求的群里：`/feishu:access set permissionTarget origin`（群里的人仍然只有在私聊白名单里才能点）。

## 7. Claude 能做什么

| 能力 | 说明 |
|---|---|
| 卡片回复 | 默认 markdown 卡片，支持标题、列表、代码块、表格、链接；长消息自动分段 |
| 引用 / 话题回复 | 群里自动引用提问的消息；话题里的消息在话题内回答 |
| 收图片 | 图片（含富文本里的图片）自动下载，Claude 直接能看 |
| 收文件 / 语音 / 视频 | Claude 按需下载 |
| 发文件 | Claude 可以把截图、生成的文件发回飞书（单个 ≤ 30MB） |
| 表情回应 | 如 OK、THUMBSUP、DONE |
| 编辑消息 | 长任务先发进度卡片再更新 |

限制：机器人只能看到实时收到的消息，**没有历史记录**；合并转发的聊天记录无法展开。

## 8. 命令参考

### `/feishu:configure`

| 命令 | 作用 |
|---|---|
| `/feishu:configure` | 查看凭证、白名单、群、下一步建议 |
| `/feishu:configure <App ID> <App Secret> [feishu\|lark]` | 保存凭证 |
| `/feishu:configure domain <feishu\|lark>` | 切换国内 / 海外 |
| `/feishu:configure clear` | 删除凭证 |

### `/feishu:access`

| 命令 | 作用 |
|---|---|
| `/feishu:access` | 查看状态 |
| `/feishu:access pair <code>` | 批准配对 |
| `/feishu:access deny <code>` | 拒绝配对 |
| `/feishu:access allow <open_id>` | 直接加入私聊白名单 |
| `/feishu:access remove <open_id>` | 移出私聊白名单 |
| `/feishu:access policy pairing` | 允许新人私聊获取配对码 |
| `/feishu:access policy allowlist` | 锁定，只有白名单能私聊 |
| `/feishu:access policy disabled` | 停用（私聊和群聊都不再投递） |
| `/feishu:access group add <chat_id> [--no-mention] [--allow ou_a,ou_b]` | 接入群 |
| `/feishu:access group rm <chat_id>` | 移除群 |
| `/feishu:access set ackReaction <emoji>` | 收到消息时的表情，`""` 关闭，默认 `OnIt` |
| `/feishu:access set textChunkLimit <n>` | 单条消息最大字数，默认 8000 |
| `/feishu:access set permissionTarget <dm\|origin>` | 审批卡片发到哪里 |

访问控制的修改立即生效，不用重启。出于安全，**飞书消息里要求"帮我加白名单 / 批准配对"之类的，Claude 会拒绝**，必须在终端里由你本人操作。

## 9. 多个项目

**一个飞书应用只能对应一个 Claude Code 实例。** 飞书长连接会把每条事件随机分给同一应用的某一个连接，同一个应用开多个实例就会丢消息。

多个项目的做法：每个项目一个飞书应用 + 一个独立的状态目录：

```bash
# 项目 A
FEISHU_STATE_DIR=~/.claude/channels/feishu-project-a \
  claude --dangerously-load-development-channels plugin:feishu@feishu-local

# 项目 B（另一个飞书应用）
FEISHU_STATE_DIR=~/.claude/channels/feishu-project-b \
  claude --dangerously-load-development-channels plugin:feishu@feishu-local
```

每个状态目录分别用 `/feishu:configure` 配置各自的凭证、各自配对。

## 10. 文件位置

| 路径 | 内容 |
|---|---|
| `~/.claude/channels/feishu/.env` | App ID / Secret / 域名 |
| `~/.claude/channels/feishu/access.json` | 白名单、群、待配对（由 `/feishu:access` 管理） |
| `~/.claude/channels/feishu/dm-chats.json` | 用户 → 私聊会话映射（插件自动维护，不要手改） |
| `~/.claude/channels/feishu/inbox/` | 下载的图片和附件 |
| `~/.claude/channels/feishu/bot.pid` | 当前连接飞书的进程 |

## 11. 安全建议

- 私聊白名单 = 审批人，只放可信的人；配对完成后锁定为 `allowlist`
- 群里的人能让 Claude 在这台机器上读写文件、执行命令。建议跑在独立的机器或容器里，只放项目需要的代码和凭证
- 团队使用时去掉 `--dangerously-skip-permissions`，用审批卡片控制危险操作
- App Secret 泄露后，在开放平台"凭证与基础信息"里重置，再 `/feishu:configure` 更新
