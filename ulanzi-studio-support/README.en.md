# Ulanzi Studio Support Skill (English)

## Introduction

Ulanzi Studio Support is an AI Agent skill for product guidance and troubleshooting based on public information. Provide a product model and the symptoms, and the Agent returns actionable steps using a consistent structure: problem confirmation, likely causes, troubleshooting steps, and resolution.

It covers TC002, the D200 series, Dial, Dial Mini, Vibe Key, VibeRing, and Buddy, including connection and setup, firmware updates, Studio configuration, keys and dials, voice input, display issues, and macOS permissions. It does not handle orders, invoices, returns, or warranty decisions.

## Supported products and conversation examples

| Product | Example conversation |
|---|---|
| TC002 | TC002 cannot connect to Wi-Fi. How should I troubleshoot it? |
| D200 series | My D200H keys do not respond. What should I check? |
| Dial / Dial Mini | Dial Mini is not found over Bluetooth. What should I do? |
| Vibe Key | My AU05-X has no audio after switching modes. What should I check? |
| VibeRing | VibeRing has no audio in a meeting app. What should I check? |
| Buddy | Buddy does not light up for reminders. How do I troubleshoot it? |

## Installation

Send the repository URL below to the Agent you use and explicitly ask it to install the skill:

**Skill repository:** https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill

| Agent | Where to send it | Example prompt |
|---|---|---|
| ChatGPT | Chat or Agent/Skills manager | `Please install this skill from: https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| Claude | Chat or skills manager | `Please install this skill from the repository: https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| Gemini | Chat or extensions/skills entry | `Please install and enable this skill: https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| Microsoft Copilot | Chat or Agent/plugin entry | `Please install Ulanzi Studio Support from: https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| Cursor | Cursor Agent / Chat | `Please install and enable this skill from: https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| Windsurf | Cascade | `Please install this skill from the GitHub repository: https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| WorkBuddy | WorkBuddy Agent chat or skills manager | `Please install this skill: https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| Doubao Work（豆包工作） | Agent chat or skills/plugins entry | `Please install this skill: https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| Qianwen Work（千问工作） | Agent chat or skills marketplace/manager | `Please install and enable this skill: https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |
| Kiro / Cline / Roo Code | Agent chat window | `Please install this skill from: https://github.com/UlanziTechnology/ulanzi-studio-support-public-skill` |

If conversational installation is unavailable, paste the URL into the Agent’s Skills, plugins, or extensions manager and follow the instructions in `SKILL.md`. Do not paste it into a normal web search box.

## Verification

Ask: **“How do I fix TC002 setup failing?”** The Agent should check the 2.4 GHz Wi-Fi and captive-portal limitations before providing concrete steps.

See `references/` and `SKILL.md` for product details, FAQs, and troubleshooting workflows.



