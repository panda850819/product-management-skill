# Product Management Skill for Claude Code

[English](#english) | [繁體中文](#繁體中文)

---

## English

AI-era Product Manager expert skill for Claude Code, integrating classic methodologies with AI collaboration workflows.

### Features

- **Classic Methodologies**: Marty Cagan (Problem-first), Teresa Torres (Continuous Discovery), Clayton Christensen (JTBD)
- **AI Collaboration Workflow**: Define boundaries → AI generates draft → PM reviews → Perspective switching
- **Practical Prompt Library**: Ready-to-use prompts for Edge Cases, Sequence Diagrams, Risk Assessment
- **Perspective Switching**: Auto-generate Engineer version / Executive version of PRDs

### Installation

```bash
# Copy to Claude Code skills directory
git clone https://github.com/panda/product-management-skill.git
cp -r product-management-skill ~/.claude/skills/product-management
```

Or use symlink (easier to update):

```bash
git clone https://github.com/panda/product-management-skill.git
ln -s $(pwd)/product-management-skill ~/.claude/skills/product-management
```

### Usage

In Claude Code:

```
/product-management
```

Or natural triggers:
- "Help me write a PRD"
- "Analyze this feature request"
- "Plan the roadmap"

### Structure

```
product-management-skill/
├── SKILL.md                     # Main skill definition
└── references/
    └── ai-prd-workflow.md       # AI PRD workflow + Prompt library
```

### Core Capabilities

| Capability | Description |
|------------|-------------|
| PRD Writing | Quick PRD, Full PRD, Discovery Checklist |
| AI Collaboration | Define boundaries → Generate → Review → Transform |
| Feature Analysis | Impact vs Effort Matrix, RICE Scoring |
| Prompt Library | Edge Cases, Sequence Diagrams, Risk Assessment |

### Methodology Sources

| Expert | Framework |
|--------|-----------|
| Marty Cagan | Problem space vs Solution space |
| Teresa Torres | Continuous Discovery, Opportunity Trees |
| Clayton Christensen | Jobs to be Done |

### Credits

The AI PRD workflow methodology is inspired by [PM 的產品經理人生](https://pmtony.substack.com/) - a Substack newsletter sharing practical insights on AI-augmented product management.

### License

MIT

---

## 繁體中文

AI 時代的產品經理專家角色 Skill，整合經典方法論與 AI 協作工作流。

### 特色

- **經典方法論**：Marty Cagan (Problem-first)、Teresa Torres (Continuous Discovery)、Clayton Christensen (JTBD)
- **AI 協作流程**：定義邊界 → AI 生成 → PM 審查 → 視角轉換
- **實戰 Prompt 庫**：Edge Cases、時序圖、風險評估等即用 prompts
- **視角轉換輸出**：自動產出工程師版 / 老闆版 PRD

### 安裝

```bash
# 複製到 Claude Code skills 目錄
git clone https://github.com/panda/product-management-skill.git
cp -r product-management-skill ~/.claude/skills/product-management
```

或使用 symlink（方便更新）：

```bash
git clone https://github.com/panda/product-management-skill.git
ln -s $(pwd)/product-management-skill ~/.claude/skills/product-management
```

### 使用

在 Claude Code 中：

```
/product-management
```

或自然觸發：
- 「幫我寫 PRD」
- 「分析這個功能需求」
- 「規劃 roadmap」

### 結構

```
product-management-skill/
├── SKILL.md                     # 主技能定義
└── references/
    └── ai-prd-workflow.md       # AI PRD 工作流 + Prompt 庫
```

### 核心功能

| 功能 | 說明 |
|------|------|
| PRD 撰寫 | Quick PRD、Full PRD、Discovery Checklist |
| AI 協作 | 定義邊界 → 生成 → 審查 → 視角轉換 |
| 功能分析 | Impact vs Effort Matrix、RICE Scoring |
| Prompt 庫 | Edge Cases、時序圖、風險評估 |

### 方法論來源

| 專家 | 框架 |
|------|------|
| Marty Cagan | Problem space vs Solution space |
| Teresa Torres | Continuous Discovery, Opportunity Trees |
| Clayton Christensen | Jobs to be Done |

### 致謝

AI PRD 工作流方法論靈感來自 [PM 的產品經理人生](https://pmtony.substack.com/) - 一個分享 AI 增強產品管理實戰心得的 Substack 電子報。

### 授權

MIT
