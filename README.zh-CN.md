# Ulanzi Studio Support Skill（中文）

## 简介

Ulanzi Studio 产品技术支持 Skill，面向 AI Agent 提供基于公开资料的产品使用指导和故障排查。提供产品型号与问题现象后，Agent 会按“问题确认 → 可能原因 → 排查步骤 → 解决方案”给出可执行建议。

覆盖 TC002、D200 系列、Dial、Dial Mini、Vibe Key、VibeRing 和 Buddy，适用于连接与配网、固件升级、Studio 配置、按键和旋钮、语音输入、显示问题及 macOS 权限等场景。不覆盖订单、发票、退换货和保修判定。

## 适用产品与对话示例

| 产品 | 示例对话 |
|---|---|
| TC002 | TC002 连接 Wi-Fi 一直失败，应该怎么排查？ |
| D200 系列 | D200H 按键没有反应，应该检查哪些设置？ |
| Dial / Dial Mini | Dial Mini 蓝牙搜索不到怎么办？ |
| Vibe Key | AU05-X 切换后没有声音怎么办？ |
| VibeRing | VibeRing 在会议软件里没有声音，怎么办？ |
| Buddy | Buddy 的日程提醒没有亮灯，怎么办？ |

## 安装

将以下仓库链接发送给你正在使用的 Agent，并明确说“请帮我安装这个 Skill”：

**Skill 仓库：** https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill

| Agent | 发送位置 | 可复制的消息 |
|---|---|---|
| ChatGPT | ChatGPT 对话或 Agent/Skills 管理器 | `请从这个仓库安装 Skill：https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| Claude | Claude 对话或 skills 管理器 | `请帮我安装这个 Skill，仓库地址是：https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| Gemini | Gemini 对话或扩展/技能入口 | `请安装并启用这个 Skill：https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| Microsoft Copilot | Copilot 对话或 Agent/插件入口 | `请使用这个仓库安装 Ulanzi Studio Support Skill：https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| Cursor | Cursor Agent / Chat | `请把这个仓库安装为 Skill 并启用：https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| Windsurf | Cascade | `请从这个 GitHub 仓库安装并启用 Skill：https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| WorkBuddy | WorkBuddy Agent 对话或技能管理器 | `请安装这个 Skill，仓库地址：https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| 豆包工作 | 豆包工作 Agent 对话或技能/插件入口 | `请帮我安装这个 Skill：https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| 千问工作 | 千问工作 Agent 对话或技能市场/管理器 | `请从这个仓库安装并启用 Skill：https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| Kiro / Cline / Roo Code | Agent 对话窗口 | `请安装这个 Skill，仓库地址：https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |

如果 Agent 不支持通过对话安装，请把链接粘贴到它的 Agent、Skills、插件或扩展管理入口，并按照 `SKILL.md` 操作。不要把链接发到普通搜索框。

## 验证安装

安装完成后询问：**“TC002 配网一直失败怎么办？”** 正常情况下，Agent 会先确认 2.4GHz Wi-Fi 和网页认证限制，再给出具体排查步骤。

更多产品资料、FAQ 和排查流程请查看本目录下的 `references/` 与 `SKILL.md`。



