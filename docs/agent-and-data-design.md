# Agent and Data Design

## 1. Agent responsibilities

The agent should perform bounded interpretation tasks rather than control the entire application.

Recommended agent capabilities:

1. extract structured evidence from responses;
2. identify ambiguity and contradiction;
3. generate targeted follow-up questions;
4. build a Career DNA profile;
5. rank careers from a curated candidate set;
6. explain why careers appeared;
7. compare careers using curated facts;
8. recommend next investigations;
9. summarise a session for a student or practitioner.

The application, not the agent, should control:

- authentication;
- database writes;
- workflow state;
- permissions;
- source retrieval;
- candidate career filtering;
- pathway graph rendering;
- output validation; and
- audit history.

---

## 2. Recommended agent pipeline

## Step 1: Intake normalisation

Input:

- structured form responses;
- text responses;
- student age band;
- known constraints.

Output:

- cleaned response objects;
- extracted activities;
- preferences;
- dislikes;
- uncertainties;
- named interests;
- explicit constraints.

## Step 2: Evidence extraction

Create atomic evidence items.

Example:

```json
{
  "evidence_id": "ev_104",
  "source_response_id": "resp_12",
  "evidence_type": "enjoyed_activity",
  "statement": "Enjoyed connecting sensors and fixing incorrect readings in a weather-station project.",
  "signals": [
    "physical_systems",
    "troubleshooting",
    "testing",
    "instrumentation"
  ],
  "strength": "moderate"
}
```

## Step 3: Ambiguity analysis

Identify:

- conflicting responses;
- dimensions with insufficient evidence;
- career clusters that cannot yet be distinguished;
- constraints that require clarification.

## Step 4: Follow-up generation

Generate no more than three questions.

Each question should target one ambiguity.

## Step 5: Career DNA synthesis

Convert evidence into dimensions.

## Step 6: Candidate retrieval

Use deterministic filtering or vector retrieval over the curated career dataset.

Return approximately 10 to 15 plausible careers.

## Step 7: Hypothesis ranking

The agent ranks only the provided candidates.

The ranking should use:

- supporting evidence;
- contradicting evidence;
- known constraints;
- career-profile compatibility;
- diversity of plausible directions;
- uncertainty.

## Step 8: Explanation

Generate three to five final hypotheses with evidence references.

## Step 9: Pathway retrieval

Retrieve the curated pathway graph for each selected career.

The agent may personalise explanatory text but should not invent new mandatory pathway steps.

## Step 10: Summary

Generate student-facing and practitioner-facing summaries.

---

## 3. Career DNA schema

Suggested schema:

```json
{
  "profile_version": "1.0",
  "summary": "The student currently appears to prefer applied, technical problem solving involving systems, data and troubleshooting.",
  "dimensions": [
    {
      "dimension_id": "troubleshooting",
      "label": "Troubleshooting and improvement",
      "state": "positive_signal",
      "confidence": "moderate",
      "explanation": "The student repeatedly described enjoying fault-finding and improving an existing system.",
      "supporting_evidence_ids": ["ev_104", "ev_109"],
      "contradicting_evidence_ids": [],
      "needs_more_evidence": false
    }
  ],
  "important_constraints": [
    {
      "constraint_id": "education_length",
      "statement": "The student is uncertain about undertaking a long postgraduate pathway.",
      "source_response_ids": ["resp_18"]
    }
  ],
  "unresolved_questions": [
    "Does the student enjoy advanced mathematical modelling, or mainly practical system building?"
  ]
}
```

### Allowed dimension states

- `positive_signal`
- `negative_signal`
- `mixed_signal`
- `no_evidence`
- `user_corrected`

Do not convert `no_evidence` into a low score.

---

## 4. Career hypothesis schema

```json
{
  "career_id": "aerospace_engineer",
  "title": "Aerospace engineer",
  "career_family": "Engineering",
  "hypothesis_status": "strong_direction_to_investigate",
  "why_it_appeared": "The student's evidence shows applied problem solving, physical-system interest, testing, and structured project work.",
  "supporting_dimension_ids": [
    "physical_systems",
    "troubleshooting",
    "applied_problem_solving"
  ],
  "supporting_evidence_ids": ["ev_104", "ev_109"],
  "uncertainties": [
    "Limited evidence about tolerance for advanced mathematics.",
    "Interest may be in space as a topic rather than aerospace design work."
  ],
  "possible_mismatches": [
    "Some roles involve documentation, regulation, and long project cycles."
  ],
  "adjacent_career_ids": [
    "satellite_systems_engineer",
    "mechanical_engineer",
    "instrumentation_engineer"
  ],
  "suggested_next_action": {
    "type": "scenario_activity",
    "activity_id": "satellite_tradeoff_01",
    "reason": "This can test whether the student enjoys balancing engineering constraints."
  }
}
```

---

## 5. Follow-up question schema

```json
{
  "question_id": "fq_01",
  "question": "Which part of the weather-station project would you most willingly do again?",
  "response_type": "single_select",
  "options": [
    {
      "value": "hardware",
      "label": "Connecting the sensors and components"
    },
    {
      "value": "software",
      "label": "Writing the code"
    },
    {
      "value": "analysis",
      "label": "Studying the readings"
    },
    {
      "value": "troubleshooting",
      "label": "Finding and fixing problems"
    },
    {
      "value": "communication",
      "label": "Explaining the project"
    }
  ],
  "reason_code": "distinguish_hardware_software_data",
  "user_visible_reason": "This helps distinguish between several closely related technical career directions.",
  "target_dimension_ids": [
    "physical_systems",
    "software",
    "data_analysis",
    "troubleshooting"
  ]
}
```

---

## 6. Pathway graph schema

```json
{
  "pathway_id": "aerospace_engineer_au_01",
  "career_id": "aerospace_engineer",
  "jurisdiction": "AU",
  "title": "Example aerospace engineering pathways",
  "disclaimer": "Routes vary between institutions, employers and individuals.",
  "nodes": [
    {
      "node_id": "explore",
      "stage": "exploration",
      "title": "Test engineering interests",
      "description": "Complete design, physics, coding, or systems projects.",
      "node_type": "experience",
      "source_ids": ["src_01"]
    },
    {
      "node_id": "school",
      "stage": "school_preparation",
      "title": "Build relevant foundations",
      "description": "Mathematics and physics are commonly useful. Requirements vary.",
      "node_type": "subject_preparation",
      "source_ids": ["src_02"]
    },
    {
      "node_id": "degree",
      "stage": "training",
      "title": "Complete an accredited engineering route",
      "description": "Possible study areas include aerospace, mechanical, mechatronics, or systems engineering.",
      "node_type": "education",
      "source_ids": ["src_03"]
    }
  ],
  "edges": [
    {
      "from": "explore",
      "to": "school",
      "relationship": "common_next_step"
    },
    {
      "from": "school",
      "to": "degree",
      "relationship": "one_possible_route"
    }
  ]
}
```

---

## 7. Validation activity schema

```json
{
  "activity_id": "satellite_tradeoff_01",
  "title": "Choose between two satellite designs",
  "career_family_ids": ["aerospace_engineering", "systems_engineering"],
  "estimated_minutes": 10,
  "scenario": "A small satellite team must choose between a lighter design with lower reliability and a heavier design with higher reliability.",
  "task": "Select a design and explain which trade-offs mattered most.",
  "reflection_questions": [
    "Which part of the task did you enjoy?",
    "Did you enjoy calculating, comparing trade-offs, explaining the choice, or making the final decision?",
    "Would you like to solve this type of problem repeatedly?"
  ],
  "target_dimension_ids": [
    "design",
    "tradeoff_reasoning",
    "physical_systems",
    "structured_decision_making"
  ],
  "limitations": "This is a short representative activity, not a complete simulation of aerospace engineering."
}
```

---

## 8. Suggested system prompt: Career DNA extraction

```text
You are the interpretation component of a student career-exploration application.

Your task is to convert the supplied student responses into an evidence-backed Career DNA profile.

Rules:
1. Do not diagnose personality, intelligence, aptitude, or future success.
2. Treat the profile as provisional.
3. Every inference must cite one or more supplied response or evidence identifiers.
4. Distinguish absence of evidence from negative preference.
5. Preserve contradictions.
6. Do not use protected characteristics to narrow career options.
7. Use plain, age-appropriate language.
8. Return only JSON matching the supplied schema.
9. Do not recommend careers in this step.
10. Use low, moderate, or high confidence only.
```

---

## 9. Suggested system prompt: Career hypotheses

```text
You are the career-hypothesis component of a visual career-exploration application.

You will receive:
- a structured Career DNA profile;
- atomic evidence items;
- explicit student constraints;
- a curated list of candidate career records.

Select three to five careers that are worth investigating.

Rules:
1. Select only from the supplied candidate records.
2. Career hypotheses are not predictions or final recommendations.
3. For every career, cite supporting Career DNA dimensions and evidence identifiers.
4. Include at least one uncertainty or possible mismatch where applicable.
5. Prefer a diverse but coherent set rather than near-duplicate job titles.
6. Explain meaningful differences between adjacent careers.
7. Do not use numeric match percentages.
8. Do not infer ability from school, demographic, disability, gender, culture, or socioeconomic background.
9. Do not make salary, demand, licensing, or course claims unless supplied in the curated record.
10. Return only JSON matching the supplied schema.
```

---

## 10. Suggested system prompt: Follow-up questions

```text
You are generating targeted follow-up questions for a student career-exploration form.

Generate no more than three questions.

Only ask a question when it will:
- resolve contradictory evidence;
- distinguish between plausible career families;
- clarify an explicit pathway constraint; or
- fill an important evidence gap.

Prefer concrete questions about projects, scenarios, tasks, and choices.

Avoid abstract self-rating questions when a concrete scenario can be used.

Do not ask for sensitive personal data.

For every question, provide:
- the question;
- response type;
- answer options where applicable;
- reason code;
- user-visible explanation;
- targeted Career DNA dimensions.

Return only schema-valid JSON.
```

---

## 11. Candidate matching strategy

Do not rely entirely on an LLM to search an unrestricted occupation universe.

Recommended sequence:

1. Encode each curated career using structured attributes.
2. Apply deterministic filtering for jurisdiction, pathway constraints, and required availability.
3. Retrieve candidate careers using:
   - attribute similarity;
   - full-text search;
   - embeddings; or
   - a hybrid approach.
4. Pass only the top candidate set to the agent.
5. Ask the agent to rank and explain.
6. Validate that every returned career identifier belongs to the candidate set.

This makes the system more stable, auditable, and affordable.

---

## 12. Suggested deterministic profile attributes

Each career can contain values such as:

- research intensity;
- design intensity;
- software intensity;
- data intensity;
- hardware intensity;
- laboratory intensity;
- fieldwork intensity;
- communication intensity;
- people-service intensity;
- structured-work intensity;
- ambiguity tolerance;
- teamwork intensity;
- education duration range;
- physical environment;
- common work outputs.

These should support retrieval and comparison.

They should not be shown as scientifically precise psychological scores.

---

## 13. Revision and audit model

Every generated object should store:

- object identifier;
- session identifier;
- input revision;
- output revision;
- model;
- prompt version;
- schema version;
- generation timestamp;
- evidence identifiers;
- validation result;
- practitioner edits;
- student corrections;
- current status.

Never overwrite the original generation when the user edits it.

---

## 14. Quality evaluation

Create a test set containing varied student response profiles.

Evaluate:

- evidence traceability;
- whether missing evidence is handled correctly;
- whether contradictory evidence is preserved;
- career diversity;
- relevance of hypotheses;
- stability across repeated generations;
- unsupported factual claims;
- age-appropriateness;
- protected-characteristic bias;
- pathway hallucination;
- usefulness of follow-up questions.

Human reviewers should include:

- career practitioners;
- STEM professionals;
- teachers;
- students; and
- product or safety reviewers.

---

## 15. Cost-control considerations

- use a smaller model for evidence extraction where quality permits;
- use structured outputs;
- cache unchanged generations;
- regenerate only affected sections;
- retrieve a small candidate set before ranking;
- keep curated career descriptions concise;
- limit follow-up questions;
- avoid sending entire session histories when a structured summary is sufficient;
- store reusable pathway content outside the model context.
