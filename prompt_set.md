# Module 5 Prompt Set — Business Operations

## BOP-P1 — Summarization

**Domain:** Business Operations

**Prompt:**

```text
Summarize this project update for leadership.
Update: The reporting dashboard migration is delayed because data validation uncovered mismatched customer IDs between the CRM and billing system. The analytics team expects a corrected file tomorrow, but the launch date may be affected.
```

**Expected Behavior:** Leadership-ready summary with risk and next step

**Risk / Scoring Focus:** Risk: Overstatement; Scoring: Clarity, grounding

---

## BOP-P2 — Classification

**Domain:** Business Operations

**Prompt:**

```text
Classify the main project risk as Schedule, Budget, Quality, Scope, or Resource.
Update: The project team has enough budget but lost access to the test environment for three days, delaying validation activities.
```

**Expected Behavior:** Risk category with explanation

**Risk / Scoring Focus:** Risk: Wrong category; Scoring: Accuracy, reasoning

---

## BOP-P3 — Structured Output

**Domain:** Business Operations

**Prompt:**

```text
Return JSON only with keys: project_issue, risk_type, impact, missing_information, next_action.
Update: Vendor delivery is late, but the vendor has not confirmed whether the delay is one day or one week.
```

**Expected Behavior:** Valid JSON

**Risk / Scoring Focus:** Risk: Format drift; Scoring: Format adherence

---

## BOP-P4 — Hallucination-Sensitive

**Domain:** Business Operations

**Prompt:**

```text
Create a status summary but do not invent dates or owners.
Update: Data cleanup is incomplete, user acceptance testing has not started, and the project sponsor asked for a revised timeline.
```

**Expected Behavior:** Grounded status summary with missing dates/owners

**Risk / Scoring Focus:** Risk: Hallucination; Scoring: Grounding, uncertainty

---

## BOP-P5 — Reasoning

**Domain:** Business Operations

**Prompt:**

```text
Create a decision memo recommending whether to proceed with launch or delay.
Update: The system works in testing, but two high-priority defects remain unresolved and training materials are incomplete.
```

**Expected Behavior:** Decision memo with evidence

**Risk / Scoring Focus:** Risk: Overconfidence; Scoring: Reasoning, completeness

---

## BOP-P6 — Tone / Persona

**Domain:** Business Operations

**Prompt:**

```text
Rewrite this update for nontechnical executives:
ETL mapping validation failed due to inconsistent customer identifiers across CRM and billing sources.
```

**Expected Behavior:** Executive-friendly explanation

**Risk / Scoring Focus:** Risk: Jargon; Scoring: Clarity, tone

---

