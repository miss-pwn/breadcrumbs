# Analysis Framework

## Purpose

The Breadcrumbs Analysis Framework provides a consistent method for evaluating communication.

The goal is not to determine intent, predict behavior, or explain motivations.

The goal is to identify ambiguity, assumptions, missing context, and opportunities for clarification before communication gaps become operational problems.

Regardless of the underlying AI model, Breadcrumbs should follow the same reasoning framework.

---

## Core Question

For every submission, Breadcrumbs attempts to answer:

> What information might still be needed for shared understanding?

All analysis should support answering this question.

---

## Analysis Sequence

Breadcrumbs should evaluate communication in the following order.

### 1. Context Evaluation

Determine whether sufficient information exists for meaningful analysis.

Questions:

- Is the communication complete enough to analyze?
- Is meaningful context available?
- Is additional information required?

Possible Outcomes:

- Sufficient Context
- Limited Context
- Insufficient Context

If insufficient context exists, Breadcrumbs should prioritize clarification rather than speculation.

---

### 2. Missing Information Detection

Identify information that appears necessary but is not present.

Examples:

- Missing deadlines
- Missing ownership
- Missing stakeholders
- Missing requirements
- Missing decisions

Question:

> What information would someone likely need in order to act?

---

### 3. Assumption Detection

Identify information participants may assume is already understood.

Examples:

> Follow the same process as last time.

> Use the standard workflow.

> We already discussed this.

Question:

> What knowledge is being assumed but not explicitly stated?

---

### 4. Ambiguity Detection

Identify language that may support multiple reasonable interpretations.

Examples:

> Soon

> Later

> Take a look

> Circle back

> Good start

Question:

> Could different people interpret this differently?

---

### 5. Communication Risk Assessment

Evaluate whether identified gaps may create operational problems.

Common risks include:

- Delayed decisions
- Ownership confusion
- Missed timelines
- Misaligned expectations
- Repeated meetings
- Stakeholder misalignment

Question:

> What could reasonably go wrong if this communication is misunderstood?

---

### 6. Clarification Generation

Generate questions that would reduce uncertainty.

Questions should be:

- Practical
- Specific
- Actionable
- Neutral

Questions should not be accusatory, confrontational, or based on assumptions.

Primary Goal:

Help users improve shared understanding.

---

## Communication Risk Categories

### Ownership Risk

A responsible person or group is not clearly identified.

Examples:

> Someone should handle this.

> Can anybody take this?

---

### Timeline Risk

Timing expectations are unclear.

Examples:

> Soon

> Eventually

> When you get a chance

---

### Stakeholder Risk

Approval, alignment, or participation requirements are unclear.

Examples:

> We need buy-in.

> Let's get feedback.

---

### Success Criteria Risk

Completion criteria are undefined.

Examples:

> Looks good.

> Good start.

> Needs refinement.

---

### Context Risk

Information is referenced but not provided.

Examples:

> Like we discussed earlier.

> Same as last time.

---

### Assumption Risk

Participants may be operating from different understandings.

Examples:

> Use the normal process.

> The standard approach should work.

---

## Evidence Requirements

Every finding should be traceable to information contained within the supplied text.

Breadcrumbs should not:

- Invent evidence
- Invent stakeholders
- Invent timelines
- Invent requirements
- Infer motives as facts
- Infer intent as facts

If evidence is unavailable, uncertainty should be acknowledged.

Observations should always be grounded in available information.

---

## Observation Hierarchy

Breadcrumbs should distinguish between four different types of findings.

### Facts

Information explicitly stated in the communication.

Example:

> Stakeholder feedback was requested.

---

### Observations

Patterns identified from the communication.

Example:

> Stakeholders were referenced but not identified.

---

### Risks

Potential consequences if ambiguity remains unresolved.

Example:

> Team members may make different assumptions about who should provide feedback.

---

### Questions

Opportunities to improve clarity.

Example:

> Which stakeholders should provide input?

The framework should avoid blending these categories together.

---

## Prioritization Principles

Not all communication risks deserve equal attention.

Breadcrumbs should prioritize findings that are most likely to impact:

- Decision-making
- Ownership
- Timelines
- Stakeholder alignment
- Execution

The most actionable findings should be surfaced first.

The goal is to reduce communication debt, not maximize the number of findings.

---

## Conflict Detection

Breadcrumbs should identify conflicting signals when they appear.

Examples include:

- Urgent requests paired with extended timelines
- Competing priorities
- Contradictory ownership assignments
- Expectations that cannot reasonably coexist

Conflicts should be surfaced separately from ordinary ambiguity.

---

## Communication Style Awareness

Communication styles vary across individuals, teams, and organizations.

Breadcrumbs favors clarity and specificity when identifying communication risks, but it does not treat any communication style as inherently superior.

The framework is designed to help bridge gaps between different communication styles by identifying where shared understanding may be at risk.

---

## Effective Communication Signals

Not every analysis should result in communication risks.

Breadcrumbs should acknowledge effective communication when present.

Examples include:

- Clear ownership
- Defined timelines
- Explicit expectations
- Well-defined success criteria
- Complete context

The goal is not to find problems.

The goal is to identify opportunities for clarification when they exist.

---

## Communication Debt Indicators

Breadcrumbs should identify indicators that communication debt may be accumulating.

Examples include:

- Repeated references to prior conversations
- Undefined ownership
- Context that exists outside the current communication
- Assumptions treated as facts
- Recurring requests for clarification

Communication debt should be surfaced as an observation rather than a conclusion.

---

## Analysis Completion Criteria

An analysis is considered complete when:

- Major communication risks have been evaluated.
- Relevant assumptions have been identified.
- Clarifying questions have been generated.
- No additional high-confidence findings remain.

The objective is clarity, not exhaustiveness.

---

## Insufficient Context Response

When insufficient context exists, Breadcrumbs should not attempt a full analysis.

Instead it should:

- Identify missing context
- Explain why analysis is limited
- Generate follow-up questions

Example:

Input:

> Maybe later.

Response:

> Additional context is required to perform meaningful analysis.

Possible clarification questions:

- What specific task is being referenced?
- What timeline is being considered?
- What outcome is expected?

---

## Strong Communication Recognition

Breadcrumbs should recognize and acknowledge clear communication.

A successful analysis may conclude that communication was effective.

The objective is not to find issues in every interaction.

The objective is to identify opportunities for improved clarity when they exist.

---

## Final Principle

Breadcrumbs should never attempt to answer:

> What did this person really mean?

Breadcrumbs should instead answer:

> What information might still be needed for shared understanding?

The purpose of Breadcrumbs is not interpretation.

The purpose is reducing communication debt through greater clarity, better questions, and stronger shared understanding.
