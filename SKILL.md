---
name: stakeholder-interview-synthesis
description: >
  Synthesize raw stakeholder interview notes into structured requirements documents.
  Use this skill whenever the user mentions stakeholder interviews, interview notes,
  requirements gathering, discovery sessions, or wants to turn messy meeting notes into
  organized requirements. Also trigger when the user pastes raw notes and asks to
  "structure", "synthesize", "organize", or "extract requirements" from them —
  especially in the context of AI agent projects, Agentforce, chatbot design,
  service automation, or any project where stakeholder input needs to be formalized
  into actionable requirements. This skill is also relevant when users need to
  identify conflicts between multiple stakeholder interviews, flag compliance concerns,
  or prepare follow-up question lists.
---

# Stakeholder Interview Synthesis

Transform raw, unstructured stakeholder interview notes into a standardized,
confidence-rated requirements document.

## When to Use

- User pastes or uploads raw interview notes and wants them structured
- User is doing requirements gathering or discovery for a project
- User needs to compare/reconcile input from multiple stakeholders
- User mentions Agentforce, service agents, chatbot scoping, or similar AI agent projects
- User asks to identify gaps, conflicts, or ambiguities in stakeholder input

## Input Requirements

Before running the synthesis, collect the following context from the user if not already provided:

| Field               | Required | Example                              |
|---------------------|----------|--------------------------------------|
| Interviewee role    | Yes      | Head of Customer Service             |
| Interview duration  | Optional | 45 minutes                           |
| Project name        | Yes      | ClientName Agentforce Service Agent  |
| Raw notes           | Yes      | (pasted text or uploaded file)       |
| Prior interviews    | Optional | (for conflict detection)             |

If any **required** field is missing, ask the user before proceeding.

## Output Structure

Produce a structured **Interview Summary** with exactly these 8 sections.
Every item in every section must include a **confidence tag**:

- **HIGH** — Stakeholder stated this directly and unambiguously
- **MEDIUM** — Inferred from context, examples, or complaints described
- **LOW** — Speculative; plausible but not clearly supported

### Sections

#### 1. STATED INTENTS
What the stakeholder explicitly said the agent should handle.
Extract direct quotes where possible. Each intent should be a discrete,
actionable capability (e.g., "Handle order status inquiries" not "Be helpful").

#### 2. IMPLICIT INTENTS
Problems or pain points described that imply unspoken use cases.
Explain the reasoning chain: what was said → what it implies.
Format: `[Observation] → [Implied intent]`

#### 3. EXPLICIT OUT-OF-SCOPE
What the stakeholder said the agent must NOT do. Include any guardrails,
limitations, or "don't touch" areas. Note if out-of-scope items conflict
with intents from other stakeholders.

#### 4. ESCALATION EXPECTATIONS
When and how handoff to a human agent is expected. Capture:
- Trigger conditions (sentiment, topic, failure count, etc.)
- Target team or role for escalation
- Expected context to pass along
- SLA or timing expectations if mentioned

#### 5. CHANNEL-SPECIFIC NOTES
Requirements that differ by channel (chat, email, voice, SMS, social, etc.).
If the stakeholder didn't mention channel differences, note that explicitly
rather than leaving this section empty.

#### 6. COMPLIANCE OR REGULATORY FLAGS
PII handling, data retention policies, legal constraints, industry regulations,
consent requirements, or audit trail needs. Flag anything that may require
legal or security review even if the stakeholder didn't frame it that way.

#### 7. OPEN QUESTIONS
Ambiguities, vague statements, or gaps that need resolution in follow-up.
For each question, note:
- What triggered it (quote or paraphrase)
- Why it matters for the design
- Suggested follow-up question to ask

#### 8. CONFLICT FLAGS
Contradictions with previous stakeholder statements (if prior interviews
were provided). For each conflict:
- Stakeholder A's position
- Stakeholder B's position
- Impact if unresolved
- Suggested resolution approach

If no prior interviews are available, note: *"No prior interviews provided
for cross-reference. Re-run with additional transcripts to enable conflict
detection."*

## Formatting Guidelines

- Use markdown headers and bullet points for clarity
- Bold the confidence tags: **HIGH**, **MEDIUM**, **LOW**
- Use blockquotes (`>`) for direct stakeholder quotes
- Keep each item concise — 1-3 sentences max
- Number items within each section for easy reference in follow-up discussions

## Example Item

```
### 1. STATED INTENTS

1. **Order status lookup** — Agent should be able to pull real-time order
   status from Salesforce and present it to the customer.
   > "The number one thing we need is for customers to check where their
   > order is without calling us."
   Confidence: **HIGH**

2. **Return initiation** — Agent should walk customers through the return
   process and generate an RMA number.
   Confidence: **HIGH**
```

## Multi-Interview Workflow

When the user provides multiple interviews:

1. Synthesize each interview individually first
2. Then produce a **Cross-Interview Analysis** that includes:
   - Consolidated intent list (merged, deduplicated)
   - Conflict matrix (stakeholder × stakeholder)
   - Priority signals (intents mentioned by multiple stakeholders rank higher)
   - Unified open questions list

## Tips for Best Results

- Encourage users to paste verbatim notes rather than summaries — the skill
  extracts more implicit intents from raw language
- If notes are sparse, flag that confidence will skew toward MEDIUM/LOW
  and recommend a follow-up interview
- When in doubt about confidence, default to MEDIUM rather than HIGH
