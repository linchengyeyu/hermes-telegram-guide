# 🤖 Hermes × Telegram — 让 AI 助理住进你的手机

> 从零开始，10 分钟把 Hermes Agent 连上 Telegram。手机发消息，AI 就干活。

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Hermes Agent](https://img.shields.io/badge/Hermes-Agent-blueviolet)](https://github.com/NousResearch/hermes-agent)

## 这是什么？

[Hermes Agent](https://github.com/NousResearch/hermes-agent) 是 Nous Research 出品的开源 AI Agent 框架——它能在你电脑上跑终端命令、读写文件、搜索网页、管理日程，甚至帮你写文章、跑爬虫。

但一直有个问题：**你必须坐在电脑前才能用它。**

这个项目解决的就是这个问题——把 Hermes 连上 Telegram，之后你：

- 📱 手机发消息，AI 就执行任务
- ⏰ 定时任务结果推送到手机（cron 日报、爬虫完成通知等）
- 🎙️ 走路时语音说一句，AI 转文字执行
- 📸 发截图给 AI，它帮你分析
- 🔘 危险命令手机点按钮批准/拒绝

## 快速开始

### 前提条件

- 已安装 Hermes Agent（`hermes` 命令可用）
- 一个 Telegram 账号

### 1️⃣ 创建 Telegram Bot

1. 打开 Telegram，搜索 **@BotFather**
2. 发送 `/newbot`
3. 起名 → 起用户名（以 `bot` 结尾）
4. 保存返回的 **token**

### 2️⃣ 写入 Token

```bash
echo 'TELEGRAM_BOT_TOKEN=你的token' >> ~/.hermes/.env
```

### 3️⃣ 重启网关

```bash
hermes gateway restart
# 如果在 Hermes 会话内运行会被阻止，请另开终端
```

### 4️⃣ 验证连接

```bash
grep -i 'telegram' ~/.hermes/logs/gateway.log | tail -5
# 看到 "✓ telegram connected" 就成功了
```

### 5️⃣ 配对账号

1. 在 Telegram 给你的 bot 发 `/start`
2. 收到配对码后，在终端运行：
```bash
hermes pairing approve telegram <配对码>
```

### 6️⃣ 设为 Home Channel

在 Telegram 聊天里发 `/sethome`，之后 cron 结果自动推到这里。

**✅ 搞定！现在去手机上给 AI 发条消息试试。**

## 高级功能

### Topic 模式（多会话）

一个 bot 里开多个独立对话，每个话题互不干扰：

```
/topic          # 开启 topic 模式
/topic off      # 关闭
/topic help     # 查看帮助
```

> 需要 BotFather 开启 "Topics in private chats"。如果看不到这个选项，可能是 Telegram 还没灰度到你。

### 语音消息

AI 自动转写语音消息为文字并执行：

```bash
pip install faster-whisper
# config.yaml:
# stt:
#   enabled: true
#   provider: local
```

### Cron 推送

定时任务结果自动推到手机：

```bash
hermes cron create "0 9 * * *" --prompt "总结今天AI新闻" --deliver origin
```

## 安装为 Hermes Skill

如果你已经在用 Hermes，可以直接安装这个 skill：

```bash
# 方式一：直接安装
hermes skills install https://github.com/linchengyeyu/hermes-telegram-guide/blob/main/SKILL.md

# 方式二：克隆后手动放入
git clone https://github.com/linchengyeyu/hermes-telegram-guide.git
cp -r hermes-telegram-guide ~/.hermes/skills/devops/hermes-telegram-setup
```

安装后，在 Hermes 里说"帮我配置 Telegram"就能自动加载完整教程。

## 配置参考

`config.yaml` 中的 Telegram 相关选项：

```yaml
gateway:
  platforms:
    telegram:
      streaming: true          # 流式输出（逐字显示）
      reactions: false         # emoji 反应
      allowed_chats: ''        # 限制特定 chat ID
      extra:
        rich_messages: true    # Markdown 格式化
```

`.env` 中的环境变量：

```
TELEGRAM_BOT_TOKEN=123456:ABC-DEF...
```

## 平台对比

| 功能 | Telegram | Discord | 微信 | 飞书 |
|------|----------|---------|------|------|
| Cron 推送 | ✅ 原生 | ✅ | ⚠️ 有限 | ✅ |
| 语音输入 | ✅ | ❌ | ⚠️ | ❌ |
| 语音回复 | ✅ | ❌ | ❌ | ❌ |
| 内联按钮 | ✅ | ✅ | ❌ | ❌ |
| 多话题会话 | ✅ | ✅ | ❌ | ❌ |
| 图片支持 | ✅ | ✅ | ⚠️ | ✅ |
| 配置难度 | 简单 | 简单 | 困难 | 中等 |

**Telegram 是 Hermes 网关的推荐平台。**

## 故障排查

<details>
<summary>📖 展开查看常见问题</summary>

### Bot 不回复

1. 检查 token 是否正确：`grep TELEGRAM ~/.hermes/.env`
2. 检查网关是否在跑：`hermes gateway status`
3. 查错误日志：`grep -i 'telegram.*error' ~/.hermes/logs/gateway.log | tail -10`

### "I don't recognize you yet" 循环

需要批准配对码：`hermes pairing approve telegram <CODE>`

### Token 被截断

Shell 转义可能导致 token 写入不全。用 Python 重写：

```python
import os
token = "你的完整token"
path = os.path.expanduser("~/.hermes/.env")
with open(path, "r") as f:
    lines = [l for l in f if not l.startswith("TELEGRAM_BOT_TOKEN=")]
...with open(path, "w") as f:
    f.writelines(lines)
```

### 网关无法从会话内重启

另开终端运行 `hermes gateway restart`，或用 launchctl：

```bash
launchctl kickstart -k gui/$(id -u)/ai.hermes.gateway
```

</details>

## 贡献

欢迎提交 Issue 和 PR！

- 发现问题 → [提 Issue](https://github.com/linchengyeyu/hermes-telegram-guide/issues)
- 有改进 → [提 PR](https://github.com/linchengyeyu/hermes-telegram-guide/pulls)

## License

[MIT](LICENSE) © 2026 [linchengyeyu](https://github.com/linchengyeyu)
