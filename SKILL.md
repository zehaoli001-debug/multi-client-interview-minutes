---
name: multi-client-interview-minutes
description: Use when the user wants to turn a multi-client interview transcript into structured minutes organized by interview topic. This skill handles scenarios where one interviewer questions multiple client representatives (e.g., CEO, CTO, CFO) at the same time, with each client answering from their own perspective. Minutes are organized by interview topic/question, with each client's response shown side by side for easy comparison. Also supports iterative prompt optimization from human-revised minutes. Trigger on requests about 多人客户访谈纪要, 客户需求访谈整理, 客户集体访谈, multi-client interview minutes, client group interview, or when the user provides a transcript of one interviewer questioning multiple client representatives.
---

# Multi-Client Interview Minutes

Always read the baseline prompt from `{baseDir}\prompt.md` first.

Use this skill in two stages.

## Stage 1: generate minutes from transcript

Use this stage when the user provides only a transcript and wants structured multi-client interview minutes.

Required input:

- `transcript_path=...`

Workflow:

1. Read `{baseDir}\prompt.md` as the current baseline prompt.
2. Read the transcript from `transcript_path`.
3. Identify all speakers: the interviewer side and the client side (multiple client representatives with roles).
4. Extract the interviewer's questions as the organizing framework.
5. Detect the transcript's primary language from the source text itself.
6. For each interview topic/question, extract and organize all client responses by speaker.
7. Generate the multi-client interview minutes strictly according to the baseline prompt.
8. For primarily English transcripts, produce two deliverables: a bilingual Chinese-English memo with sentence-level correspondence, and a full Chinese translated transcript.
9. Stop after outputting the required deliverable(s).

Default rule:

- If the user does not provide a human-revised memo, treat the current prompt as good enough for this round.
- Do not perform difference analysis, attribution analysis, or prompt optimization.

## Stage 2: optimize the prompt from human revisions

Use this stage only when the user provides a transcript, the AI-generated memo, and the human-revised memo.

Required input:

- `transcript_path=...`
- `draft_minutes_path=...`
- `revised_minutes_path=...`

Workflow:

1. Read `{baseDir}\prompt.md` as the current baseline prompt.
2. Read the transcript, the AI-generated memo, and the human-revised memo.
3. Compare the draft memo and the revised memo, and extract all meaningful edits as: added content, deleted content, rewritten content, restructured content, and reclassification.
4. Verify each edit against the transcript instead of judging only from the two memo versions.
5. Attribute each edit to one of these buckets:
   - omission fixed
   - factual correction
   - classification correction
   - speaker/role correction
   - question anchoring error
   - uncertainty restored
   - unsupported inference removed
   - insufficient detail corrected
   - style-only adjustment
6. Convert only reusable patterns into prompt updates.
7. Do not convert one-off preferences or style-only edits into prompt rules.
8. Before overwriting `{baseDir}\prompt.md`, archive the current full prompt into `{baseDir}\history\` with a timestamped filename like `prompt_2026-05-27_01.md`.
9. Output the next full prompt version based on the baseline prompt and mention the archive filename created for this update.

## Output format

### Stage 1 output

Output only the required deliverable(s):

- For non-English-primary transcripts, output the structured multi-client interview minutes.
- For English-primary transcripts, output the bilingual memo and the full Chinese translated transcript.

### Stage 2 output

Output in this order:

1. 差异总览
2. 修改归因
3. 提示词优化清单
4. 优化后完整提示词

## Working rules

- Ground every judgment in the transcript.
- Keep prompt updates focused on recurring and reusable issues.
- Treat transcript evidence as the source of truth when draft and revised versions conflict.
- When an edit only improves wording but does not fix omission, fidelity, classification, speaker identification, question anchoring, uncertainty, or detail, mark it as style-only.
- Do not optimize the prompt unless the revised memo is provided.
