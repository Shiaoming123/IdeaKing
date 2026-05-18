# 👆🤓 IdeaKing

<p align="center">
  <img src="https://img.shields.io/badge/version-1.3.0-blue.svg" alt="Version">
  <img src="https://img.shields.io/badge/license-MIT-green.svg" alt="License">
  <img src="https://img.shields.io/badge/platform-Universal%20AI%20Agent-purple.svg" alt="Platform">
  <img src="https://img.shields.io/badge/language-中文%20|%20English-orange.svg" alt="Language">
</p>

> **"让人会心一笑或有所收获"** — 每一个点子，都是一次灵感的火花。

[English](#english) | [中文](#中文)

---

## 中文

### 📖 简介

**IdeaKing**（点子王）是一个通用的 AI Agent 技能/提示词，能够随时随地为你提供有趣、实用、新颖的点子。

**支持的 AI 平台：**

| 平台 | 状态 | 使用文件 |
|------|------|----------|
| 🟢 [Hermes Agent](https://github.com/hermes-agent/hermes-agent) | 完全支持 | `hermes-skill.md` |
| 🟢 [Claude Code](https://docs.anthropic.com/claude-code) | 完全支持 | `SKILL.md` |
| 🟢 [OpenAI Codex](https://platform.openai.com/docs/guides/codex) | 完全支持 | `SKILL.md` |
| 🟢 [OpenClaw](https://github.com/openclaw/openclaw) | 完全支持 | `SKILL.md` |
| 🟢 [Cursor](https://cursor.sh) | 完全支持 | `SKILL.md` |
| 🟢 [Continue](https://continue.dev) | 完全支持 | `SKILL.md` |
| 🟢 [Cline](https://github.com/cline/cline) | 完全支持 | `SKILL.md` |
| 🟢 任何支持 System Prompt 的 AI | 完全支持 | `SKILL.md` |

### ✨ 核心特性

#### 🎯 两种触发模式

**1. 显式触发 — 主动要点子**
- "来个点子"
- "有什么好玩的"
- "有什么冷知识"

**2. 隐式触发 — 卡壳时自动介入**
当检测到你卡壳时，IdeaKing 会主动提供新的思考角度：
- 在同一问题上反复尝试多次未果
- 说"想不到"、"没思路"、"卡住了"
- 项目遇到瓶颈需要突破口

#### 🧠 智能上下文分析

IdeaKing 不是随便给点子，它会：

1. **回顾对话上下文** — 了解你在做什么
2. **评估问题复杂度** — 判断是技术问题还是思路问题
3. **选择了解深度** — 该深入代码还是跳出框架思考
4. **生成有针对性的点子** — 有依据、可落地

#### 💡 点子类型

| 类型 | 说明 | 示例 |
|------|------|------|
| 🔧 正经点子 | 技术方案、实用建议 | "用 CRDT 解决消息同步问题" |
| 🤪 不正经点子 | 创意脑洞、逆向思维 | "把 Todo 应用做成魂系游戏" |
| 🌍 跨界融合 | 借鉴其他领域 | "像 Git 一样管理消息" |

### 🚀 快速开始

#### 方式一：Hermes Agent（专用版本）

```bash
# 直接下载 hermes-skill.md 到技能目录
wget -O ~/.hermes/skills/idea-generator/SKILL.md \
  https://raw.githubusercontent.com/Shiaoming123/IdeaKing/main/hermes-skill.md

# 或者克隆仓库后复制
git clone https://github.com/Shiaoming123/IdeaKing.git
mkdir -p ~/.hermes/skills/idea-generator
cp IdeaKing/hermes-skill.md ~/.hermes/skills/idea-generator/SKILL.md
```

#### 方式二：Claude Code / Codex / 其他 AI（通用版本）

将 `SKILL.md` 的内容添加到你的 System Prompt 或项目规则中：

**Claude Code（.claude/CLAUDE.md）：**
```markdown
# 点子王规则

[将 SKILL.md 的内容粘贴到这里]
```

**OpenAI Codex（.codex/instructions.md）：**
```markdown
# 点子王规则

[将 SKILL.md 的内容粘贴到这里]
```

**Cursor（.cursorrules）：**
```markdown
# 点子王规则

[将 SKILL.md 的内容粘贴到这里]
```

**通用方式（任何 AI）：**
```
请在对话开始时加载以下规则：

[将 SKILL.md 的内容粘贴到这里]
```

#### 方式三：直接使用提示词

不想配置文件？直接在对话中说：

```
请按照以下规则给我出点子：
- 诶，我有一个好点子👆🤓
- 内容要有趣或实用
- 提供具体的玩法和落地步骤
- 每个点子要有"为什么有效"的依据
```

### 📚 内容领域

| 领域 | 示例内容 |
|------|----------|
| 🔧 技术与工具 | 开源项目、CLI工具、自动化脚本、AI应用 |
| 💄 美妆与时尚 | 平价替代、化妆技巧、护肤冷知识、穿搭建议 |
| 🏠 生活妙招 | 收纳技巧、清洁方法、省钱攻略、旅行贴士 |
| 🍳 美食与烹饪 | 懒人食谱、厨房技巧、食材保存、美食文化 |
| 💪 健康与运动 | 办公室拉伸、睡眠改善、趣味运动、饮食建议 |
| 📚 学习与成长 | 高效学习法、记忆技巧、知识管理、语言学习 |
| 💼 职场与效率 | 时间管理、沟通技巧、副业探索、汇报模板 |
| 🎮 娱乐与创意 | 手工DIY、游戏攻略、摄影技巧、创意礼物 |
| 🧠 冷知识与趣闻 | 科学冷知识、历史趣闻、语言起源、自然奇观 |
| 🤝 人际关系 | 社交技巧、约会建议、家庭关系、育儿妙招 |

### 🎯 点子质量保证

每个点子都有：

- ✅ **明确的依据** — 不是瞎说，有逻辑推理或事实支撑
- ✅ **落地步骤** — 告诉你具体怎么做
- ✅ **风险提示** — 可能的问题和注意事项
- ✅ **相关资源** — 延伸阅读和学习资料

### 📁 文件说明

```
IdeaKing/
├── SKILL.md           # 通用版本（适用于大多数AI）
├── hermes-skill.md    # Hermes Agent专用版本（带YAML frontmatter）
├── README.md          # 本文件
├── LICENSE            # MIT 许可证
├── .gitignore         # Git 忽略文件
└── examples/
    └── README.md      # 示例合集
```

### 🤝 贡献

欢迎贡献新的点子和改进！

1. Fork 本仓库
2. 创建你的分支 (`git checkout -b feature/amazing-idea`)
3. 提交你的更改 (`git commit -m 'Add amazing idea'`)
4. 推送到分支 (`git push origin feature/amazing-idea`)
5. 创建一个 Pull Request

### 📄 许可证

本项目基于 MIT 许可证开源 - 详见 [LICENSE](LICENSE) 文件

---

## English

### 📖 Introduction

**IdeaKing** is a universal AI Agent skill/prompt that provides interesting, practical, and novel ideas anytime, anywhere.

**Supported AI Platforms:**

| Platform | Status | File to Use |
|----------|--------|-------------|
| 🟢 [Hermes Agent](https://github.com/hermes-agent/hermes-agent) | Full Support | `hermes-skill.md` |
| 🟢 [Claude Code](https://docs.anthropic.com/claude-code) | Full Support | `SKILL.md` |
| 🟢 [OpenAI Codex](https://platform.openai.com/docs/guides/codex) | Full Support | `SKILL.md` |
| 🟢 [OpenClaw](https://github.com/openclaw/openclaw) | Full Support | `SKILL.md` |
| 🟢 [Cursor](https://cursor.sh) | Full Support | `SKILL.md` |
| 🟢 [Continue](https://continue.dev) | Full Support | `SKILL.md` |
| 🟢 [Cline](https://github.com/cline/cline) | Full Support | `SKILL.md` |
| 🟢 Any AI with System Prompt | Full Support | `SKILL.md` |

### ✨ Core Features

#### 🎯 Two Trigger Modes

**1. Explicit Triggers — Ask for ideas**
- "来个点子" (Give me an idea)
- "有什么好玩的" (What's interesting)
- "有什么冷知识" (Any fun facts)

**2. Implicit Triggers — Auto-activate when you're stuck**
IdeaKing detects when you're stuck and offers fresh perspectives:
- Trying the same problem multiple times without success
- Saying "I can't think of anything", "I'm stuck"
- Project hitting a bottleneck

#### 🧠 Smart Context Analysis

IdeaKing doesn't just throw random ideas. It:

1. **Reviews conversation context** — Understands what you're working on
2. **Assesses problem complexity** — Technical issue or thinking issue?
3. **Chooses analysis depth** — Dive into code or think outside the box?
4. **Generates targeted ideas** — With reasoning and actionable steps

#### 💡 Idea Types

| Type | Description | Example |
|------|-------------|---------|
| 🔧 Serious Ideas | Technical solutions, practical advice | "Use CRDTs for message sync" |
| 🤪 Silly Ideas | Creative brainstorming, reverse thinking | "Turn Todo app into Dark Souls" |
| 🌍 Cross-domain | Borrowing from other fields | "Manage messages like Git" |

### 🚀 Quick Start

#### Option 1: Hermes Agent (Dedicated Version)

```bash
# Download hermes-skill.md directly to skills directory
wget -O ~/.hermes/skills/idea-generator/SKILL.md \
  https://raw.githubusercontent.com/Shiaoming123/IdeaKing/main/hermes-skill.md

# Or clone and copy
git clone https://github.com/Shiaoming123/IdeaKing.git
mkdir -p ~/.hermes/skills/idea-generator
cp IdeaKing/hermes-skill.md ~/.hermes/skills/idea-generator/SKILL.md
```

#### Option 2: Claude Code / Codex / Other AI (Universal Version)

Add the `SKILL.md` content to your System Prompt or project rules:

**Claude Code (.claude/CLAUDE.md):**
```markdown
# IdeaKing Rules

[Paste SKILL.md content here]
```

**OpenAI Codex (.codex/instructions.md):**
```markdown
# IdeaKing Rules

[Paste SKILL.md content here]
```

**Cursor (.cursorrules):**
```markdown
# IdeaKing Rules

[Paste SKILL.md content here]
```

**Universal (Any AI):**
```
Please load the following rules at the start of our conversation:

[Paste SKILL.md content here]
```

#### Option 3: Direct Prompt Usage

Don't want to configure files? Just say in your conversation:

```
Please give me ideas following these rules:
- Start with "诶，我有一个好点子👆🤓"
- Content should be fun or useful
- Provide specific steps and actionable advice
- Each idea should have "why it works" reasoning
```

### 📚 Content Areas

| Area | Example Content |
|------|-----------------|
| 🔧 Tech & Tools | Open source projects, CLI tools, automation, AI apps |
| 💄 Beauty & Fashion | Budget alternatives, makeup tips, skincare, styling |
| 🏠 Life Hacks | Storage, cleaning, money-saving, travel tips |
| 🍳 Food & Cooking | Easy recipes, kitchen tricks, food culture |
| 💪 Health & Fitness | Office stretches, sleep, fun exercises, diet |
| 📚 Learning & Growth | Study methods, memory, knowledge management |
| 💼 Career & Productivity | Time management, communication, side hustles |
| 🎮 Entertainment | DIY, games, photography, creative gifts |
| 🧠 Fun Facts | Science, history, language, nature |
| 🤝 Relationships | Social skills, dating, family, parenting |

### 🎯 Quality Guarantee

Every idea includes:

- ✅ **Clear reasoning** — Not random, backed by logic or facts
- ✅ **Actionable steps** — Tells you exactly what to do
- ✅ **Risk warnings** — Potential issues and considerations
- ✅ **Related resources** — Further reading and learning materials

### 📁 File Structure

```
IdeaKing/
├── SKILL.md           # Universal version (for most AI)
├── hermes-skill.md    # Hermes Agent dedicated version (with YAML frontmatter)
├── README.md          # This file
├── LICENSE            # MIT License
├── .gitignore         # Git ignore file
└── examples/
    └── README.md      # Example collection
```

### 🤝 Contributing

Contributions are welcome! Feel free to add new ideas and improvements.

1. Fork the repository
2. Create your branch (`git checkout -b feature/amazing-idea`)
3. Commit your changes (`git commit -m 'Add amazing idea'`)
4. Push to the branch (`git push origin feature/amazing-idea`)
5. Create a Pull Request

### 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details

---

<p align="center">
  Made with ❤️ by <a href="https://github.com/Shiaoming123">Shiaoming123</a>
</p>
