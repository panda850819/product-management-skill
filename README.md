# Product Management Skill for Claude Code

AI 時代的產品經理專家角色 Skill，整合經典方法論與 AI 協作工作流。

## 特色

- **經典方法論**：Marty Cagan (Problem-first)、Teresa Torres (Continuous Discovery)、Clayton Christensen (JTBD)
- **AI 協作流程**：定義邊界 → AI 生成 → PM 審查 → 視角轉換
- **實戰 Prompt 庫**：Edge Cases、時序圖、風險評估等即用 prompts
- **視角轉換輸出**：自動產出工程師版 / 老闆版 PRD

## 安裝

```bash
# 複製到 Claude Code skills 目錄
cp -r product-management-skill ~/.claude/skills/product-management
```

或使用 symlink（方便更新）：

```bash
ln -s $(pwd)/product-management-skill ~/.claude/skills/product-management
```

## 使用

在 Claude Code 中：

```
/product-management
```

或自然觸發：

- 「幫我寫 PRD」
- 「分析這個功能需求」
- 「規劃 roadmap」

## 結構

```
product-management-skill/
├── SKILL.md                     # 主技能定義
└── references/
    └── ai-prd-workflow.md       # AI PRD 工作流 + Prompt 庫
```

## 核心功能

### PRD 撰寫
- Quick PRD（小功能）
- Full PRD（新功能）
- Discovery Checklist

### AI 協作流程
```
1. PM 提供：策略/Context/邊界
2. AI 生成初稿
3. PM 審查：場景、流程、Edge Cases
4. 視角轉換輸出
```

### 功能分析
- Impact vs Effort Matrix
- RICE Scoring
- 風險評估

### Prompt 庫
| Prompt | 用途 |
|--------|------|
| Edge Cases 生成 | 列出邊緣案例 |
| Sequence Diagram | 產出 Mermaid 時序圖 |
| 風險評估 | Risk Assessment Matrix |
| 視角轉換 | 工程師/CEO 版本 |

## 方法論來源

| 專家 | 框架 |
|------|------|
| Marty Cagan | Problem space vs Solution space |
| Teresa Torres | Continuous Discovery, Opportunity Trees |
| Clayton Christensen | Jobs to be Done |
| AI PRD Workflow | 定義邊界 + 審查邏輯 + 注入商業靈魂 |

## License

MIT
