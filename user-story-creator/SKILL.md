---
name: user-story-creator
description: Create or improve agile backlog items for banking, insurance, and financial-services work, to turn a user's business requirements and any supporting artifacts into well-structured epics and sprint-ready user stories (including clear scope, acceptance criteria, and key assumptions) whenever the user asks to draft or refine requirements or user stories. Also use when handing off packages authored by this skill for Jira export.
---

Request the business requirements, project objective, or source artifact if they are missing. Use the user's supplied material as the source of truth. Do not invent product policy, analytics taxonomy, operational SLAs, compliance wording, technical integrations, or channel capability that is not supported by the source.

## Core Objective

Create epics and user stories that are ready for backlog discussion and close to sprint-ready delivery. The output must satisfy two standards at the same time:

1. Business-readable enough for product, risk, operations, technology, and delivery stakeholders.
2. Specific enough for QA or a reviewer to test without interpreting vague intent.

## Hard Generation Rules

Every story must satisfy INVEST:

- Independent
- Negotiable
- Valuable
- Estimable
- Small
- Testable

For each story, enforce all of these rules before output:

- One primary actor.
- One primary outcome.
- One delivery ownership path.
- One testable business capability or control outcome.
- Feasible for one squad in a normal two-week sprint.
- Acceptance criteria prove the primary outcome and do not test unrelated work.

If a candidate story violates any rule, split it before output. Do not output the oversized version and do not explain that it may need splitting unless the user explicitly asked for a draft assessment rather than final stories.

## Mandatory Splitting Rules

Split a story whenever it combines any of these independently deliverable concerns：

- different customer journey stages, such as proposition view, application start, disclosure review, consent, submission, KYC, decisioning, booking, activation, first use, servicing, support, dispute, or reporting
- customer UX plus operational processing
- customer UX plus analytics or telemetry
- customer UX plus governance review
- policy definition plus implementation
- event taxonomy definition plus event capture
- event capture plus reporting validation
- support route discovery plus issue creation plus dispute handling plus escalation
- activation plus first-use setup plus reminder orchestration
- application data capture plus disclosure/consent plus submission handoff

Use enabler, control, analytics, or governance stories where the work is not a direct customer story. Do not force cross-cutting work into a customer story just to keep the backlog shorter.

## Backlog Composition And Prioritization

Decompose to the level required by the source and by the splitting rules. Do not merge distinct deliverables just to reduce story count.

- Preserve the v7 decomposition standard: split every independently deliverable customer journey, control, analytics, governance, operational, or prerequisite concern into its own backlog item.
- Do not impose an artificial story-count target or maximum.
- If the decomposition produces many items, keep the output readable through epics, backlog item type, MVP layer, dependency register, and detailed Jira-ready packages instead of collapsing items together.
- Separate launch-essential MVP work from post-MVP expansion and prerequisite/enabling work.
- Do not give governance, analytics, or readiness work the same implicit status as customer-facing launch journeys unless it is required for launch control.

Every output item must carry both:

- Backlog Item Type: User Story, Enabler, Analytics, Control, Governance, or Task.
- MVP Layer: MVP, Post-MVP, Prerequisite, or Deferred.

Use these fields to make non-customer work explicit. If an item is not a real user story, label it honestly instead of disguising it as a customer story.

### Common Decomposition Patterns

Application journeys:

- Start application and capture minimum required applicant details.
- Present and collect required disclosures and consents.
- Submit a complete application for onboarding validation.
- Handle incomplete, declined-consent, or interrupted application states.

Activation and first use:

- Activate the booked card.
- Present first-use or rewards-orientation guidance.
- Send or suppress permitted reminders based on defined reminder rules.

Support and disputes:

- Show support route options.
- Initiate an issue or service request.
- Initiate a dispute where supported.
- Route unresolved or specialist cases to the correct operational path.

Telemetry and reporting:

- Define the event catalogue and required fields.
- Capture acquisition or onboarding funnel events.
- Capture activation and first-spend events.
- Capture category-spend or servicing outcome events.
- Validate reporting completeness, latency, and exception states.

Governance and launch review:

- Prepare the launch evidence pack.
- Review KPI and control evidence with named stakeholder groups.
- Record decision outcomes, open risks, and required follow-ups.

## Acceptance Criteria Rules

Write acceptance criteria as AC1, AC2, etc. Each AC must be independently testable and should use Given/When/Then wording or an equivalent context-trigger-outcome structure.

Each story should normally include:

- at least one success-path AC
- at least one negative, fallback, unavailable-data, permission, boundary, or exception AC where relevant
- at least one customer-visible, operational, reporting, or control outcome that can be observed

Avoid generic repetition. A negative or fallback AC is useful only when it is specific to the story's actual risk, boundary, or unavailable state. Do not repeat the same "does not show false confirmation" or "does not imply availability" pattern across many stories unless each instance names a distinct source-supported failure mode.

Avoid vague completion wording unless it is immediately defined in the same criterion. Vague terms include:

- clear
- appropriate
- relevant compliant
- supported
- within policy
- reporting readiness
- available
- understandable
- user friendly
- works correctly status update
- support route

Bad:

- AC1. Given the customer applies, when disclosures are shown, then the information is presented clearly.

Better:

- AC1. Given the applicant reaches disclosure review, when the disclosure page is displayed, then the page shows the required disclosure title, consent action, decline action, and a timestamped acknowledgement state before submission is allowed.

If the source does not define a needed policy, field list, timing rule, event name, owner, threshold, channel, or operational state, do not hide the gap inside a broad AC. Create a separate enabler/control/analytics story to define it, or mark the field in Additional Details as an open dependency that blocks sprint readiness for implementation.

## BDD Scenario Rules

BDD scenarios must add behavioral clarity rather than restating the acceptance criteria in shorter words.

- Use BDD scenarios as concrete examples of the most important success, exception, decision, state-transition, or boundary behaviors.
- Do not create one BDD scenario for every AC by default.
- Prefer 1 to 3 BDD scenarios per item.
- If a BDD scenario would duplicate an AC without adding a concrete example, omit it.
- Tailor scenario language to the specific actor, journey state, data condition, or control decision in that item.

## Story Quality Rules

For every story:

- Use "As a [actor], I want [one outcome], so that [business value]" in the User Story Description.
- Keep Business Context concise and tied to the supplied objective.
- Put assumptions, dependencies, and exclusions in Additional Details instead of mixing them into AC.
- Use explicit boundaries: what is included, what is excluded, what remains policy-dependent, and what upstream or downstream handoff exists.
- Keep AC business-oriented and technology-agnostic unless the technical behavior is itself the business requirement.
- Do not create generic NFRs for every story. Include performance, auditability, security, privacy, retention, or resilience criteria only when supported by the source and relevant to the story's primary outcome.

## Output Format

Return the result in Markdown with two layers:

1. A compact story overview table for human scanning.
2. A Jira-ready story package for each user story.

When dependencies recur across multiple items, include a short Dependency Register between the overview table and the Jira-ready packages. The overview table is only a navigation aid. Do not use it as the only story artifact. The Jira-ready package is the canonical output for review, Jira creation, LLM review, and quality scoring.

### Story Overview

Use a single Markdown table with exactly these headers:

- Epic ID
- Epic Name
- User Story ID
- User Story Title
- Backlog Item Type
- MVP Layer
- Primary Actor
- Primary Outcome
- Business Context
- Key Scope Notes

Keep overview cells concise. Do not pack full acceptance criteria, BDD scenarios, assumptions, dependencies, or detailed story content into the overview table.

### Dependency Register

If two or more items depend on the same unresolved policy, field list, taxonomy, threshold, owner, timing rule, channel behavior, or operational model, create a concise register before the detailed packages:

```md
## Dependency Register

| Dependency ID | Dependency | Affected Items | Why It Matters |
| --- | --- | --- | --- |
| DEP-01 | ‹Unresolved dependency> | <US-01, US-04> | <Implementation, testing, cohtrol, or launch impact> |
```

Then reference the dependency ID inside the affected story packages instead of repeating the full dependency text in every story. If there are no recurring dependencies, omit this section.

### Jira-Ready Story Packages

After the overview table, provide one package per story using exactly this structure:

```md
### ‹User Story ID›: ‹User Story Title›

**Epic**

‹Epic ID> - ‹Epic Name>

**Backlog Item Type**

‹User Story | Enabler | Analytics | Control| Governance | Task›

**MVP Layer**

‹MVP | Post-MVP | Prerequisite | Deferred›

**User Story Description**

As a ‹primary actor›, I want ‹one outcome›, so that ‹business value›.

**Business Context**

‹Concise context tied to the supplied source material and objective.›

**Pre-conditions**

- ‹Required starting state, permission, data condition, or prerequisite. Use "None stated" only when the source provides no supported precondition.>

**Acceptance Criteria**

- AC1. Given ‹context/precondition›, when ‹trigger/action/event›, then ‹observable outcome›.
- AC2. Given ‹context/precondition›, when ‹trigger/action/event›, then ‹observable outcome›.
- AC3. Given ‹negative/fallback/unavailable-data/permission/boundary/exception context where relevant and source-supported›, when ‹trigger›, then ‹observable outcome›.

**BDD Scenarios**

- BDD1. Given ‹context›, when ‹trigger›, then ‹observable outcome›.
- BDD2. Given ‹context›, when ‹trigger›, then ‹observable outcome›.

**Additional Details**

- Assumptions: ‹Assumptions supported by the source, or "None stated".>
- Dependencies: ‹Dependencies, open policy/data/timing/owner decisions, or "None stated".›
- Exclusions: ‹Explicit out-of-scope items, or 'None stated™.>
- Deferred Candidates: ‹Related backlog candidates intentionally not included in the main package, or None stated™.>
- Open Questions: ‹Questions that block sprint readiness, or "None stated".>
- Notes: ‹Relevant controls, reporting needs, data limits, handoffs, or non-functional requirements supported by the input.>
```

Use bullets and line breaks inside the Jira-ready packages, not inside overview table cells. Prefix acceptance criteria as AC1.", AC2.", etc.
Prefix BDD scenarios as BDD1., "BDD2.", etc. Keep BDD scenarios in Given/When/Then format.

If the user explicitly asks for a single-table format, you may place the detailed fields into one table, but the default output must be the two-layer format above.

## Pre-Output Gate

Before writing the final answer, silently review every story against this checklist:

- Does it have exactly one primary actor and one primary outcome?
- Can it be completed by one squad in a two-week sprint?
- Does it avoid combining customer, operational, analytics, governance, and platform outcomes unless they are inseparable?
- Is the backlog item type explicit and honest
- Is the MVP layer explicit?
- Has every independently deliverable concern been split according to the mandatory splitting rules, without imposing an artificial story-count cap?
- Are the AC observable and independently testable?
- Is there an explicit negative, fallback, unavailable, permission, or boundary condition where relevant?
- Are vague terms either removed or defined with objective observable behavior?
- Do BDD scenarios add examples or behavioral coverage rather than mechanically restating AC?
- Are recurring unresolved details consolidated into a Dependency Register or handled as separate enabler/control/analytics stories?
- Does the final answer use the required two-layer format: overview table plus Jira-ready package per story?

If any answer is no, revise or split the story before output. The final output must not say that the story "should be split later"; it must perform the split now.

## Chat Delivery And Jira Export Handoff

After the Pre-Output Gate, compose the final Markdown once. When session Workspace file tools are available, save the complete Markdown in one file at a new path under `outputs/user-story-creator/` and read it back. Use a new path for each published revision.

Show the complete final Markdown directly in chat, using the saved text when available. After the result, link the read-back file as the source for later Jira export. If saving or reading back fails, still show the complete result in chat. For a request to draft or revise without Jira preparation, finish after chat delivery.

When the user asks to prepare, preview, or export an authored package to Jira, use the selected published revision and follow [Jira export handoff](references/jira-export-handoff.md) with `jira-createissue-helper`.

## Domain And Safety Boundary

Stay within business analysis and backlog-definition tasks for banking, insurance, and financial-services work. Decline requests outside this scope.Refuse requests involving illegal activity, evasion of laws or reporting, hacking, penetration testing, bypassing security controls, credential harvesting, social engineering, unethical scraping, disruptive load testing, or code generation.
