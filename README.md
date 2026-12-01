# Sequel

<p align="center">
  <strong>Every chat has a next chapter.</strong><br>
  Carry your project’s full story into a fresh AI coding chat.
</p>

---

## The story

You’ve been building a project with an AI coding agent for days. The current chat is getting long, but the work is in the middle of a module. Maybe you’re debugging a difficult issue, waiting on a decision, or partway through a feature.

Moving to a new chat usually means writing a knowledge transfer by hand, copying it across, then explaining what the next agent should do.

Sequel makes that transition a one-word workflow. Send **Sequel** or **sequel** by itself. Sequel records the project and conversation from the original goal through the exact stopping point, then prepares the next chat to continue.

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
    B --> C{Can the agent create a new project chat?}
    C -->|Yes| D[New chat starts with the transfer]
    C -->|No| E[Copy-ready transfer and kickoff prompt]
```

When Codex chat controls are available, Sequel can start a fresh chat in the same identifiable project with the transfer as its opening prompt. Other agents return the transfer and kickoff prompt together as one block to paste into a new chat.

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

Run the command for your agent, then start a new session if Sequel does not appear.

### Claude Code

```sh
git clone https://github.com/malikhamza912/sequel.git ~/.claude/skills/sequel
```

### Codex

```sh
git clone https://github.com/malikhamza912/sequel.git ~/.codex/skills/sequel
```

### Cursor

```sh
git clone https://github.com/malikhamza912/sequel.git ~/.cursor/skills/sequel
```

### Gemini CLI

```sh
git clone https://github.com/malikhamza912/sequel.git ~/.gemini/skills/sequel
```

### GitHub Copilot CLI

```sh
git clone https://github.com/malikhamza912/sequel.git ~/.copilot/skills/sequel
```

### OpenCode

```sh
git clone https://github.com/malikhamza912/sequel.git ~/.config/opencode/skills/sequel
```

