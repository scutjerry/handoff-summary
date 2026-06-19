---
name: handoff-summary
description: Use when a conversation is getting too long, when switching to a new chat, when the user provides one or more transcript IDs or transcript files, or when the user needs a read-only handoff summary for the next chat.
---

# Handoff Summary

## Purpose

Create a read-only handoff brief that lets the next chat continue without depending on old memory. Summarize the current conversation and/or provided transcript files into a compact next-chat context package.

## When To Use

- The current chat is getting too long and context quality may degrade.
- The user wants to start a fresh chat and carry the work over.
- The user provides one or more conversation IDs and matching transcript files.
- The user asks for a next-chat briefing, transition note, or project handoff summary.

## Input Rules

- Treat the active conversation as a valid source when it is explicitly part of the handoff request.
- Treat transcript IDs as pointers to user-provided Markdown or plain-text transcript files.
- Support one or many transcript IDs/files in a single handoff.
- Preserve the user-provided order when it is clear. If order is unclear, use timestamp order or filename order.
- Read only. Do not edit files, generate patches, or write back into the project.

## Output Rules

Write the summary in the language of the input. If the input is mixed, default to Chinese.

Use this structure:

1. Project stage
2. Completed work
3. Remaining work
4. Project constitution / norms / docs
5. Current progress
6. Project goals
7. Acceptance criteria
8. Known risks
9. Unified architecture
10. Next actions
11. Opening prompt for the next chat

Rules:

- Include source IDs or filenames at the top.
- State only confirmed facts.
- If something is missing, write "not mentioned" or "unknown".
- Do not guess, infer hidden intent, or fill gaps from memory.
- When multiple sources conflict, prefer the newest explicit statement. If conflict remains, call it out directly.

## Reading Strategy

1. Identify the active source set: current chat, provided transcript file(s), or both.
2. Extract project state first: stage, progress, completed work, remaining work.
3. Extract governing material next: constitution, norms, docs, architecture, and constraints.
4. Extract outcome material next: goals, acceptance criteria, known risks, and next actions.
5. Merge repeated facts conservatively and keep conflicts visible.
6. End with a short opening prompt that the next chat can use immediately.

## Output Shape

Prefer a concise, structured handoff that is easy for another model to scan and reuse. Keep it practical, direct, and ready to paste into a fresh chat.

