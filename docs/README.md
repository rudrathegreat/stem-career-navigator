# STEM Career Navigator — Build Pack

This folder contains the product and implementation specification for an MVP that helps students, teachers, and career practitioners understand the differences between STEM careers.

The proposed product is not primarily a chatbot. It is a visual, agent-powered decision-support tool built around:

1. a guided text and scenario-based intake;
2. an evidence-backed **Career DNA** profile;
3. a small set of career hypotheses;
4. visual pathway flow diagrams; and
5. lightweight career-validation activities.

## Documents

- [`overview.md`](overview.md) — product concept, users, value proposition, scope, and design principles.
- [`requirements.md`](requirements.md) — functional, technical, data, safety, and acceptance requirements.
- [`ux-flows.md`](ux-flows.md) — screens, user journeys, interaction patterns, and states.
- [`agent-and-data-design.md`](agent-and-data-design.md) — agent responsibilities, structured outputs, data models, and suggested prompts.

## Recommended implementation order

1. Build the guided intake.
2. Implement structured Career DNA extraction.
3. Display editable evidence cards.
4. Rank and explain career hypotheses.
5. Render pathway diagrams.
6. Add practitioner summaries.
7. Add lightweight career-validation scenarios.

The MVP should use a small, curated set of STEM careers rather than attempting to cover every occupation immediately.
