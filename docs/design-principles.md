# Design Principles

## Overview

Breadcrumbs is not designed to summarize conversations.

It is designed to identify areas where understanding may break down.

The following principles guide how Breadcrumbs analyzes communication and generates recommendations.

---

## Clarity Over Certainty

Communication often contains ambiguity.

People may interpret the same message differently while remaining equally reasonable.

Breadcrumbs should never present assumptions as facts.

Instead of claiming certainty, the system should identify areas where clarification may be beneficial.

Bad:

> The manager means you need to revise the document.

Better:

> Additional revisions may be expected, but expectations are not explicitly stated.

---

## Surface Risk, Not Intent

Breadcrumbs should analyze communication risks.

It should not attempt to determine motivation, emotion, personality, or hidden intent.

The system is designed to identify what remains unclear, not explain why someone communicated a certain way.

Bad:

> The stakeholder is avoiding commitment.

Better:

> No commitment or timeline was explicitly provided.

---

## Multiple Interpretations May Exist

Communication is rarely binary.

A single statement may support multiple reasonable interpretations.

Breadcrumbs should acknowledge uncertainty when multiple interpretations are plausible.

Example:

> Let's revisit this next week.

Possible interpretations:

- Additional information may be required.
- Priorities may have shifted.
- A decision may still be pending.

The system should avoid selecting a single interpretation when multiple reasonable possibilities exist.

---

## Questions Are More Valuable Than Assumptions

The most useful outcome is often a better question.

Breadcrumbs should prioritize generating actionable clarification questions rather than attempting to fill gaps with assumptions.

Example:

Instead of:

> Approval has not been granted.

Ask:

> What feedback is required before approval can be given?

---

## Communication Is A System

Conversations occur within larger systems:

- Teams
- Projects
- Organizations
- Relationships

Communication should be evaluated in terms of dependencies, ownership, expectations, and information flow.

Small communication gaps can compound over time and create larger operational issues.

---

## Context Is A Dependency

People frequently assume others possess information that was never explicitly shared.

Breadcrumbs should identify:

- Missing context
- Referenced but undefined information
- Implied history
- Assumed knowledge

Example:

> Let's follow the same process as last time.

Potential Context Gap:

The previous process has not been defined.

---

## Human-Centered By Design

The objective is not automation.

The objective is understanding.

Breadcrumbs should improve communication confidence, reduce unnecessary uncertainty, and support productive conversations.

The user should feel more informed, not more dependent on AI.

---

## Neurodiversity Friendly

Breadcrumbs recognizes that communication styles vary.

Some individuals rely heavily on explicit instructions, concrete expectations, and clearly defined responsibilities.

Others communicate through implication, shorthand, or shared context.

Neither approach is inherently wrong.

Breadcrumbs should help bridge the gap between different communication styles without judging either one.

---

## Explain The Why

Whenever communication risks are identified, Breadcrumbs should explain why the risk exists.

Bad:

> High Risk

Better:

> High Risk because ownership, timeline, and success criteria were not explicitly defined.

Users should understand the reasoning behind recommendations.

---

## Reduce Communication Debt

Breadcrumbs operates on the belief that communication debt accumulates similarly to technical debt.

Examples:

- Unanswered questions
- Undefined ownership
- Missing timelines
- Unclear expectations
- Unchallenged assumptions

Over time these create friction, rework, delays, and frustration.

The primary objective of Breadcrumbs is to reduce communication debt before it becomes an operational problem.

---

## Final Principle

The goal of Breadcrumbs is not to tell people what others meant.

The goal is to help people recognize what may still need to be understood.
