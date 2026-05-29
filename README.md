# 多人客户访谈纪要

将多人客户访谈（一位访谈者同时访谈多位客户方代表，如 CEO、CTO、CFO）的逐字稿，自动整理为按访谈话题分区、不同角色发言并列对比的结构化纪要。

## 核心能力

- **Stage 1 — 生成纪要**：输入访谈逐字稿 → 输出按话题分区的结构化纪要（同一话题下，CEO/CTO/CFO 等不同角色的发言并列展示，便于横向对比）
- **Stage 2 — 提示词自优化**：输入 AI 原稿 + 人工修订稿 + 逐字稿 → 差异分析 → 归因 → 优化提示词

## 与「咨询BD会议纪要」Skill 的区别

| | 咨询BD会议纪要 | 多人客户访谈纪要 |
|---|---|---|
| 场景 | 咨询顾问向客户汇报/演示 | 访谈者向多位客户提问 |
| 组织逻辑 | 按**客户发言人**分区 | 按**访谈话题/问题**分区 |
| 核心信息 | 客户的反馈、顾虑、决策倾向 | 不同角色对同一问题的回答对比 |
| 咨询方角色 | 汇报人（被动记录） | 提问人（问题作为结构锚点） |

## 适用场景

- 管理咨询项目启动阶段的客户需求访谈
- 多部门/多角色的集体客户访谈
- 战略规划、数字化转型等需要跨职能视角的访谈

## 安装到 Claude Code

### 方式一：复制到用户 skills 目录

```bash
# Windows (PowerShell)
Copy-Item -Recurse multi-client-interview-minutes $env:USERPROFILE\.claude\skills\

# macOS / Linux
cp -r multi-client-interview-minutes ~/.claude/skills/
```

### 方式二：GitHub Clone

```bash
git clone https://github.com/YOUR_USERNAME/multi-client-interview-minutes.git ~/.claude/skills/multi-client-interview-minutes
```

重启 Claude Code 后，输入「帮我整理多人客户访谈纪要」即可触发。

## 在其他 LLM 中使用

将 `prompt.md` 作为 system prompt，附上访谈逐字稿。

### API 调用示例（Anthropic SDK）

```python
import anthropic

with open("prompt.md", "r", encoding="utf-8") as f:
    system_prompt = f.read()

with open("transcript.txt", "r", encoding="utf-8") as f:
    transcript = f.read()

client = anthropic.Anthropic()
response = client.messages.create(
    model="claude-opus-4-7",
    max_tokens=8000,
    system=system_prompt,
    messages=[{"role": "user", "content": f"请根据以下访谈逐字稿，生成多人客户访谈纪要：\n\n{transcript}"}]
)
```

## 输入要求

| 模式 | 必需输入 |
|------|---------|
| Stage 1（生成纪要） | 访谈逐字稿文件路径 |
| Stage 2（优化提示词） | 逐字稿 + AI 原稿 + 人工修订稿 |

逐字稿格式要求：说话人标注（如「访谈者：」「客户(CEO)：」），ASR 转写即可。需包含访谈者的提问内容以作为话题锚点。

## 输出结构

按访谈话题/问题分区，每个话题下：

1. 访谈者提问（原文关键信息）
2. 客户(角色A)发言
3. 客户(角色B)发言
4. ……
5. 客户间互动（如有）

## 提示词持续优化

每次使用 Stage 2 对照人工修订版分析差异并归因，自动将可复用的改进规则写入 `prompt.md`，旧版本归档至 `history/`。越用越准。
