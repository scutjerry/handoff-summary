# handoff-summary

`handoff-summary` is a read-only Codex skill for turning a long chat or one or more transcript files into a compact handoff brief for the next conversation.

## What it does

- Summarizes the current chat and/or transcript files.
- Keeps project state, progress, goals, acceptance criteria, risks, and next steps together in one place.
- Produces a handoff that can be pasted into a fresh chat.

## When to use it

- A conversation is getting too long.
- You want to continue the work in a new chat.
- You have one or more transcript files or transcript IDs to consolidate.

## Output structure

The summary uses these sections:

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

## Input rules

- The current conversation can be used as a source.
- Transcript IDs should point to Markdown or plain-text transcript files.
- Multiple transcripts are supported.
- When the source order is clear, keep it.
- When information is missing, the summary says `not mentioned` or `unknown`.
- The skill does not edit files or write back into the project.

## Install

This repository is a Codex skill package. Copy or install the repository contents into your Codex skills path, then invoke `$handoff-summary`.

## Files

- `SKILL.md` - the skill instructions
- `agents/openai.yaml` - Codex UI metadata

