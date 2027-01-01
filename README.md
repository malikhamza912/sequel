# Sequel

<p align="center">
  <strong>Every chat has a next chapter.</strong><br>
  Carry your project’s full story into a fresh AI coding chat.
</p>

---

## The story

You’ve been building a project with an AI coding agent for days. The current chat is getting long, but the work is in the middle of a module. Maybe you’re debugging a difficult issue, waiting on a decision, or partway through a feature.

Moving to a new chat usually means writing a knowledge transfer by hand, copying it across, then explaining what the next agent should do.

Sequel makes that transition a one-word workflow. Send **Sequel** or **sequel** by itself. Sequel records the project and conversation from the original goal through the exact stopping point, then prepares a copy-ready handoff for you to paste into a new chat.

## What Sequel carries forward

The transfer can be as detailed as the work requires. It includes:

- The project’s purpose, original request, constraints, and preferences
- Each relevant module or workstream and its role
- Work completed, decisions made, and files changed
- Challenges encountered, attempts made, and how issues were resolved
- Commands, checks, and results needed to continue
- The current status and the last action taken before the move
- Open questions, blockers, dependencies, and the next concrete step
- A ready-to-use kickoff prompt for the next chat

Unfinished work stays unfinished in the transfer. The next chat receives the real current state, without a forced conclusion.

## How it works

```mermaid
flowchart LR
    A[Long-running project chat] --> B[Detailed Sequel transfer]
    B --> C[User creates a new chat]
    C --> D[Paste transfer and continue]
```

Sequel returns the complete transfer and next-agent instructions together as one copy-ready block. You create the new chat yourself and paste the block as its opening message.

## Trigger

Send exactly one of these as the entire message:

```text
Sequel
```

```text
sequel
```

Do not add punctuation or other words. Mentioning Sequel in a sentence is not the trigger.

> Agent Skills are instruction packages, not hard-coded message listeners. The exact whole-message rule is included in the skill instructions, but each agent controls how and when it selects skills.

## Install

Run the command for your agent to install Sequel. To update an existing clone, run the matching pull command below. Start a new agent session if the updated skill does not appear.

### Claude Code

```sh
git clone https://github.com/malikhamza912/sequel.git ~/.claude/skills/sequel
```

Update an existing installation:

```sh
git -C ~/.claude/skills/sequel pull
```

### Codex

```sh
git clone https://github.com/malikhamza912/sequel.git ~/.codex/skills/sequel
```

Update an existing installation:

```sh
git -C ~/.codex/skills/sequel pull
```

### Cursor

```sh
git clone https://github.com/malikhamza912/sequel.git ~/.cursor/skills/sequel
```

Update an existing installation:

```sh
git -C ~/.cursor/skills/sequel pull
```

## About

This repository contains Sequel’s portable Agent Skill and its installation guide. The skill has no external dependencies; it packages the handoff workflow in a single `SKILL.md` file.
