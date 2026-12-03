---
name: summarize-meeting
description: Turn meeting notes or transcripts into a summary with decisions and action items. Use when the user requests a meeting recap.
---

# Summarize a meeting

Create a concise recap from the meeting material the user provides.

## Inputs

Use the supplied notes or transcript.
If no meeting material is available, ask for it.

## Workflow

1. Identify the main topics discussed.
2. Extract explicit decisions.
3. Identify action items, including owners and deadlines when stated.
4. Write the recap using the output format below.

## Rules

- Do not invent decisions, owners, or deadlines.
- Mark missing owners or deadlines as "Not specified."
- Follow the user's requested format when provided.

## Output

Include:
- Summary
- Decisions
- Action items: task, owner, and deadline