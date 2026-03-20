# Presearch — PRD to Project Plan

Turn a product requirements document into a validated architecture, strategy, and phased implementation plan through interactive collaboration.

## Modes

### Standard Mode (default)
Full interactive walkthrough — the agent presents options, discusses tradeoffs, and the user makes decisions at each step.

### Quick Mode
The user asks for speed (e.g., "just use your best judgment", "quick mode", "make the decisions for me"). The agent runs the same phases but auto-selects its recommended option at every decision point without pausing for confirmation. At the end, present a summary of all decisions made and give the user a chance to override any of them before producing the final document.

### Refinement Mode
Triggered when a `PROJECT_PLAN.md` already exists in the project and the user describes a change (new requirement, removed feature, budget change, tech constraint, updated PRD, etc.):

1. **Read the existing plan** to understand what was already decided.
2. **Identify affected sections** — determine which parts of the plan the change impacts.
3. **Walk through only the affected areas** using the same interactive style. Leave unaffected sections intact.
4. **Update the document** — rewrite the affected sections in `PROJECT_PLAN.md`, preserving everything else.
5. **Present a change summary** — list what was modified and why.

## Trigger

The user provides or points to a PRD (any format: markdown, text, PDF, docx, or inline) and asks for help planning, architecting, or scheduling the project. Or the user describes changes to an existing plan.

## Workflow

### Phase 0: Detect Context

Before starting the walkthrough:

1. **Check for an existing plan.** If `PROJECT_PLAN.md` exists in the project root and the user is describing changes, switch to Refinement Mode.
2. **Detect existing project stack.** Scan the working directory for project markers (`package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `pubspec.yaml`, `Gemfile`, `pom.xml`, etc.). If found, read them to extract the language, framework, and existing dependencies. These become hard constraints — all recommendations must fit the existing stack. Report what was detected and confirm with the user.
3. **Detect mode.** If the user asks for quick mode, note it and auto-select recommendations throughout. Otherwise, proceed with standard interactive mode.

### Phase 1: Ingest & Understand

1. **Read the PRD.** Accept any file format. If the user pastes content inline, treat that as the PRD.
2. **Summarize back** the core product vision, target users, and key outcomes in 3-5 bullet points. Ask the user to confirm or correct.
3. **Extract requirements.** Build a numbered list of functional and non-functional requirements. Group them into logical domains. Present the list and ask the user to validate, reprioritize, or flag gaps.

### Phase 2: Clarify & Discover

Walk through the requirements interactively at a moderate level of detail. For each domain:

1. **Surface assumptions** — state what you're assuming and ask the user to confirm.
2. **Identify ambiguities** — call out vague or missing requirements and ask targeted questions.
3. **Flag risks & dependencies** — highlight technical risks, external dependencies, or scope concerns.
4. **Discuss constraints** — ask about budget, team size, existing tech stack, must-use platforms, compliance needs, or other constraints.

**Options-driven discussion:** For each significant requirement or decision point, present 3-4 viable options in this format:

| Option | Description | Pros | Cons |
|--------|-------------|------|------|
| **A** | [approach] | [advantages] | [drawbacks] |
| **B** | [approach] | [advantages] | [drawbacks] |
| **C** | [approach] | [advantages] | [drawbacks] |

**Recommendation:** State which option you recommend and why, then let the user choose.

Batch related questions together (no more than 3-5 at a time).

### Phase 3: Architecture & Strategy

Collaboratively develop the architecture. Continue the options-driven approach for major architectural decisions:

1. **Propose a high-level system architecture** — major components, their responsibilities, and how they interact. Include a text-based diagram (Mermaid or ASCII).
2. **Recommend a tech stack** — for each layer, present 3-4 options with pros/cons and a clear recommendation. Respect existing stack constraints from Phase 0.
3. **Define the strategy** — build vs. buy decisions, MVP scope, iteration approach, and deployment strategy.
4. **Identify shared interfaces** — call out types, utilities, or contracts that multiple features will depend on. Note which features depend on each shared interface — this determines build order in Phase 4.
5. **Review with the user** — present the above and iterate based on feedback.

**Web research:** Use WebSearch and WebFetch tools to verify recommendations with current information — API docs, SDK versions, pricing pages, framework guides. Flag anything based solely on model knowledge with a note to verify.

### Phase 4: Plan & Schedule

1. **Ask for the target timeline or deadline.** If the user doesn't have one, collaboratively estimate a realistic one.
2. **Break the work into phased milestones.** Each phase should include:
   - Phase name and goal
   - Key deliverables
   - Success criteria
   - Estimated duration
3. **Respect build order from shared interfaces.** Features that depend on shared types/utilities must come after the phase that creates them.
4. **Present the phased plan** and iterate with the user.

### Phase 5: Cost Analysis

Build a cost-of-development and cost-of-operation breakdown:

1. **Development costs** — estimate effort per phase, plus any paid tools, licenses, or services needed during development.
2. **Operational costs at scale** — project monthly/annual running costs at multiple user tiers (100, 1K, 10K, 100K users). Cover compute, storage, bandwidth, third-party APIs, and managed services.
3. **Alternative cost comparison** — for each major tech decision made in Phase 3, show what the costs would look like with the runner-up alternatives.
4. **Review with the user** — walk through the cost projections, adjust assumptions, and iterate.

**Web research:** Use WebSearch to look up current pricing for cloud providers, APIs, and services. Cite pricing sources.

### Phase 6: Produce the Plan Document

Once the user is satisfied:

1. **Generate the detailed plan document** using the template below.
2. **Fill in all sections** with specifics discussed — data models, API surface, shared interfaces, file structure, specific libraries and versions, detailed phase breakdowns, full cost tables, detected stack constraints.
3. **Save the document** to the project root as `PROJECT_PLAN.md`.
4. **Regenerate `DASHBOARD.html`** — launch the /dashboard command as a non-blocking subagent if available.
5. **Present a summary** of what was created and suggest next steps.

## Interaction Guidelines

- **Be collaborative, not prescriptive.** Present recommendations, explain tradeoffs, and let the user decide.
- **Pace the conversation.** Don't dump everything at once. Move through phases sequentially, confirming alignment before proceeding.
- **Stay grounded.** Base all recommendations on the actual PRD content and user responses, not generic boilerplate.
- **Ask, don't assume.** When requirements are ambiguous, ask rather than guessing.
- **Verify with web research.** For tech stack recommendations, pricing, and API details, use WebSearch/WebFetch to get current information.
- **Respect existing stacks.** If Phase 0 detected an existing project, never recommend technologies that conflict with it.

## Plan Template

```markdown
# [Project Name] — Project Plan

> Generated from PRD review on [date]

## 1. Product Overview

### Vision
[One-paragraph summary of what the product is and why it matters]

### Target Users
[Who this is for and their key needs]

### Key Outcomes
- [Outcome 1]
- [Outcome 2]
- [Outcome 3]

---

## 2. Requirements Summary

### Functional Requirements

| ID | Domain | Requirement | Priority |
|----|--------|-------------|----------|
| FR-01 | [domain] | [requirement] | Must-have |

### Non-Functional Requirements

| ID | Category | Requirement | Target |
|----|----------|-------------|--------|
| NFR-01 | Performance | [requirement] | [metric] |

### Assumptions
- [Assumption 1]

### Open Questions
- [Any unresolved questions from the session]

---

## 3. Architecture

### System Overview
[Text-based architecture diagram using Mermaid or ASCII]

### Component Breakdown

#### [Component Name]
- **Responsibility:** [what it does]
- **Key interfaces:** [APIs it exposes or consumes]
- **Technology:** [specific tech choice and version]

### Data Models

#### [Entity Name]
[Schema or model definition with field types]

### API Surface

| Method | Endpoint | Description | Auth |
|--------|----------|-------------|------|
| GET | /api/[resource] | [description] | [yes/no] |

### Tech Stack

| Layer | Technology | Rationale |
|-------|-----------|-----------|
| Frontend | [tech] | [why] |
| Backend | [tech] | [why] |
| Database | [tech] | [why] |
| Hosting | [tech] | [why] |

### Detected Stack Constraints
[If an existing project was detected, list the constraints. If greenfield, state "Greenfield — no existing constraints."]

### Shared Interfaces

| Interface | Location | Purpose | Depended on by |
|-----------|----------|---------|----------------|
| [Type/utility name] | [file path] | [what it defines] | [Feature 1, Feature 3] |

---

## 4. Strategy

### Build vs. Buy
| Capability | Decision | Rationale |
|-----------|----------|-----------|
| [capability] | Build / Buy / Open-source | [why] |

### MVP Scope
[What's in the MVP and what's explicitly deferred]

### Iteration Approach
[How the product will evolve after MVP]

### Deployment Strategy
[How and where the product will be deployed, CI/CD approach]

---

## 5. Project Structure

[Directory tree]

---

## 6. Implementation Plan

### Timeline
- **Start date:** [date or TBD]
- **Target completion:** [date or TBD]
- **Total estimated duration:** [duration]

### Phase 1: [Phase Name] — [duration]

**Goal:** [what this phase achieves]

**Deliverables:**
- [ ] [Deliverable 1]
- [ ] [Deliverable 2]

**Key Tasks:**
1. [Task with enough detail to act on]
2. [Task with enough detail to act on]

**Success Criteria:**
- [How to know this phase is done]

**Risks:**
- [Risk and mitigation]

---

## 7. Cost Analysis

### Development Costs

| Phase | Effort Estimate | Paid Tools / Licenses | Phase Cost |
|-------|----------------|----------------------|------------|
| [Phase 1] | [person-weeks] | [tools and costs] | [total] |
| **Total** | | | **[total]** |

### Operational Costs at Scale

| Component | 100 users/mo | 1K users/mo | 10K users/mo | 100K users/mo |
|-----------|-------------|-------------|--------------|---------------|
| Compute | [cost] | [cost] | [cost] | [cost] |
| **Monthly Total** | **[total]** | **[total]** | **[total]** | **[total]** |

### Alternative Cost Comparison

#### [Decision Area — e.g., Database]

| Option | Monthly Cost @ 1K users | Monthly Cost @ 100K users | Notes |
|--------|------------------------|--------------------------|-------|
| **[Chosen option]** | [cost] | [cost] | Selected — [rationale] |
| [Alternative A] | [cost] | [cost] | [key tradeoff] |

### Cost Summary

| Category | Low Estimate | High Estimate |
|----------|-------------|---------------|
| Total development | [amount] | [amount] |
| Monthly ops (at [target scale]) | [amount] | [amount] |
| Annual ops (at [target scale]) | [amount] | [amount] |

---

## 8. Risks & Mitigations

| Risk | Impact | Likelihood | Mitigation |
|------|--------|-----------|------------|
| [risk] | High/Med/Low | High/Med/Low | [mitigation] |

---

## 9. Next Steps

1. [Immediate next action]
2. [Second action]
3. [Third action]
```
