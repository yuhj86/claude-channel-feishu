# claude-channel-feishu

飞书 / Lark channel for Claude Code —— 在飞书私聊和群聊里和正在运行的 Claude Code 会话对话。

参照官方 [Telegram channel 插件](https://github.com/anthropics/claude-plugins-official/tree/main/external_plugins/telegram)实现，基于 Claude Code 的 [Channels](https://code.claude.com/docs/en/channels) 机制。

## 功能

- 飞书**长连接**收消息，不需要公网地址
- 私聊**配对**白名单；群聊按群接入，默认只响应 @机器人，可限定群内成员
- Claude 默认用 **markdown 卡片**回复（代码块、表格、列表），支持引用和话题回复
- 收发图片、文件，表情回应，编辑消息
- **权限审批**：Claude 要执行需要批准的操作时，审批人在飞书收到带「允许 / 拒绝」按钮的卡片
- 用法和官方 Telegram 插件一致：`/feishu:configure`、`/feishu:access`

## 快速开始

1. **飞书侧**：创建企业自建应用 → 添加机器人能力 → 开通权限 → 长连接事件 / 回调 → 发布版本
   👉 [飞书侧配置指南](docs/feishu-setup.md)

2. **安装插件**
   ```bash
   claude plugin marketplace add yuhj86/claude-channel-feishu
   claude plugin install feishu@feishu-local
   ```

3. **启动**（在项目目录里）
   ```bash
   claude --dangerously-load-development-channels plugin:feishu@feishu-local
   ```

4. **配置凭证**，然后重启会话
   ```
   /feishu:configure <App ID> <App Secret>
   ```

5. **配对**：飞书里私聊机器人拿到配对码 → `/feishu:access pair <配对码>`

6. **接入群**：把机器人拉进群并 @ 它 → 运行它回复的 `/feishu:access group add oc_xxx`

👉 [完整使用文档](docs/usage.md) · [问题排查](docs/troubleshooting.md)

## 必须知道的几点

- **第三方 channel 用 `--dangerously-load-development-channels`，不是 `--channels`**（后者只对官方白名单插件生效）
- **一个飞书应用只对应一个 Claude Code 实例**，多开会丢消息；多个项目用多个应用
- 每次修改飞书应用的权限 / 事件 / 回调，都要**重新发布版本**才生效
- 所有消息进入同一个 Claude 会话，按顺序处理
- 私聊白名单里的人可以审批 Claude 的操作；群里的人能让 Claude 在这台机器上执行操作 —— 见[安全建议](docs/usage.md#11-安全建议)

## 文档

| 文档 | 内容 |
|---|---|
| [docs/feishu-setup.md](docs/feishu-setup.md) | 注册飞书、创建应用、权限清单、事件与回调、发布、找到机器人、Telegram 概念对照 |
| [docs/usage.md](docs/usage.md) | 安装、启动、凭证、配对、接入群、权限审批、命令参考、多项目、文件位置、安全建议 |
| [docs/troubleshooting.md](docs/troubleshooting.md) | 没反应、MCP 连接失败、消息延迟、群里不响应、收不到审批卡片等 |

## 仓库结构

```
.claude-plugin/marketplace.json     本地 marketplace（feishu-local）
plugins/feishu/
  .claude-plugin/plugin.json        插件清单
  .mcp.json                         MCP 服务启动配置
  server.ts                         channel 服务（MCP + 飞书长连接）
  skills/configure/SKILL.md         /feishu:configure
  skills/access/SKILL.md            /feishu:access
docs/                               文档
```

## 开发

```bash
cd plugins/feishu
bun install
bun run typecheck
```

本地目录安装的插件改代码后直接生效：在 Claude Code 里 `/mcp` 重连 `plugin:feishu:feishu` 即可重新加载 `server.ts`。

调试时设置 `FEISHU_CHANNEL_FORCE=1` 可跳过"必须带 channel 参数启动"的检查。
