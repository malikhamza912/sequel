---
name: sequel
description: Run a complete Codex chat transfer only when the entire user message is exactly “Sequel” or “sequel”, with no extra words or punctuation.
---

# Sequel

## Exact trigger

Activate this skill only when the entire user message, after trimming surrounding whitespace, is exactly `Sequel` or `sequel`.

Do not activate when the word appears with any other text, punctuation, quotation marks, or code. Do not activate based on a request phrased in other words. If the message is not an exact match, handle it normally.

## Transfer

Create a self-contained, start-to-current account of the chat and project context. Favor completeness over brevity; a long transfer is appropriate when the work is substantial. Organize it so the next chat can quickly find details, while preserving the history needed to understand how the project reached its current state. Include:

- Project purpose, original request, background, scope, constraints, and user preferences.
- The relevant modules, components, workflows, or workstreams and what each is responsible for.
- Work completed so far, grouped by module or phase, with important decisions, rationale, and changed files or artifacts.
- Challenges encountered, attempts made, and how each was resolved. Retain unresolved failures and avoid presenting workarounds as full fixes.
- Important commands, tests, checks, and outcomes that help continue the work.
- Where the project stands now and the exact last action taken before the transfer, including its result.
- Remaining work, blockers, dependencies, open questions, and the next concrete step.
- Important assumptions or unverified details, clearly labeled. Never guess to fill a gap.

End with a ready-to-use kickoff prompt. It must tell the next chat to read the full transfer, continue from the exact current point, and take the next concrete action without repeating completed work. The user should not need to add an explanation or request an acknowledgement. Keep the prompt together with the transfer so it is ready to paste as one block.

## Continue in a new chat

When Codex chat controls are available, identify the active project from the current repository or path, look up its exact project ID with `list_projects`, and create a fresh local project chat with `create_thread`. Put the transfer and kickoff prompt in the new chat’s initial prompt. If relevant uncommitted changes must carry over, start from the working tree; otherwise use the project’s default starting state. Never guess a project ID or create a projectless chat when the user asked to stay in the same project.

If the project is ambiguous, ask one concise question before creating the chat. If chat controls are unavailable, return the complete transfer and kickoff prompt in one copyable block. Report accurately whether a new chat was created. Do not archive, delete, or modify the source chat.

