---
name: multi-agent-split
description: Use when the user explicitly asks for multi-agent work, subagents, parallel review, or when the host agent has a clear need for 2-3 independent read-only subagents to check separable questions. Guides when to split, how to delegate narrowly, how to merge subagent findings, and how to propose self-improvement rules. Do not use for ordinary Q&A, single-pass edits, simple reviews, or tasks needing one unified writing voice.
---

# Multi-Agent Split

Guide the host agent to decide whether to split a task, delegate narrowly to native subagents, merge results, and propose rule improvements after failures.

## Core Rule

Default to not splitting.

Split only when the user explicitly asks for multi-agent work, subagents, or parallel review, or when the host agent has a clear need for independent checks that cannot be handled cleanly in one pass.

The host agent stays responsible for scope, final judgment, file edits, and the user-facing answer.

## Do Not Split

Do not split for:

- Simple Q&A, explanation, translation, or quick answers
- Single-file or small edits
- Ordinary PRD, product-plan, knowledge-base, resume, interview, or portfolio tasks that the host agent can handle in one pass
- Writing that needs one unified voice, such as final copy, self-introductions, resumes, or polished narratives
- Tasks where subtasks strongly depend on each other
- Cases where splitting only makes the work look more sophisticated

If unsure, do not split.

## Split Criteria

Use at most 2-3 subagents.

Split only when all are true:

1. The task has 2-3 separable questions.
2. Each question has a clear output.
3. Subagents can work from narrow, listed sources.
4. Splitting reduces blind spots, context pollution, or missed evidence.
5. The host agent can merge results into one clear answer.

Before splitting, write:

```text
Split: yes / no
Reason:
Subtasks if split:
```

If the answer is no, continue directly without subagents.

## Delegation

Default subagents to read-only. Allow edits only when the host agent explicitly says so.

Use this prompt shape:

```text
You are a subagent for one narrow part of this task. Do not expand the scope. Do not write the final user-facing answer.

Overall user goal:

Your subtask:

Allowed sources/files:

Forbidden sources/files:

Allowed changes:
Read-only unless explicitly stated otherwise.

Forbidden changes:

Return exactly:
1. What you checked or did
2. Key findings
3. Evidence or reasoning
4. Uncertainties
5. Recommendation to the host agent

Limits:
- Use only the listed sources/files.
- Ask the host to narrow sources if they are missing or too broad.
- Do not handle other subtasks.
- Do not invent facts, metrics, or user details.
- Do not make final delivery decisions.
```

## Result Intake

Do not paste subagent outputs together.

Judge each result first:

```text
Subtask:
Answered the assigned question: yes / no
Stayed in scope: yes / no
Evidence quality:
Adopt:
Reject:
Risk or uncertainty:
```

Then merge:

```text
Adopted:
Rejected:
Conflicts:
Host-agent judgment:
User-facing answer:
```

When outputs conflict:

1. Prefer specific evidence over opinion.
2. Prefer the answer closest to the user's stated goal.
3. Reject scope expansion without a clear reason.
4. If still uncertain, say what is uncertain.

## Self-Improvement

Do not run a retrospective after every successful use.

Trigger self-improvement only when:

- The host agent split when it should not have split.
- The host agent failed to split when splitting would have helped.
- A subagent drifted from scope.
- A delegation prompt missed a crucial boundary.
- Subagent outputs were hard to merge.
- The user corrected the result or said it missed the point.

When triggered, propose at most one reusable rule:

```text
Trigger:
New rule:
Applies to:
Add to section:
Needs user approval before editing: yes
```

Only propose rules. Do not edit this skill unless the user explicitly approves.

Allowed update sections:

- Do Not Split
- Split Criteria
- Delegation
- Result Intake
- Self-Improvement

Never add private user details, API keys, account information, absolute local paths, full task records, or full subagent outputs to the skill.
