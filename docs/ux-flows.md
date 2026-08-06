# UX Flows and Screen Specification

## 1. Experience principles

The product should feel like a visual guided workspace rather than an AI conversation.

The agent should appear through:

- adaptive questions;
- highlighted evidence;
- generated explanations;
- suggested comparisons;
- visual profile updates; and
- contextual help.

A blank chat box should never be the first screen.

---

## 2. Information architecture

Recommended top-level areas:

1. **Explore**
2. **Career DNA**
3. **Career hypotheses**
4. **Compare**
5. **Pathways**
6. **Try an activity**
7. **Session summary**

For students, these should appear as stages in one guided flow.

For practitioners, they may also appear as persistent navigation.

---

## 3. Student flow

## Screen 1: Session introduction

### Purpose

Explain what the tool does and does not do.

### Content

- brief product explanation;
- estimated time;
- privacy explanation;
- statement that the system will suggest career directions to investigate;
- “Start exploring” action.

### Required message

> This tool will not select a career for you. It will help you understand possible directions, compare them, and decide what to investigate next.

---

## Screen 2: Starting point

### Prompt

> What has made you think about STEM careers?

### Inputs

- subjects I enjoy;
- a project I completed;
- a hobby or interest;
- a career someone mentioned;
- a problem I want to solve;
- I am not sure yet.

The user may choose more than one.

---

## Screen 3: Experience-based questions

Use one question per screen or a visually separated stepper.

Example prompts:

### Enjoyed experience

> Tell us about something you enjoyed building, investigating, analysing, fixing, or explaining.

### Preferred part

> Which part did you enjoy most?

Selectable cards:

- understanding why something happened;
- designing a solution;
- building or making something;
- coding or automating;
- analysing information;
- testing and improving;
- explaining the result;
- organising people or resources.

### Disliked experience

> Describe a task or project you did not enjoy. What made it frustrating?

### Desired output

> At the end of a good day, what would you like to have produced?

Selectable cards:

- new knowledge;
- a working physical object;
- software or an automated system;
- an analysis or recommendation;
- an improved process;
- an explanation or learning resource;
- a direct benefit for people or the environment;
- not sure.

---

## Screen 4: Scenario choices

The student selects the most and least appealing scenarios.

Example cluster: space

- investigate why a star changes brightness;
- design a satellite component;
- write software that predicts satellite positions;
- analyse satellite images of a bushfire;
- coordinate a spacecraft operation;
- explain space data to decision-makers.

Scenarios must describe work, not only topics.

---

## Screen 5: Adaptive follow-up

The agent asks up to three questions.

Example:

> You mentioned enjoying both coding and physical systems. In your weather-station project, which part would you most willingly do again?

Responses:

- wiring and sensors;
- writing the software;
- analysing the readings;
- fixing failures;
- explaining the project;
- managing the group.

A small expandable label should show:

> Why we are asking: this helps distinguish software, electronics, data, and systems-oriented careers.

---

## Screen 6: Career DNA review

### Layout

Left or top:

- a plain-language summary.

Right or below:

- evidence cards.

### Example sections

- How you approach problems
- What you like working with
- What you want work to produce
- Preferred working style
- Environments worth exploring
- Important constraints
- Areas where more evidence is needed

### Evidence card actions

- Accurate
- Not quite
- Need more evidence
- Edit interpretation

### Empty state

If evidence is insufficient:

> We do not yet have enough information to infer this part of your profile.

Do not interpret missing evidence as a negative preference.

---

## Screen 7: Career hypotheses

Show three to five cards.

Each card includes:

- career title;
- one-sentence explanation;
- why it appeared;
- one possible mismatch;
- status badge;
- “View pathway”;
- “Compare”;
- “Why this?”;
- “Not relevant”.

Suggested status labels:

- Strong direction to investigate
- Worth comparing
- Possible adjacent direction
- Needs more evidence

Avoid percentage matches.

---

## Screen 8: Career comparison

### Layout

Two to four columns on desktop.

Stacked comparison on mobile.

### Sections

- What problem does this career solve?
- What does a person actually do?
- What do they produce?
- Work-style indicators
- Common environments
- Training routes
- Important trade-offs
- Similar roles
- Why one may suit the student more than another

### Visual treatment

Use:

- labelled icons;
- compact activity distributions;
- direct difference callouts;
- expandable evidence;
- consistent scales.

Do not use radar charts unless user testing shows they are understood.

---

## Screen 9: Pathway diagram

### Required stages

- explore now;
- useful school preparation;
- training routes;
- experience-building;
- entry roles;
- adjacent directions.

### Interaction

- click or tap a node to expand;
- select a route;
- mark a step as “considering,” “completed,” or “not relevant”;
- reveal alternative routes;
- display sources and variability notes.

### Important copy

> This is an example pathway, not a mandatory sequence. Entry routes vary between people, employers, and locations.

---

## Screen 10: Next action

Recommend a small number of actions.

Examples:

- compare two adjacent careers;
- complete a five-minute scenario;
- speak with a professional;
- review a course;
- try a relevant school project;
- ask a practitioner a specific question;
- investigate a pathway constraint.

Each action should explain why it is being recommended.

---

## Screen 11: Session summary

### Student version

- what I said I enjoy;
- my emerging Career DNA;
- careers worth investigating;
- important differences;
- what I am still uncertain about;
- my next three actions.

### Practitioner version

- original responses;
- agent inferences;
- student corrections;
- contradictions;
- hypotheses;
- pathway considerations;
- suggested discussion questions;
- next-step plan.

---

## 4. Practitioner-assisted flow

1. Practitioner creates a session.
2. Student completes intake independently or in a meeting.
3. Practitioner reviews the Career DNA evidence.
4. Practitioner asks additional questions.
5. Practitioner accepts, edits, or rejects hypotheses.
6. Student and practitioner compare careers together.
7. They select a pathway to explore.
8. They agree on next actions.
9. Practitioner exports the summary.

The practitioner should be able to pause generation and manually edit content at each stage.

---

## 5. Key UI components

## Guided question card

Contains:

- question;
- explanation;
- input;
- optional example;
- optional “not sure”;
- back and continue actions.

## Scenario card

Contains:

- short real-world situation;
- primary activity;
- career families represented;
- select as appealing or unappealing.

Career labels should remain hidden until after the student responds where bias reduction is useful.

## Evidence card

Contains:

- inference;
- evidence quotes or paraphrases;
- confidence;
- correction controls;
- source response links.

## Career hypothesis card

Contains:

- title;
- career family;
- explanation;
- support and uncertainty;
- comparison and pathway actions.

## Pathway node

Contains:

- stage;
- step title;
- description;
- source;
- route type;
- optional status.

## Practitioner note

Contains:

- author;
- timestamp;
- note;
- visibility setting;
- link to the relevant profile or pathway item.

---

## 6. Application states

Every model-powered screen must include:

### Loading

Explain what is being generated.

Example:

> Organising your responses into evidence-backed themes.

### Failure

Preserve the user's data and offer retry.

Example:

> Your responses were saved, but the profile could not be generated. Try again or continue with practitioner review.

### Low evidence

Show missing evidence.

### Contradiction

Display both pieces of evidence rather than resolving the conflict silently.

### User correction

Show that the user has changed the interpretation.

### Stale output

If responses change after generation, mark old hypotheses as needing regeneration.

---

## 7. Mobile behaviour

On mobile:

- display one primary task per screen;
- stack comparison cards;
- collapse pathway branches;
- keep primary actions at the bottom of the visible content;
- avoid horizontal page scrolling;
- preserve access to evidence and sources through expandable sections.

---

## 8. Accessibility requirements

- all controls have visible labels;
- colour is never the only indicator;
- diagrams have a text alternative;
- pathway nodes are reachable by keyboard;
- focus order follows the visual order;
- expandable content announces state;
- plain-language alternatives are provided for technical terms;
- motion is optional and reduced-motion preferences are respected.

---

## 9. Suggested MVP screen order

1. Landing and consent
2. Guided intake
3. Adaptive follow-up
4. Career DNA review
5. Career hypotheses
6. Career comparison
7. Pathway diagram
8. Next actions
9. Summary

Validation activities can be introduced after Screen 7 or as a later release.
