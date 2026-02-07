# UI Pattern Playbook – README

This repository contains a standalone Markdown playbook that teaches AI agents
(Cursor, Codex, Claude) how to generate **grandma-usable, enterprise-demo-ready UI**
for a voice-agent builder.

The core deliverable is:
- `ui-pattern-playbook.md`

This README explains how to use and test it.

---

## What This Is

- A **design-system contract for AI**
- Written in plain Markdown
- Deterministic and vendor-agnostic
- Designed to sit **above** existing developer-oriented voice agent systems

The playbook does **not** redesign your backend or admin UI.
It defines how AI should generate a safer, simpler UI layer on top of it.

---

## What This Is Not

- Not a prompt library
- Not a UI spec for a specific framework
- Not tied to any vendor (e.g. Vapi, ElevenLabs)

---

## How to Use This File (Quick Start)

### Option 1: Cursor
1. Open Cursor
2. Open `ui-pattern-playbook.md`
3. In a chat or inline prompt, reference the file:
   > “Use the rules in `ui-pattern-playbook.md` to generate…”

### Option 2: Claude
1. Upload or paste `ui-pattern-playbook.md`
2. Ask Claude to follow it explicitly:
   > “Follow this playbook exactly. Fail generation if rules are violated.”

### Option 3: Codex / Other Agents
- Load the file as system or reference context
- Instruct the agent to treat it as authoritative

---

## Recommended Test Prompts

Use these to evaluate outputs consistently.

### 1. Rule Builder (Scheduling Constraint)
> Generate a rule builder UI that lets an office admin say:
> “Dr. Jane does not want more than three complex cases on Wednesdays.”
> Include simulation, conflict detection, and a publish gate.

### 2. Global Rules & Governance
> Generate a Global Rules console with versioning, audit log, and rollback.
> Show how changes are reviewed before publish.

### 3. Voice Agent Setup Wizard
> Generate a setup wizard from template selection to publish,
> including tool connection, testing, error recovery, and safe defaults.

---

## How to Judge Outputs

A “good” output should:
- Be understandable by a non-technical medical office admin
- Explain impact before asking for commitment
- Include undo / restore for destructive actions
- Show clear states (loading, error, success)
- Look demo-ready for enterprise buyers

A “bad” output:
- Exposes raw mechanics without explanation
- Lacks simulation or recovery paths
- Assumes technical knowledge
- Skips accessibility or polish

---

## Where to Look First in the Playbook

If you’re reviewing quickly:
1. **How an AI Should Apply This File** (execution rules)
2. **Grandma-Usable Defaults**
3. **Enterprise-Wow Defaults**
4. **Rule Builder (Gold Pattern)**
5. **Demo Wow Moments**

These sections define most of the behavior.

---

## Notes for Evaluators

- The playbook is intentionally strict.
- AI is instructed to **fail generation** if key rules are violated.
- This is by design to ensure demo-ready quality.

---

## License / Usage

This playbook may be used, adapted, or internalized by the evaluating team.
Authorship credit is retained by the creator.
