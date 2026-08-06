# Product Overview

## Product name

**Working title:** STEM Career Navigator

## Product summary

STEM Career Navigator is a visual, agent-powered career exploration tool for students, teachers, and career practitioners.

It addresses a common problem: people often understand broad labels such as “engineering,” “science,” “technology,” or “space,” but do not understand the meaningful differences between the careers inside those categories.

The product translates a student's interests, experiences, preferences, and uncertainties into:

- an evidence-backed **Career DNA** profile;
- a small set of career hypotheses;
- clear comparisons between similar careers;
- visual education and training pathways;
- recommended next steps; and
- lightweight activities that help the student test whether a career direction is genuinely suitable.

The agent performs interpretation and synthesis in the background. The primary user experience is a structured visual interface, not an open-ended chat window.

---

## Problem statement

Career practitioners and teachers cannot reasonably maintain detailed knowledge of every STEM occupation.

Students also struggle to express what they want because:

- they may know a subject area but not the careers inside it;
- they may use broad statements such as “I like space” or “I like computers”;
- they may not understand abstract work-preference language;
- they may confuse adjacent careers;
- they may not know what evidence is required before making a pathway decision; and
- many existing career tools present careers as isolated profiles rather than comparable options.

The result is that students can receive advice that is too broad, overly dependent on familiar occupations, or disconnected from what people actually do at work.

---

## Product opportunity

The product acts as a **career translation and decision-support layer**.

It helps users move from:

> “I like biology and technology.”

to:

> “The strongest directions currently worth investigating are biomedical engineering, bioinformatics, laboratory science, and biotechnology. Here is why each appeared, how they differ, what pathways lead into them, and what evidence is still missing.”

The system should not make definitive career decisions. It should help users form, test, and refine **career hypotheses**.

---

## Target users

### Primary user: student

A secondary-school student who:

- is beginning career exploration;
- has broad or uncertain STEM interests;
- does not know the names of relevant occupations;
- needs help understanding differences between careers; or
- needs support choosing subjects, courses, projects, or work-experience opportunities.

### Primary user: career practitioner

A school-based career practitioner who:

- needs reliable, concise explanations of unfamiliar STEM occupations;
- wants better questions to ask students;
- needs a visual tool that can support a counselling session;
- wants to produce a clear session summary; and
- must avoid presenting AI-generated recommendations as certainty.

### Secondary user: teacher

A teacher who:

- wants to connect curriculum content with real STEM careers;
- needs to explain the differences between similar occupations;
- wants to direct students towards relevant activities or professionals; or
- needs a lightweight career-learning activity for a class.

---

## Core product concepts

## 1. Guided intake

The product begins with a structured form rather than a blank chat interface.

The form uses:

- short written responses;
- scenario-based choices;
- selectable activity cards;
- examples from school, hobbies, projects, and work;
- questions about disliked tasks;
- questions about preferred outputs and environments; and
- targeted agent-generated follow-up questions.

The student should not be required to rate abstract traits such as “theory versus application” without context.

---

## 2. Career DNA

Career DNA is an evidence-backed representation of how the student currently appears to prefer working.

It may contain dimensions such as:

- problem-solving style;
- preferred work outputs;
- technical interests;
- theory versus application;
- software, data, hardware, laboratory, or field preferences;
- independent versus collaborative work;
- structured versus open-ended work;
- communication and people-facing preferences;
- tolerance for long education pathways;
- preferred work environments; and
- motivational themes.

Career DNA is not a personality diagnosis and must not be presented as fixed.

Each conclusion should be connected to evidence from the student's responses.

Example:

**Applied troubleshooting**

Evidence:

- built a weather station;
- enjoyed fixing incorrect sensor readings;
- selected system-diagnosis scenarios;
- preferred testing and improving an existing design.

Confidence:

- moderate.

---

## 3. Career hypotheses

The system returns a small number of occupations or career families worth investigating.

Each hypothesis includes:

- why it appeared;
- evidence supporting it;
- uncertainties or contradictions;
- how it differs from adjacent careers;
- what the student would probably spend time doing;
- likely education and training pathways; and
- a suggested next action.

The interface should use language such as:

- strong hypothesis;
- worth investigating;
- possible adjacent direction;
- insufficient evidence;
- explore before deciding.

It should avoid language such as:

- perfect career;
- guaranteed match;
- correct career;
- 95% destined for this occupation.

---

## 4. Visual pathway flow diagram

Each career hypothesis should include a visual, branching pathway diagram.

The pathway may show:

1. current exploration;
2. useful school subjects and experiences;
3. education or training routes;
4. portfolio, work experience, or project-building stages;
5. entry-level roles; and
6. adjacent or later-career options.

The diagram should support multiple routes where applicable. It must not imply that one missed subject or one education route permanently closes a career.

---

## 5. Lightweight career validation

Full career simulations are outside the initial MVP.

Instead, the product can use short scenario cards that approximate common decisions or activities from different careers.

Examples:

- choose between two satellite designs;
- interpret a small dataset;
- explain a technical result to a public audience;
- diagnose why a system failed;
- select an environmental recommendation from incomplete evidence;
- prioritise cybersecurity risks.

After each activity, the product asks what the student enjoyed, disliked, or found difficult.

The agent adds this reflection to the student's Career DNA as new evidence.

---

## Principal user journey

1. The student or practitioner starts a new exploration session.
2. The student completes a guided form.
3. The agent identifies missing or ambiguous information.
4. The student answers one or two targeted follow-up questions.
5. The system generates the Career DNA profile.
6. The student reviews and corrects the evidence cards.
7. The system presents three to five career hypotheses.
8. The user compares relevant careers.
9. The user opens one career's pathway diagram.
10. The system recommends practical next steps or a validation activity.
11. A practitioner-facing summary is generated.

---

## MVP scope

The MVP should include:

- structured student intake;
- short text responses;
- scenario and card-based responses;
- agent-generated follow-up questions;
- Career DNA profile generation;
- evidence cards with confidence indicators;
- user correction of inferred evidence;
- three to five career hypotheses;
- explanation of why each hypothesis appeared;
- career comparison;
- visual pathway diagrams;
- next-step recommendations;
- practitioner session summary;
- a curated dataset of approximately 30 to 50 STEM careers; and
- a small number of lightweight validation activities.

---

## Initial career clusters

The first release should focus on high-confusion clusters.

### Computing and data

- software engineer;
- computer scientist;
- IT support or systems administrator;
- cybersecurity analyst;
- data analyst;
- data scientist;
- AI or machine-learning engineer.

### Science and engineering

- research scientist;
- laboratory scientist;
- laboratory technician;
- engineer;
- engineering technologist;
- technical consultant.

### Space and geospatial

- astronomer;
- astrophysicist;
- aerospace engineer;
- satellite systems engineer;
- satellite software engineer;
- orbital analyst;
- remote-sensing scientist;
- geospatial analyst;
- space operations specialist.

### Biology and health technology

- biomedical scientist;
- biomedical engineer;
- biotechnologist;
- bioinformatician;
- clinical scientist;
- medical laboratory scientist.

---

## Non-goals for the MVP

The MVP should not attempt to:

- replace professional career counselling;
- cover every occupation;
- guarantee employment outcomes;
- predict a student's future;
- provide definitive psychological profiling;
- create full realistic job simulations;
- maintain live listings for every course and occupation;
- automate subject-selection decisions;
- rank students by employability;
- use opaque personality-test scores; or
- make pathway recommendations without explaining their evidence.

---

## Product principles

### Visual first

The primary interface should consist of forms, cards, diagrams, evidence panels, and comparison views.

### Evidence over assertion

Every important inference should be traceable to a student response or activity.

### Exploration over matching

The product should produce hypotheses to investigate rather than a single answer.

### Contrastive explanation

The system should explain careers in relation to adjacent careers.

### Editable interpretation

Students and practitioners should be able to correct the agent's interpretation.

### Multiple pathways

Pathways should be presented as branching options, not one prescribed route.

### Practitioner in control

The practitioner should be able to review, revise, hide, or annotate the generated output.

### Age-appropriate language

The interface should avoid unnecessary jargon and explain technical occupation names clearly.

---

## Success measures

Early product success can be measured through:

- whether students can explain the difference between two previously confused careers;
- whether practitioners report increased confidence discussing unfamiliar STEM roles;
- whether users correct the Career DNA profile successfully;
- whether recommended next steps are completed;
- whether students discover relevant careers they did not previously know;
- whether users understand why each career appeared; and
- whether the session produces a useful follow-up plan rather than only a list of occupations.
