---
name: sequel
description: Prepare a complete, copy-ready chat knowledge transfer only when the entire user message is exactly “Sequel” or “sequel”.
---

# Sequel

## Exact trigger

Activate this skill only when the entire user message, after trimming surrounding whitespace, is exactly `Sequel` or `sequel`.

Do not activate when the word appears with any other text, punctuation, quotation marks, or code. Do not activate based on a request phrased in other words. If the message is not an exact match, handle it normally.

## Purpose

Prepare a complete knowledge transfer (KT) of the conversation and project from the original goal through the current moment. The user will manually copy and paste the KT into a new chat. Never create, open, or move the user to another chat.

## Build the KT

Write a self-contained transfer that gives the next agent the context and instructions to understand the work and continue from the exact current point. Favor completeness over brevity when the conversation is substantial. Keep the transfer as one copyable block and include:

- Project purpose, original request, background, scope, constraints, and user preferences.
- Relevant modules, components, workflows, and what each is responsible for.
- Work completed so far, grouped by module or phase, with decisions, rationale, and changed files or artifacts.
- Challenges encountered, attempted approaches, and how issues were resolved. Preserve unresolved failures; do not present workarounds as full fixes.
- Important commands, checks, and outcomes that help the next agent continue.
- Current state and the exact last action taken before the handoff, including its result.
- Remaining work, blockers, dependencies, open questions, and the next concrete step.
- Assumptions and unverified details, clearly labeled. Do not guess to fill gaps.

Include direct instructions for the next agent to read the complete KT, understand what the project and current module are, recognize what has already been done and where work stands, and continue with the next concrete step without repeating completed work. The next agent should confirm it has read and understood the transfer before moving forward.

## Required final paragraph

End the KT with this exact paragraph, replacing no words and adding nothing after it:

> Here is a complete KT and memory pass to you from the previous chat we were working on regarding this above mentioned module, once you make sure and confirm you now know and understand everything and are up to date with everything, then we can move forward with what's left to do or what's new to do.
