# Product and Technical Requirements

## 1. Scope

This document defines the MVP requirements for STEM Career Navigator.

The application should be implemented as a responsive web application with a visual, guided workflow. An AI model may be used for interpretation, follow-up-question generation, explanation, and summarisation, but deterministic application logic should manage state, validation, permissions, and rendering.

---

## 2. User roles

### Student

Can:

- complete an exploration session;
- provide text and structured responses;
- review and correct inferred Career DNA evidence;
- view career hypotheses;
- compare careers;
- view pathway diagrams;
- complete validation activities;
- save or export a session summary.

### Career practitioner

Can:

- start or facilitate a student session;
- review student responses;
- review and edit agent-generated interpretations;
- add notes;
- hide inappropriate or irrelevant career hypotheses;
- generate practitioner-facing summaries;
- revisit previous sessions where permitted.

### Teacher

For the MVP, the teacher may use the same permissions as a practitioner. A separate teacher role is optional.

### Administrator

Can:

- manage the curated career dataset;
- manage scenario cards;
- manage pathway content;
- inspect application errors;
- review model-output quality;
- configure prompts and model settings.

---

## 3. Functional requirements

## FR-1: Session creation

The system must allow a user to create a new exploration session.

A session must contain:

- session identifier;
- creation timestamp;
- user role;
- student display name or pseudonym;
- year level or approximate age band;
- current interests;
- current stage of exploration;
- consent and privacy state;
- intake responses;
- generated outputs; and
- revision history.

### Acceptance criteria

- A user can start a session without entering unnecessary personal information.
- A pseudonymous session is supported.
- The application saves progress between steps.
- A practitioner can restart or duplicate a session without overwriting the original.

---

## FR-2: Guided intake form

The application must provide a structured intake consisting of approximately five to eight core questions.

Question types should include:

- short text;
- long text;
- single-select cards;
- multi-select cards;
- ranked choices;
- scenario choices; and
- optional “not sure” responses.

Recommended questions include:

1. Describe something you enjoyed building, investigating, analysing, or explaining.
2. Which part of that activity did you enjoy most?
3. Which kinds of problems sound most interesting?
4. Which types of tasks do you usually dislike?
5. What would you like your work to produce?
6. Which work environments sound appealing?
7. What career or subject ideas have you already considered?
8. What constraints matter, such as education length, location, or preferred training route?

### Acceptance criteria

- The user can skip non-essential questions.
- The form uses examples and plain-language helper text.
- The user is not required to understand occupational terminology.
- Responses are stored in structured form.
- The form is usable on mobile and desktop.

---

## FR-3: Targeted follow-up questions

After the core intake, the agent may generate up to three targeted follow-up questions.

Follow-up questions must:

- resolve ambiguity;
- investigate contradictory evidence;
- distinguish between closely related career directions; or
- identify missing information that materially affects recommendations.

The system must not generate follow-up questions merely to make the conversation longer.

### Acceptance criteria

- Each follow-up contains a machine-readable reason code.
- No more than three follow-ups appear in one MVP session.
- The user can skip a follow-up.
- The practitioner can view why the follow-up was asked.
- The agent must not ask for protected or unnecessary sensitive information.

---

## FR-4: Career DNA generation

The system must transform intake and follow-up responses into a structured Career DNA profile.

Each Career DNA dimension must include:

- dimension identifier;
- user-facing label;
- inferred tendency;
- supporting evidence;
- contradicting evidence, where present;
- confidence level;
- source response identifiers; and
- plain-language explanation.

Recommended initial dimensions:

- theory versus application;
- discovery versus delivery;
- software and data;
- hardware and physical systems;
- laboratory work;
- field work;
- structured versus open-ended work;
- independent versus collaborative work;
- technical versus people-facing work;
- design and creation;
- analysis and pattern recognition;
- communication and explanation;
- troubleshooting and optimisation;
- preferred work outputs;
- education-pathway tolerance.

### Acceptance criteria

- Every displayed inference includes at least one source response.
- The system distinguishes “no evidence” from “low preference.”
- Confidence is displayed as low, moderate, or high rather than false precision.
- The profile is editable.
- Edits are recorded separately from the original model inference.

---

## FR-5: Evidence cards

Career DNA must be displayed through editable evidence cards.

Each card should show:

- the inferred characteristic;
- evidence used;
- confidence;
- optional contradictory evidence;
- controls for “accurate,” “not quite,” and “need more evidence”; and
- an optional correction field.

### Acceptance criteria

- A student or practitioner can reject an inference.
- Rejected evidence is not silently deleted.
- The revised profile clearly distinguishes user-confirmed information from model-inferred information.
- Career hypotheses can be regenerated after corrections.

---

## FR-6: Career hypothesis generation

The system must generate three to five career hypotheses from the Career DNA profile and curated career dataset.

Each hypothesis must include:

- career identifier;
- career title;
- career family;
- status such as “strong hypothesis” or “also investigate”;
- reasons it appeared;
- supporting Career DNA dimensions;
- important mismatch or uncertainty;
- adjacent careers;
- representative work activities;
- typical outputs;
- typical work environments;
- pathway availability; and
- suggested next investigation.

### Acceptance criteria

- The model may not introduce a career that is absent from the curated dataset unless explicitly marked as an unverified suggestion.
- Each hypothesis includes a clear explanation.
- The system avoids unsupported numeric match percentages.
- The user can remove a hypothesis.
- The user can ask for an alternative direction.
- The same profile should produce reasonably stable results unless data or prompts change.

---

## FR-7: Career comparison

The system must allow users to compare two to four careers.

Comparison dimensions should include:

- main purpose;
- typical daily activities;
- primary work outputs;
- software and coding;
- mathematics;
- laboratory work;
- field work;
- design work;
- research work;
- communication;
- typical work environment;
- education and training;
- common entry roles;
- adjacent careers;
- major trade-offs; and
- why someone may prefer one career over another.

### Acceptance criteria

- Comparison data is drawn from the curated dataset.
- Agent-generated comparison text must not contradict curated fields.
- Differences are highlighted visually.
- Unknown or variable information is labelled rather than guessed.
- The comparison remains understandable without opening a chat panel.

---

## FR-8: Pathway flow diagram

Each curated career must have at least one visual pathway.

A pathway is a directed graph containing:

- exploration steps;
- school subjects or capabilities;
- education and training routes;
- projects, portfolios, placements, or work experience;
- entry roles;
- later or adjacent roles; and
- optional alternative routes.

### Acceptance criteria

- The diagram supports branches.
- Pathways include a disclaimer that routes vary.
- Missing one subject must not be shown as an irreversible failure.
- The user can click a node for more detail.
- The diagram must be keyboard accessible.
- The diagram must render on mobile without requiring horizontal page scrolling.

---

## FR-9: Lightweight validation activities

The MVP should support a small library of scenario cards.

Each activity must include:

- activity title;
- relevant career or career family;
- estimated completion time;
- scenario description;
- user task;
- optional supporting data;
- reflection questions;
- targeted Career DNA dimensions; and
- practitioner guidance.

### Acceptance criteria

- Activities take approximately five to fifteen minutes.
- The activity outcome does not produce a pass or fail career decision.
- Student reflection is recorded as evidence.
- The user can decline an activity.
- The system explains that the activity is representative, not an authentic full job simulation.

---

## FR-10: Practitioner summary

The system must generate a practitioner-facing session summary.

The summary should include:

- student's stated interests;
- important Career DNA evidence;
- confirmed and disputed inferences;
- leading career hypotheses;
- important distinctions discussed;
- unresolved questions;
- pathway considerations;
- recommended next actions; and
- source and generation timestamp.

### Acceptance criteria

- The practitioner can edit the summary before export.
- The summary avoids diagnostic or deterministic language.
- The student-facing and practitioner-facing summaries are distinct.
- Export to Markdown and printable HTML is supported.
- PDF export is optional for the MVP.

---

## FR-11: Optional agent assistant panel

The application may include a secondary assistant panel.

The panel may support:

- explaining a career term;
- explaining why a hypothesis appeared;
- comparing selected careers;
- generating practitioner questions;
- clarifying pathway nodes; and
- summarising the current session.

The assistant panel must not be the primary navigation mechanism.

---

## 4. Data requirements

## DR-1: Curated career records

Each career record should contain:

- unique identifier;
- title;
- alternative titles;
- career family;
- concise description;
- primary purpose;
- representative tasks;
- work outputs;
- work environments;
- skill and preference profile;
- education and training pathways;
- entry roles;
- adjacent careers;
- common misconceptions;
- variability notes;
- source references;
- jurisdiction;
- source review date; and
- content-review status.

## DR-2: Source traceability

Occupation and pathway content must be traceable to reviewed sources.

The application should store:

- source title;
- publisher;
- source URL;
- publication or update date where available;
- access date;
- fields supported by the source; and
- reviewer status.

## DR-3: Separation of curated and generated content

The system must distinguish:

- curated factual content;
- model-generated interpretation;
- user-provided evidence;
- practitioner edits; and
- system-derived scores or rankings.

Generated content must not silently overwrite curated content.

---

## 5. Agent requirements

## AR-1: Structured output

All agent calls that affect application state must return validated JSON.

The application must reject or retry malformed output.

## AR-2: Grounding

Career hypotheses and pathway explanations must be grounded in:

- current session evidence; and
- curated career records.

## AR-3: Explainability

The agent must provide evidence identifiers for every Career DNA inference and career hypothesis.

## AR-4: Uncertainty

The agent must:

- state when evidence is insufficient;
- identify contradictions;
- avoid fabricated certainty;
- avoid unsupported labour-market claims; and
- distinguish suitability from interest.

## AR-5: Safety and fairness

The agent must not use protected characteristics to restrict career options.

The agent must avoid:

- gendered assumptions;
- disability-based exclusion;
- socioeconomic stereotyping;
- assumptions based on school reputation;
- cultural stereotyping;
- deterministic aptitude claims;
- mental-health or personality diagnoses; and
- discouraging users solely because their pathway is uncommon.

Where accessibility or support needs are voluntarily disclosed, the system may provide inclusive pathway considerations without claiming professional expertise.

---

## 6. Technical requirements

## TR-1: Application architecture

Recommended architecture:

- responsive web frontend;
- backend API;
- relational database;
- AI orchestration service;
- curated career-content service;
- authentication and authorisation layer;
- audit and observability layer; and
- export service.

A simple MVP may use:

- Next.js or equivalent frontend framework;
- TypeScript;
- PostgreSQL;
- server-side API routes;
- a schema-validation library;
- an LLM with JSON or structured-output support; and
- a graph or node-based diagram library.

Equivalent technologies are acceptable.

## TR-2: Frontend

The frontend must:

- be responsive from 320 px upward;
- support keyboard navigation;
- use semantic HTML;
- meet WCAG 2.1 AA where practical;
- provide visible loading, error, empty, and retry states;
- avoid hidden model processing that blocks the interface indefinitely;
- save form progress;
- allow users to review previous answers; and
- display source and confidence information clearly.

## TR-3: Backend

The backend must:

- validate all inputs;
- authorise access to sessions;
- store an immutable revision history for generated outputs;
- enforce output schemas;
- rate-limit model calls;
- redact unnecessary personal information from logs;
- support model-call retries;
- cache stable career content; and
- store prompt and model versions used for each generated result.

## TR-4: Database

Suggested entities:

- users;
- organisations;
- sessions;
- responses;
- follow-up questions;
- career DNA dimensions;
- evidence items;
- career records;
- career hypotheses;
- pathways;
- pathway nodes;
- pathway edges;
- activities;
- activity responses;
- summaries;
- sources;
- agent runs; and
- revisions.

## TR-5: Performance

Targets for the MVP:

- standard page interactions under 300 ms excluding network requests;
- saved form responses acknowledged within 1 second;
- model-generated Career DNA result typically returned within 15 seconds;
- pathway pages loaded from curated data within 2 seconds;
- graceful timeout and retry behaviour for model calls.

## TR-6: Reliability

The application must:

- preserve user responses if a model request fails;
- allow generation to be retried;
- not duplicate a session after refresh;
- display the latest saved revision;
- prevent partially generated JSON from entering persistent state; and
- provide an administrator-visible error identifier.

## TR-7: Privacy

The MVP should minimise collection of personal data.

Requirements:

- support pseudonymous student sessions;
- do not require date of birth;
- do not collect sensitive information unless necessary and explicitly consented to;
- provide configurable data-retention periods;
- do not use student data for model training without explicit agreement;
- redact personal information from telemetry;
- allow authorised deletion of a session; and
- clearly disclose when AI is used.

## TR-8: Security

The application must:

- use encrypted transport;
- use secure authentication where accounts exist;
- apply role-based access control;
- protect against common web vulnerabilities;
- validate file and text inputs;
- prevent prompt injection from user-entered content affecting system instructions;
- keep secrets server-side;
- audit practitioner access to student sessions; and
- separate development and production data.

---

## 7. Non-functional requirements

### Usability

A first-time student should be able to complete the intake without training.

### Accessibility

Important information must not rely on colour alone.

### Maintainability

Career records, pathways, activities, and prompts should be editable without changing application code.

### Observability

Each agent run should store:

- model;
- prompt version;
- timestamp;
- latency;
- token usage;
- output-validation result;
- error state; and
- linked session revision.

### Portability

The application should allow the AI provider to be changed without rewriting the entire product.

---

## 8. MVP acceptance test

The MVP is ready for an initial pilot when:

1. A student can complete the intake.
2. The system generates a schema-valid Career DNA profile.
3. Every inference links to visible evidence.
4. The student can correct the profile.
5. The system returns three to five grounded career hypotheses.
6. Two careers can be compared visually.
7. At least one branching pathway is available for each MVP career.
8. A practitioner can generate and edit a session summary.
9. The application remains usable when the model request fails.
10. No output claims to identify the student's definitive or correct career.
