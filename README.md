# session-audit

An [Agent Skill](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for Claude that runs a quick memory audit at the end of a work session.

## The problem

You correct Claude, state a preference, or make a decision mid-session, then the session ends and it's gone. Next session, you say it again.

## What this skill does

Say "audit this session" and Claude will:

1. Scan the whole conversation for four signals: corrections you made, preferences you stated, decisions you took, and new context you shared.
2. Check each one against your existing memory files (CLAUDE.md, MEMORY.md, `memory/` folder) and drop anything already saved.
3. Present each new finding with exact proposed wording, the file it belongs in, and why it matters next time.
4. Write only the findings you approve. Nothing is saved without your sign-off.

If your workspace has no memory files yet, the skill offers to set up a minimal pair: one CLAUDE.md for behavior rules, one MEMORY.md for facts.

## Install

**Claude Code:** copy the `session-audit` folder into `~/.claude/skills/` (personal) or `.claude/skills/` in your project.

**Claude Desktop / Cowork:** add the skill under Settings > Capabilities.

## Usage

At the end of a session, say any of:

- "audit this session"
- "session audit"
- "what did we miss?"
- "end of session check"

Example output:

```
**1. You corrected my email sign-off twice**

- The rule or fact: Sign off emails with "Best" only, no full name.
- Where it goes: CLAUDE.md, voice section
- Why: Avoids the same correction in every future draft.
```

## How it differs from other memory skills

Other skills review conversations to improve CLAUDE.md. This one is built around four specific design choices:

**1. Four named signal types, not a general "look for improvements."** The scan targets corrections (you fixed Claude's output, which reveals a hidden rule), explicit preferences ("always," "never," "from now on"), decisions that affect future work, and new context (people, terminology, project facts). Naming the signals makes the scan repeatable instead of vibes-based.

**2. Dedupe before proposing.** Every finding is checked against what your memory files already say. You only see genuinely new items, never a re-proposal of rules you saved last week.

**3. Approval gate.** Nothing is written without your sign-off. Findings arrive pre-sorted into "recommend" and "your call," each with exact proposed wording, so approving takes seconds but you stay in control. If a session taught nothing, it says "clean session" instead of inventing findings.

**4. Behavior and facts go to different files.** Rules ("always do X") route to a CLAUDE.md, which the agent treats as instructions. Changeable facts (contacts, project status, decisions) route to a MEMORY.md or `memory/` folder, which the agent treats as reference. Keeping them apart keeps instruction files short and fact files honest, and the skill respects deeper structures (per-project files, a `memory/` archive) if you have them.

It deliberately does not reorganize or clean up your files. One job: catch what this session taught, and file it where it belongs.

## License

MIT
