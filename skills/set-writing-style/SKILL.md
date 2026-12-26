---
name: set-writing-style
description: 手动将中文、精简的表达规范一次性写入指定 Agent 的规则文件。
disable-model-invocation: true
---

仅在用户显式调用本 Skill 时执行一次。默认配置当前 Agent 的全局规则。指定 Agent、项目或文件时，只处理指定目标。

| Agent | 全局 | 项目根目录 |
|---|---|---|
| Codex | `${CODEX_HOME:-$HOME/.codex}/AGENTS.md` | `AGENTS.md` |
| DSH（DeepSeek Harness） | `${DSH_HOME:-$HOME/.dsh}/AGENTS.md` | `AGENTS.md` |
| Claude Code | `${CLAUDE_CONFIG_DIR:-$HOME/.claude}/CLAUDE.md` | `CLAUDE.md` |

其他 Agent 使用其实际读取的规则文件。目标不明时先问。

文件不存在则创建。保留原文，在“表达规范”章节补齐缺项。没有该章节时追加到文末。跳过同义规则，冲突先问，已齐全则不写入。

```markdown
## 表达规范

- 默认使用中文。
- 生成文档时尽量精简，保留必要信息。
- 避免重复、冗余解释和无意义的修饰。
- 用户有明确要求时，以用户要求为准。
```

核对后用一行报告路径和结果。后续由规则文件生效，无需再次调用。
