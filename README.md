# Patient Feedback Analysis Agent

An autonomous AI agent built in **UiPath Studio** that analyzes short patient
feedback comments collected after clinic visits -- going beyond simple
sentiment scoring to reason about *why* a patient feels the way they do,
and classify the feedback accordingly.

Built as part of a UiPath assessment (Question 2: design an agent that
understands intent, not just polarity).

## Why an agent, not a plain sentiment classifier

Simple sentiment analysis tells you a comment is "negative." It doesn't
tell you *why* -- and for a clinic trying to act on feedback, the "why"
(long wait time? billing confusion? a rushed doctor?) is the actionable
part.

This agent was built as an **Autonomous Agent** in UiPath (not
conversational) so it can independently reason through a comment and
produce a structured, explainable classification without needing
real-time back-and-forth with a user.

## What the agent does

1. Interprets the raw patient feedback text
2. Determines sentiment on a 6-tier scale: Very Positive, Positive, Mixed,
   Neutral, Negative, Very Negative
3. Identifies the area of concern implied in the feedback (e.g. wait
   time, staff behavior, billing, clinical care quality, communication,
   facilities, overall experience)
4. Combines sentiment + context into a final classification
5. Provides a short explanation for its reasoning

## Prompt design

**System prompt:**
> You are an AI agent that analyzes short patient feedback comments
> collected after clinic visits. Your role is to understand the meaning
> and intent behind each comment, not just whether it is positive or
> negative. You must reason about both sentiment and the area of concern
> before making a final classification.

**User prompt (templated):**
> Analyze the following patient feedback: `{{input}}`
>
> a. Identify the sentiment (Very Positive, Positive, Mixed, Neutral,
> Negative, Very Negative).
> b. Identify the main context or area of concern.
> c. Combine sentiment and context into a final classification.
> d. Briefly explain your reasoning.

The output is returned in a structured format: `Original Feedback`,
`Sentiment`, `Context`, `Final Classification`, `Reasoning`.

## Example run

**Input:**
> "The doctor was kind, but I waited over an hour and felt rushed"

**Output:**
- **Sentiment:** Mixed
- **Context:** Wait time, Clinical care quality
- **Final Classification:** Mixed sentiment with concerns about wait time
  and rushed clinical care
- **Reasoning:** The feedback mentions positive sentiment toward the
  doctor's kindness but expresses dissatisfaction with the long wait
  time and feeling rushed during the consultation.

## Sample classification logic

| Sentiment | Context       | Final Classification              |
|-----------|---------------|------------------------------------|
| Mixed     | Wait Time     | Operational Improvement Needed     |
| Negative  | Billing       | Administrative Issue               |
| Positive  | Clinical Care | Positive Clinical Experience       |

## Build process

1. Opened UiPath Studio → **Create New → Agent**
2. Named the agent `Patient_Feedback_Analysis`
3. Configured it as an **Autonomous Agent** (not conversational)
4. Wrote the system and user prompts above, working through the
   classification taxonomy needed for the task
5. Configured inputs via the Data Manager (string input, `content`
   output) after debugging an initial input-handling error
6. Ran the agent in Debug mode and verified output against a sample
   input, using UiPath's **Execution Trail / Evaluation Trail** to
   confirm the reasoning and output structure

## Screenshots

See [`screenshots/`](./screenshots) for the full walkthrough: agent
setup and prompt configuration, the debug run, and the evaluation trail
showing input → output.

## What this demonstrates

Agent-based (not just prompt-based) reasoning, structured prompt design
for a multi-step classification task, and validating an AI agent's
output against expected behavior -- applied to a real, if small-scale,
healthcare feedback use case.
