# Sequel

<p align="center">
  <strong>Every chat has a next chapter.</strong><br>
  A portable knowledge-transfer skill for long-running coding work.
</p>

<p align="center">
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
  <img alt="Agent Skills" src="https://img.shields.io/badge/format-Agent%20Skills-6e56cf.svg">
</p>

---

## The story

You have been working with an AI coding agent on a project for days. The conversation has grown long, but the work is in the middle of a module. You may be debugging a stubborn issue, waiting on a decision, or partway through a change.

Starting a new chat usually means writing a knowledge transfer by hand, copying it over, and explaining what the next agent should do.

Sequel makes that transition a single-word workflow. Send **Sequel** or **sequel** by itself. The skill builds a detailed record of the project and the conversation’s current stopping point, then prepares the next chat to continue from there.

## What Sequel carries forward

The transfer is allowed to be long when the project needs detail. It covers:

- The project’s purpose, original request, constraints, and preferences
- Each relevant module or workstream and its role
- Work completed, important decisions, and files changed
- Challenges encountered, attempts made, and how issues were resolved
- Commands, checks, and results needed to continue
- The exact current state and the last action taken before the move
- Open questions, blockers, dependencies, and the next concrete step
- A ready-to-use kickoff prompt for the next chat

Unresolved work stays unresolved in the transfer. The next chat receives the state as it is, without a forced conclusion.

## How it works

```mermaid
flowchart LR
    A[Long-running project chat] --> B[Detailed Sequel transfer]
    B --> C{Can this agent create a project chat?}
    C -->|Yes| D[New chat starts with the transfer]
    C -->|No| E[Copy-ready transfer and kickoff prompt]
```

Codex can create a fresh chat in the same identifiable project when its chat controls are available. In agents without that capability, Sequel returns the complete transfer and kickoff prompt together as one block to paste into a new chat.

## Trigger

Send exactly one of these as the entire message:

```text
Sequel
```

```text
sequel
```

Do not add punctuation or other words. Mentioning the word inside a sentence is not the trigger.

> **Host behavior:** Agent Skills are instruction packages, not hard-coded message listeners. Sequel specifies the exact whole-message rule in its skill description and instructions, but each agent decides when to load a skill. Automatic invocation may vary by host.

## Install

This is a standard Agent Skill: one `SKILL.md` with portable instructions. Clone this repository directly into the personal skills folder for your agent.

### Recommended shared location

Several agents support the shared `~/.agents/skills` directory. Use this once for Codex, Cursor, Gemini CLI, GitHub Copilot CLI, or OpenCode:

**macOS / Linux**

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/malikhamza912/sequel.git ~/.agents/skills/sequel
```

**Windows PowerShell**

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.agents\skills" | Out-Null
git clone https://github.com/malikhamza912/sequel.git "$env:USERPROFILE\.agents\skills\sequel"
```

### Agent-specific locations

| Agent | Personal skill folder |
| --- | --- |
| [Codex](https://learn.chatgpt.com/docs/build-skills) | `~/.agents/skills/sequel` or `~/.codex/skills/sequel` |
| [Claude Code](https://code.claude.com/docs/en/skills) | `~/.claude/skills/sequel` |
| [Cursor](https://cursor.com/docs/skills) | `~/.agents/skills/sequel` or `~/.cursor/skills/sequel` |
| [Gemini CLI](https://geminicli.com/docs/cli/skills/) | `~/.agents/skills/sequel` or `~/.gemini/skills/sequel` |
| [GitHub Copilot CLI](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) | `~/.agents/skills/sequel` or `~/.copilot/skills/sequel` |
| [OpenCode](https://opencode.ai/docs/skills/) | `~/.agents/skills/sequel` or `~/.config/opencode/skills/sequel` |

For a native location, replace `~/.agents/skills` in the clone command with the path for your agent. In PowerShell, replace `$env:USERPROFILE\.agents\skills` with the matching path under `$env:USERPROFILE`.

The skill folder must contain `SKILL.md` directly. Start a new agent session if the skill does not appear in an already-open session.

## Update

From the folder where you installed Sequel, run:

```sh
git pull
```

## License

MIT. See [LICENSE](LICENSE).

