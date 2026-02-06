# UI Pattern Playbook
Version: 1.0  
Audience: AI agents (Cursor, Codex, Claude)  
Purpose: Generate grandma-usable, enterprise-demo-ready UI for a voice-agent builder  
Authority: This file is standalone and authoritative. If conflicts exist, follow this file.

---

## 0. How an AI Should Apply This File (HARD GATE)

### Execution Order
1. Read **Global System Rules**
2. Apply **Grandma-Usable Defaults**
3. Select the appropriate **Pattern**
4. Generate UI in this order:
   - Anatomy
   - Layout
   - Interactions
   - States
5. Apply **Accessibility Checklist**
6. Apply **Enterprise-Wow Defaults**
7. Validate all rules

### Fail Generation If
- Accessibility requirements are unmet
- Destructive actions lack preview + undo
- Advanced mechanics appear without explanation
- Visual or interaction polish is missing

---

## 1. Global System Rules (Non-Negotiable)

### Language & Tone
- Use plain language
- Define jargon inline
- Explain intent before asking for input

### Safety & Forgiveness
- Nothing is permanent until Publish
- Undo or Restore required for destructive actions
- Preview required before Publish

### Visual Quality
- Comfortable density by default
- Clear hierarchy: Title → Summary → Action
- Skeleton loading for async states

### Motion
- Subtle, purposeful motion only
- Reduced-motion support required

### Accessibility
- Full keyboard navigation
- Visible focus states
- WCAG AA color contrast minimum

---

## 2. Grandma-Usable Defaults

- Simple Mode is fully capable
- Advanced Mode reveals mechanics, not power
- Examples appear next to inputs
- Multi-step flows show progress
- System summarizes impact before commit

---

## 3. Enterprise-Wow Defaults (HARD GATE)

### Visual System
- 8-pt spacing grid
- Minimum 3-level type hierarchy
- Max 3 elevation layers

### Enterprise Credibility
- Role-aware actions
- Audit logs for all changes
- Versioning with rollback
- Publish gates with risk summaries

---

## 4. Demo Wow Moments (REQUIRED)

### 1. Explain-Why Rule Simulator
Shows allowed/blocked results, explains why, and suggests fixes.

### 2. Version Diff + Rollback
Highlights rule changes with one-click rollback.

### 3. Publish Gate Risk Summary
Summarizes impact, affected users, risk level, and rollback option.

---

## 5. Core Pattern Contract

Every pattern MUST include:
- Intent
- When to use / avoid
- Anatomy
- Layout rules
- Interaction rules
- States
- Microcopy rules
- Accessibility
- Variants
- Anti-patterns
- Example (YAML / JSON / pseudocode)

---

## 6. Core UI Patterns (Category A)

### Navigation
Purpose: Move between areas without dead ends.

### Forms (Single & Multi-Step)
Explain purpose first; validate inline; show progress.

### Validation
Inline, plain-language errors with recovery steps.

### Data Display (Tables / Lists / Cards)
Show summary first, details on demand.

### Search / Filter / Sort
Intent-based labels; advanced filters hidden by default.

### Empty / Loading / Error / Success
Always explain next steps.

### Confirmations & Destructive Actions
Undo-first; preview required.

### Permissions / Roles
Hide unavailable actions; explain why.

### Onboarding / Education
Progressive disclosure; skippable help.

---

## 7. Modal Patterns (Category B – Minimum 8)

Required:
1. Confirm / Cancel
2. Destructive (Undo-First)
3. Error Recovery
4. Permissions Request
5. Tool Connection / OAuth
6. Preview-Before-Publish
7. Unsaved Changes
8. Contextual Help / Glossary

Modal Rules:
- Clear title and body
- Primary action on right
- ESC closes unless destructive
- Keyboard trap required
- Mobile stacks actions vertically

---

## 8. Voice-Agent-Builder Patterns (Category C)

Included:
- Template Gallery
- Guided Wizard (progress + safe defaults)
- Simple → Advanced Toggle
- Inline Glossary
- Tool Picker with Risk Disclosure
- Conversation Flow (happy + fallback)
- Test Simulator (transcripts + debugging)
- Error Translation (plain language + fix)
- Publish Checklist (blocked items)
- Versioning / Undo / Restore
- Human Handoff
- PII & Safety Rails

---

## 9. AI Instructions & Global Rules Patterns (Category D)

### Global Rules Console
Shows behavior summary instead of raw rules.

### Agent-Specific Instructions
Inherit from global rules; overrides explained.

### Rule Builder (Gold Pattern)
Purpose: Translate human intent into enforceable logic.

**Anatomy**
1. Rule Name
2. Scope
3. Conditions (WHEN)
4. Outcome (THEN)
5. Exceptions
6. Priority
7. Simulator
8. Publish

**Example**
```yaml
rule_name: "Dr. Jane complex cases cap on Wednesdays"
scope:
  provider: "Dr. Jane"
when:
  weekday: "Wednesday"
  appointment_reason:
    any_of: ["Complex disease condition"]
then:
  limit:
    max_appointments_per_day: 3
exceptions:
  - if:
      patient_status: "urgent"
    then:
      allow: true
priority: 80
