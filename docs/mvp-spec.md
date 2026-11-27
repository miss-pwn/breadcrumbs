# MVP Specification

## Overview

Breadcrumbs is a communication risk analysis tool that helps users identify ambiguity, assumptions, missing information, and clarification opportunities before misunderstandings become operational problems.

Most AI tools focus on documenting conversations.

Breadcrumbs focuses on identifying what may still be unclear.

The goal is not to determine intent.

The goal is to help users leave conversations with more clarity than confusion.

---

## MVP Goal

Given a block of text, Breadcrumbs should help users answer a simple question:

> What may still need clarification?

If a user leaves with better questions than they started with, the MVP is successful.

---

## User Input

Version 1 accepts plain text input only.

Examples include:

- Meeting notes
- Email excerpts
- Chat conversations
- Project updates
- Personal notes

No integrations, uploads, recordings, or external data sources are included in the MVP.

---

## Breadcrumbs Analysis

The MVP focuses on identifying:

### Areas of Uncertainty

What remains unclear?

### Missing Information

What information appears necessary but was not provided?

### Potential Assumptions

What knowledge or context may be assumed?

### Communication Risks

Could ambiguity create confusion, delays, or misalignment?

### Clarifying Questions

What questions might help reduce uncertainty?

---

## Example

### Input

> This looks like a strong start.
>
> Let's review again after stakeholder feedback.

### Output

#### Areas of Uncertainty

- Stakeholders are not identified. *(High Confidence)*
- The expected timeline for review is unclear. *(High Confidence)*

#### Missing Information

- Which stakeholders are expected to provide feedback?
- What criteria must be satisfied before another review?

#### Potential Assumptions

- Everyone understands who the relevant stakeholders are.
- Expectations for approval are already known.

#### Communication Risks

- Different participants may have different interpretations of what is required next.
- Follow-up timing may be interpreted inconsistently.

#### Clarifying Questions

- Which stakeholders should provide input?
- What feedback is required before moving forward?
- When should the next review occur?

---

## Analysis Engine

Version 1 uses a Large Language Model (LLM) to perform communication analysis.

The Breadcrumbs framework is considered the product.

The underlying AI model is considered a replaceable component.

Initial development should prioritize locally hosted or low-cost models to support experimentation and learning.

Example platforms may include:

- Ollama
- Llama
- Mistral
- Gemma

Future implementations may support:

- Azure OpenAI
- OpenAI
- Anthropic
- Enterprise-hosted AI platforms

Model selection is secondary to validating the Breadcrumbs communication-risk framework.

---

## Architecture Principles

The Breadcrumbs framework should remain independent of any specific AI provider.

Prompts, analysis logic, and model configuration should remain separate to support:

- Model portability
- Future enterprise deployment
- Easier testing and experimentation
- Reduced vendor lock-in

The communication analysis framework should remain consistent regardless of the underlying model.

---

## Output Requirements

Outputs should prioritize clarity over completeness.

Each analysis category should contain between 1 and 5 findings.

Responses should remain concise and actionable.

The goal is not to identify every possible communication risk.

The goal is to identify the most relevant communication risks.

If no significant communication risks are identified, Breadcrumbs should acknowledge effective communication rather than invent concerns.

---

## Evidence-Based Analysis

All observations must be grounded in the provided text.

Breadcrumbs should not:

- Invent stakeholders
- Invent timelines
- Invent requirements
- Invent ownership
- Infer motives or intent

If evidence does not exist within the provided text, the system should acknowledge uncertainty rather than speculate.

Bad:

> Leadership likely expects delivery by Friday.

Better:

> No delivery timeline was explicitly stated.

---

## Confidence Handling

Communication analysis contains uncertainty.

When appropriate, Breadcrumbs should communicate confidence levels.

Example:

**High Confidence**

> No owner was identified in the text.

**Low Confidence**

> Stakeholder expectations may not be fully defined.

Confidence should reflect the quality of available evidence rather than the certainty of the model.

---

## Response Style

Responses should be:

- Direct
- Neutral
- Practical
- Evidence-based
- Non-judgmental

Avoid:

- Corporate buzzwords
- Psychological assumptions
- Excessive verbosity
- Generic AI language
- Definitive statements without evidence

The ideal response should feel like a thoughtful reviewer highlighting risks rather than an authority figure declaring conclusions.

---

## Insufficient Context Handling

Some inputs may not contain enough information for meaningful analysis.

Examples:

> Maybe later.

> We'll discuss this.

In these situations Breadcrumbs should identify that additional context is required.

It should not generate speculative analysis to fill information gaps.

When appropriate, Breadcrumbs should return:

- Limited findings
- Areas requiring additional context
- Clarifying questions

---

## Validation Scenarios

Version 1 should successfully handle:

### Ambiguous Communication

Should identify communication risks and generate clarification questions.

### Clear Communication

Should acknowledge effective communication and avoid generating unnecessary concerns.

### Insufficient Context

Should request additional context rather than speculate.

### Model Portability

The communication framework should continue operating if the underlying model changes.

---

## Security & Limitations

Version 1 is intended for learning, experimentation, and framework validation.

Users should avoid submitting:

- Personal identifiable information
- Customer information
- Credentials
- Intellectual property
- Regulated data
- Sensitive business information

Breadcrumbs analyzes communication patterns.

It does not determine intent, establish truth, or identify the "correct" interpretation of a conversation.

Outputs should be treated as discussion aids rather than factual conclusions.

Human judgment should always take precedence over system output.

---

## Non-Goals

Version 1 is intentionally limited.

Breadcrumbs is not:

- A note-taking application
- A meeting transcription tool
- A task management platform
- A productivity tracker
- A communication coach
- A decision-making system

Its purpose is communication risk analysis and clarification support.

---

## Success Criteria

Breadcrumbs is successful when users finish an analysis with:

- Greater clarity
- Better questions
- Reduced ambiguity
- Increased confidence in next steps

The objective is not prediction.

The objective is not certainty.

The objective is helping people identify what may still need clarification.
