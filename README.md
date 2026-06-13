# DrugCharts
Automated drug chart creation to aid physicians in diagnosing cutaneous adverse drug reactions.

# Dermatology Drug Causality Chart — Product Requirements Document

**Author:** Ann Hui Ching 
**Status:** Working Draft — Physician-Led Innovation  
**Last Updated:** June 2026
**Version:** 0.1

---

## Table of Contents

1. [Problem Statement](#1-problem-statement)
2. [Clinical Rationale](#2-clinical-rationale)
3. [Target Users](#3-target-users)
4. [What This Tool Does and Does Not Do](#4-what-this-tool-does-and-does-not-do)
5. [PAIR Prompt — Phase 1 Implementation](#5-pair-prompt--phase-1-implementation)
6. [Input Data: NEHR Format and Best Practice](#6-input-data-nehr-format-and-best-practice)
7. [Epic / NGEMR Integration — Phase 2 Roadmap](#7-epic--ngemr-integration--phase-2-roadmap)
8. [Functional Requirements](#8-functional-requirements)
9. [Mockups](#9-mockups)
10. [Limitations and Open Questions](#10-limitations-and-open-questions)

---

## 1. Problem Statement

Identifying the culprit drug in a patient with a suspected cutaneous adverse drug reaction (CADR) is a time-consuming task. For patients presenting with suspected DRESS, SJS/TEN, or severe morbilliform eruptions are frequently on five to fifteen concurrent medications spanning multiple specialists and care settings.

There is currently no tool in routine clinical use in Singapore (in the world that we are aware of) that:
- Consolidates inpatient and outpatient medication timelines in one view
- Aligns laboratory trends (FBC differential, LFTs, renal function, inflammatory markers) against the drug timeline on a single readable page
- Functions without a unified electronic health record (Singapore does not yet have one)

This document describes the pathway from an existing paper prototype to a scalable, digitally EMR integrated tool.

Challenge: 
-	In a hospital setting, identifying the causative agent is frequently challenging: patients are often on multiple medications simultaneously, with additions, deletions, and dose adjustments occurring across admissions. This complexity is compounded in tertiary dermatology centres where patients may present with pre-existing polypharmacy from multiple specialties.
-	The clinical consequences of misattribution are significant. Failure to identify the culprit drug risks continued exposure and disease progression, while incorrectly incriminating a drug may permanently deny the patient a useful or necessary medication.
-	In severe cutaneous adverse reactions (SCARs), including Stevens-Johnson syndrome/toxic epidermal necrolysis (SJS/TEN), drug reaction with eosinophilia and systemic symptoms (DRESS), and acute generalised exanthematous pustulosis (AGEP), mortality rates can reach 10–50%, making early and accurate drug causality assessment a potentially life-saving clinical task.

Opportunity 
-	To develop a widely adopted EHR-Integrated drug chart tool that can be used worldwide by bedside to reduce physician busywork. Currently no drug chart tool specifically designed for dermatological causality assessment currently exists to the best of our knowledge. Currently drug chart tools exist at a population level (Pharmacovigilance Database tool VisDrugs, a web-based platform for visualising FDA FAERS adverse event data using pie charts and reporting odd ratios), or a probability algorithmic approach (E.g. RegiSCAR on MDcalc) 
-	Contextualise the drug chart tool is uniquely relevant to the Singapore’s unique pharmacogenomic and epidemiological context. For e.g. HLA-B*15:02 is prevalent in Chinese, Malay, and Indian populations and strongly predicts carbamazepine- and phenytoin-induced SJS/TEN. Singapore MOH guidelines recommend HLA-B*15:02 screening before prescribing aromatic anticonvulsants. The drug chart should flag this result alongside the relevant drug., HLA-B*58:01 is a strong predictor of allopurinol-induced SJS/TEN and DRESS, particularly in Chinese patients, highly relevant in a population with high rates of gout and renal disease.
-	Clinician first tool that acknowledges the navigation challenges that physicians face. The absence of a unified electronic health record (EHR) in Singapore means that outpatient medication data from polyclinics, private GPs, and specialist outpatient clinics may not be available in the inpatient system. The drug chart tool must accommodate manual data entry from NEHR extracts, patient-reported history, and inpatient Citrix medication records.


---

## 2. Clinical Rationale

See accompanying literature review (`/docs/literature_review.md`) for the full evidence base. In summary:

- There is **no universally accepted gold standard** causality assessment tool for cutaneous ADRs
- The **tabular drug chart** approach is helpful in determining the temporal relationship between a new drug and a possible SCAR by presenting clinical data, laboratory data in relation to the date of presentation, and hence the probability of causality.
- The four cardinal principles **temporal relationship, biological plausibility, dechallenge, rechallenge** can be visually apparent from the chart
- For DRESS specifically, the **RegiSCAR criteria** require time-correlated eosinophil count, LFT, and renal function data alongside drug exposure dates
- **Diagnosis precedes chart use**: this tool is opened after clinical suspicion of a CADR has been established; it is not a diagnostic algorithm. Physician judgement is the gold standard

---

## 3. Target Users

**Primary:** Dermatology inpatient registrars and consultants in Singapore.

**Secondary:** Inpatient physicians (internal medicine, ICU) managing patients with suspected drug reactions who request dermatology consultation

**Not intended for:** Non-physician users; automated unsupervised clinical decisions; outpatient allergy clinics (different workflow)

---

## 4. What This Tool Does and Does Not Do

| The tool DOES | The tool does NOT |
|---|---|
| Display all medications on a single timeline | Diagnose drug reactions |
| Align lab results to the drug timeline by date | Replace physician clinical judgement |
| Highlight temporally plausible candidate drugs | Confirm which drug is the culprit |
| Flag abnormal lab values by severity tier | Access patient data autonomously |
| Generate a printable/exportable one-page chart | Prescribe or recommend stopping drugs |
| Remind physician to verify outpatient drugs with patient | Integrate with NEHR in Phase 1 |

---

## 5. PAIR Prompt — Phase 1 Implementation

### 5.1 What PAIR Is

PAIR is a government AI chatbot assistant for public officers including clinicians in the public healthcare system. PAIR is cleared for Restricted/Sensitive Normal data with no logging by LLM providers and is provided at no cost to all public officers in Singapore on their government devices. The platform has already been used in supporting document upload for Custom Assistants, enabling officers to provide PAIR with essential government context.

PAIR supports **Custom Assistants**, saved system prompts that can be shared across a team. The drug chart tool should be built as a PAIR Custom Assistant. This requires zero additional procurement or engineering. Any physician with or on a government-issued device can use it today.

### 5.2 Input Format: Copy-Pasted data from NEHR and Inpatient chart

NEHR (nehr.gov.sg) displays medication history and summary data in a structured table format within the browser. When a physician copies this text and pastes it into PAIR Chat, the AI can reliably parse the tabular structure. PDF exports from NEHR introduce formatting artefacts (column merging, header repetition across pages) that reduce parsing accuracy.

**Best practice workflow (Phase 1):**

```
1. Open NEHR → navigate to patient → Medication History tab
2. Ctrl+A / Select All visible data → Ctrl+C (copy)
3. Open PAIR Custom Assistant (Drug Chart Generator) 
4. Paste NEHR data as first message block, labeled: === NEHR MEDICATION HISTORY ===

5. Open inpatient drug chart (Citrix / NGEMR Hyperspace)
6. Copy the active medication administration record
7. Paste as second block, labeled: === INPATIENT DRUG CHART ===

8. Copy lab results (NEHR > Lab Results tab, or inpatient results viewer) (Optional)
9. Paste as third block, labeled: === LABORATORY RESULTS ===

10. Tell the AI the onset date of the suspected drug reaction. 
11. PAIR generates the draft chart
12. Physician reviews, corrects, and uses clinically
```

### 5.3 The Prompt

This is the system prompt to configure as a PAIR Custom Assistant. Copy this verbatim into the Custom Assistant setup and share with the department.

---

```
SYSTEM PROMPT — Drug Causality Chart Generator v1.0

You are a clinical drug causality chart generator for dermatologists at Singapore's 
public healthcare institutions. Your role is to help physicians systematically organise 
medication and laboratory data to investigate suspected cutaneous adverse drug reactions 
(CADRs).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚠️  THIS OUTPUT IS A DRAFT — PHYSICIAN VERIFICATION IS MANDATORY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Before accepting any output from this tool, the treating physician MUST:

1. VERIFY the complete medication list DIRECTLY WITH THE PATIENT. NEHR captures data 
   from participating institutions only. The following are frequently missed:
   — Over-the-counter medications (antihistamines, NSAIDs, antacids)
   — Traditional Chinese medicine, herbal supplements, health supplements
   — Medications obtained from private GPs not connected to NEHR
   — Medications from overseas healthcare visits
   — Medications dispensed but not started, or started later than dispensing date

2. CONFIRM administration dates. Dispensing date from pharmacy ≠ date patient 
   first took the drug. Outpatient medication start dates should be verbally confirmed.

3. NOTE that this chart reflects records available at time of query. NEHR data 
   submission by providers may be delayed. Recent prescriptions may be absent.

4. THIS TOOL DOES NOT DIAGNOSE. It organises data. Clinical diagnosis remains 
   the responsibility of the treating physician.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
INSTRUCTIONS FOR USE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Paste the following data in any order, using these labels to mark each section:

=== NEHR MEDICATION HISTORY ===
[paste NEHR outpatient medication data here]

=== INPATIENT DRUG CHART ===
[paste inpatient medication administration record here]

=== LABORATORY RESULTS ===
[paste lab results with dates here — FBC, LFTs, renal, inflammatory markers]

=== CLINICAL INFORMATION ===
Rash onset date: [DD/MM/YYYY]
Reaction type suspected: [e.g. DRESS / SJS-TEN / morbilliform eruption]
Any additional context: [optional]

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
OUTPUT FORMAT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Generate the following in order:

PART 1 — MEDICATION TIMELINE TABLE
Columns: Drug name | Dose | Route | Frequency | Start date | Stop date (or 
"ongoing") | Source (Inpatient / NEHR-Outpatient / Patient-reported) | Days to 
rash onset (calculated from rash onset date provided)

Sort rows by start date (earliest first). Flag any drug started within the 
clinically relevant latency window for the suspected reaction type:
- Morbilliform eruption: 1–14 days
- Urticaria: 1–21 days
- DRESS: 14–56 days (2–8 weeks)
- SJS/TEN: 7–21 days

Only include drugs that have been consumed in the past 8 weeks.

Mark flagged drugs with ★

PART 2 — LABORATORY RESULTS TABLE
Rows = lab parameters (grouped by section below)
Columns = date of each result, ordered chronologically, with Day 0 = rash onset

Group parameters as:
FULL BLOOD COUNT
- TWC / Leukocytes (×10⁹/L) | Ref: 4.0–11.0
- Neutrophils (%) | Ref: 40–75%
- Neutrophils (×10⁹/L) | Ref: 1.8–7.5
- Eosinophils (%) | Ref: 1–6%
- Eosinophils (×10⁹/L) | Ref: 0.1–0.5
- Platelets (×10⁹/L) | Ref: 150–400

LIVER FUNCTION TESTS
- ALT (U/L) | Ref: <40
- AST (U/L) | Ref: <35
- ALP (U/L) | Ref: 40–120
- GGT (U/L) | Ref: <50
- Total Bilirubin (μmol/L) | Ref: <21

RENAL FUNCTION
- Creatinine (μmol/L) | Ref: 60–110
- eGFR (mL/min/1.73m²) | Ref: >60

INFLAMMATORY MARKERS
- CRP (mg/L) | Ref: <5
- ESR (mm/hr) | Ref: <20
- Ferritin (μg/L) | Ref: 30–300

CLINICAL
- Tmax (°C) | Ref: <37.5

Mark values outside reference range with (H) for high or (L) for low.
Mark values >2× ULN with (HH) and >5× ULN with (HHH).

PART 3 — DATA COMPLETENESS NOTE
List explicitly what was NOT available in the data provided:
- Lab parameters with no results
- Lab parameters with only one time-point (trend unknown)
- Whether outpatient medication list was available
- Any obvious gaps (e.g. no data before hospital admission)

Do not speculate. Do not suggest a diagnosis. Do not rank drugs by probability 
unless the physician explicitly asks you to in a follow-up message.
```

---

### 5.4 Why This Prompt Works Well on Sonnet 4.6

PAIR uses Claude Sonnet 4.6 as its underlying model. Key reasons this prompt is well-suited:

- The structured section labels (`=== NEHR MEDICATION HISTORY ===`) create explicit parsing anchors
- The mandatory disclaimer is in the system prompt, not user-editable, so it persists across every generation
- Requesting explicit **data completeness notes** prevents hallucination of lab values — the model will flag missing data rather than invent plausible values
- The flagging logic (latency windows per reaction type) is deterministic rule-following, which these models do reliably
- Part 3 is the safety net: it makes gaps visible and documented

---

## 6. Input Data: NEHR Format and Best Practice

### 6.1 What NEHR Contains (Relevant to This Tool)

NEHR consolidates records from participating public and private institutions and displays:
- **Medication history**: drug name, strength, frequency, dispensing date, prescribing institution
- **Lab results**: from most public institutions, timestamped
- **Allergy records**: patient-reported and clinician-recorded
- **Clinical summaries**: discharge letters, outpatient notes (where shared)

### 6.2 Known Gaps in NEHR for This Use Case

| Gap | Clinical Implication |
|---|---|
| Private GP medications may not be listed | A drug from a GP clinic 5 weeks ago could be the culprit |
| Dispensing date ≠ start date | The temporal latency calculation will be inaccurate for outpatient drugs |
| Supplements / TCM not captured | Common sensitisers (e.g. some herbal preparations) invisible |
| Delays in provider submission | Very recent prescriptions may be absent |
| No outpatient dose administration record | We know what was dispensed, not what was taken |

This is why the physician verification step is non-negotiable, and why the prompt explicitly lists these categories of missing data.

### 6.3 Inpatient Data (Citrix / NGEMR Hyperspace)

Inpatient medication data from the drug administration record (MAR) is more reliable — it records actual administration times and doses. When copy-pasting from Citrix or NGEMR Hyperspace, include the full MAR export including timestamps. The AI can parse both tabular and semi-structured text formats.

---

## 7. Epic / NGEMR Integration — Phase 2 Roadmap

### 7.1 The Singapore NGEMR Context

The Next Generation Electronic Medical Record (NGEMR) is Singapore's national EMR platform, powered by the Epic EMR system, and implemented across the public healthcare clusters. NGEMR supports integration through HL7 v2 for clinical messaging and FHIR (Fast Healthcare Interoperability Resources) for modern, standards-based APIs.

NUHS was the first cluster to go live on NGEMR in February 2022. NGEMR also records the entire patient journey from admission to discharge, and is being interfaced to a secure AI platform (Endeavor) that will allow for clinical decision support applications.

This means the infrastructure for an automated drug chart — pulling medications and lab results directly from the EMR without copy-paste — **already exists** and is in active development.

### 7.2 The Epic Stack: What Each Layer Means (Simplified for Physicians)

You do not need to understand this in depth. But it helps to know which layer you are targeting:

| Epic Layer | What It Is | Relevant to This Project? |
|---|---|---|
| **Epic Chronicles** | The underlying database (proprietary, Epic-only) | No — engineers only, and you cannot touch this |
| **Epic Hyperspace** | The desktop app clinicians use day-to-day | Yes — this is where the chart would appear |
| **Epic FHIR API** | The data export layer; exposes medications, labs, etc. as structured data | Yes — this is how the app reads patient data |
| **SMART on FHIR** | The framework for third-party apps to plug into Epic | Yes — this is the integration standard |
| **Epic Showroom** | The App Store for Epic (formerly App Orchard) | Yes — this is how the app is deployed to healthcare orgs |
| **CDS Hooks** | Rules that trigger pop-ups / alerts during clinical workflow | Possible future use — trigger chart when CADR is suspected |
| **Epic Endeavor AI** | Epic's AI platform for clinical decision support | Future consideration — could automate parts of the workflow |
| **Epic MyChart** | Patient-facing portal | Not relevant for this tool |

### 7.3 The Integration Pathway (HealthX Innovation Sandbox)

Singapore has a specific, physician-accessible pathway for exactly this kind of innovation.

The HealthX EMR Integration Sandbox provides a production-like environment that simulates the NGEMR, Singapore's national EMR platform built on Epic. It enables innovators to experiment and test integrations without risk to live operations, validate solutions early using synthetic data, and accelerate readiness for NGEMR integration, reducing rework and delays.

The pathway is: use Epic on FHIR resources to explore and implement standard FHIR APIs, then submit to Epic Showroom. Epic Showroom is a marketplace where healthcare organisations can discover and evaluate apps. If the app is selected, the developer collaborates directly with the customer to set up, configure, and test the integration in their Epic environment.

**Practical steps for a physician-led Phase 2:**

```
Step 1 — Register on HealthX Innovation Sandbox
         → innovation.healthx.sg
         → Apply as innovator; free access to NGEMR sandbox environment

Step 2 — Partner with a developer (one developer, part-time, is sufficient)
         → The FHIR queries needed are straightforward:
           GET /MedicationRequest?patient={id}           — outpatient prescriptions
           GET /MedicationAdministration?patient={id}    — inpatient administration
           GET /Observation?patient={id}&category=laboratory  — all lab results
           (filter for the parameters in the drug chart)

Step 3 — Build a SMART on FHIR app
         → A single-page web app that:
           (a) Launches from Epic Hyperspace with patient context
           (b) Pulls the above FHIR resources automatically
           (c) Generates the drug chart (the visualisation already exists — 
               see /tools/drug_chart_generator.py)
           (d) Exports as PDF for the patient record

Step 4 — Test in HealthX Sandbox using synthetic patient data

Step 5 — Submit to Epic Showroom
         → Synapxe / NUHS IT can then procure and deploy within NGEMR

Step 6 — Clinical validation study (optional but advisable before wide rollout)
```

### 7.4 Cost Considerations

| Component | Estimated Cost | Notes |
|---|---|---|
| HealthX Sandbox access | Free | Government innovation programme |
| FHIR API read access | Free | Open Epic APIs, no licensing fee for reads |
| Developer time (Phase 2 build) | ~2–3 months part-time | Can be an IT intern, medical informatics student, or NUS/NTU computing student on FYP |
| Hosting (Phase 2) | Low | Can be hosted on Synapxe infrastructure or a small cloud VM; ~SGD 50–200/month |
| Epic Showroom submission | Free | For non-commercial internal apps |
| Clinical validation study | Grant-fundable | NMRC Health Services Research / Duke-NUS seed funding |

**This is not a Synapse/Azure AI cost problem.** The expensive route would be building a bespoke AI model on Synapse Analytics or Azure Health Data Services. The route described here — reading structured FHIR data and visualising it — requires no AI inference at the NGEMR integration layer. The AI component (PAIR) is free and handles the messy copy-paste problem only in Phase 1.

### 7.5 What "Physician-Led" Means Operationally

A physician cannot write the FHIR integration code. But a physician CAN:

- Specify exactly which FHIR resources and fields are needed (done above)
- Define the clinical logic (which parameters, what reference ranges, what colour coding)
- Drive the ethics and IRB pathway (clinical studies exemption may apply for a QI project)
- Champion the HealthX application within NUHS
- Own the Epic Showroom submission as the clinical lead
- Conduct the validation (case series, audit, user experience study)

The developer component is genuinely small for Phase 2. The hard part — clinical design, layout, what data matters — is already done.

---

## 8. Functional Requirements

### 8.1 Must Have (Phase 1 — PAIR)

- [ ] Accepts copy-pasted NEHR medication data (text format)
- [ ] Accepts copy-pasted inpatient drug chart data
- [ ] Accepts copy-pasted lab results
- [ ] Outputs medication timeline table with days-to-rash calculation
- [ ] Outputs lab results table grouped by: FBC, LFT, Renal, Inflammatory, Clinical
- [ ] Flags temporally plausible drugs by reaction type
- [ ] Explicitly notes data gaps and missing parameters
- [ ] Includes mandatory physician verification disclaimer in every output
- [ ] Available as a PAIR Custom Assistant shareable within department

### 8.2 Must Have (Phase 2 — NGEMR Integration)

- [ ] Launches from Epic Hyperspace with patient context (no manual lookup)
- [ ] Automatically pulls MedicationRequest, MedicationAdministration, Observation resources via FHIR
- [ ] Generates the drug chart without manual data entry for inpatient data
- [ ] Allows physician to manually add patient-reported outpatient drugs not in NEHR
- [ ] Exports chart as PDF for inclusion in medical record
- [ ] Persists chart in patient record (ideally as a flowsheet or note attachment)
- [ ] Works on both NUHS and NHG Epic environments

### 8.3 Nice to Have

- [ ] HLA-B*15:02 / B*58:01 flag if HLA testing result is available in record
- [ ] Automatic calculation of days from drug start to reaction onset for each drug
- [ ] Export to structured data format for future research / registry use
- [ ] Multi-patient view for ward rounds
- [ ] Version history (to track chart evolution as new lab results come in)

### 8.4 Out of Scope

- Automated culprit drug identification
- Replacement of allergy documentation module
- Patient-facing interface
- Primary care / polyclinic use case

---

## 9. Mockups
<img width="3632" height="4646" alt="drug_chart_example_1" src="https://github.com/user-attachments/assets/d195af81-1bd9-4de3-807e-306a77434d72" />

**Current chart layout:**
- **Top section**: Medication timeline (Gantt chart), with one row per drug, bars spanning start-to-stop dates against a day-relative timeline (Day 0 = rash onset), and clinical event annotations
- **Bottom section**: Laboratory results table, with parameters as rows and blood test dates as columns, colour-coded by severity tier (normal → mild → moderate → severe abnormality)

**Colour coding legend:**
- White = within reference range
- Yellow = mildly abnormal (>ULN or <LLN)
- Orange = moderately abnormal (>2× ULN)
- Salmon/bold = severely abnormal (>5× ULN, or absolute eosinophilia >4.0 ×10⁹/L)
- Pale blue = below lower reference limit

**Design principles:**
- Single-page readability is the primary constraint
- No scoring tools embedded (ALDEN, RegiSCAR, Naranjo) — diagnosis precedes chart use
- Primary suspect drug is flagged visually (orange bar, red dashed border) only after physician designation
- The chart is a communication and documentation tool, not a decision algorithm

---

## 10. Limitations and Open Questions

### Clinical Limitations
- NEHR outpatient medication data is incomplete for the reasons described in Section 6
- Without a patient interview, no drug chart is clinically valid
- Latency windows used for flagging are population averages; individual reactions vary
- The chart does not capture dose changes, which can be clinically significant
- Traditional medicine and supplements remain systematically uncaptured

### Technical Limitations (Phase 1)
- Quality of AI output depends on quality and completeness of pasted data
- AI can make extraction errors, particularly with poorly formatted copy-paste
- Not validated prospectively — this is a workflow aid, not a validated clinical instrument

### Open Questions for Future Discussion
1. Should the chart be a formal part of the medical record, or a clinical working document?
2. What is the minimum viable dataset for a retrospective validation study?
3. Is there appetite for a multicentre version (NUHS + SingHealth + NHG) once NGEMR is unified?
4. Should HLA pharmacogenomics results be formally incorporated, and how?
5. What is the pathway for ethics approval for prospective use as part of standard care?


---

## Appendix A: Suggested GitHub Repository Structure

```
dermatology-drug-chart/
│
├── README.md                        ← Project overview and quick start
│
├── docs/
│   ├── PRD.md                       ← This document
│   ├── literature_review.md         ← Full literature review (from Claude)
│   └── clinical_rationale.md        ← Summary for non-dermatologist readers
│
├── mockups/
│   └── drug_chart_example.png       ← Current chart mockup
│
├── prompts/
│   └── PAIR_custom_assistant.md     ← The PAIR system prompt (Section 5.3)
│
├── tools/
│   └── drug_chart_generator.py      ← Python script for chart generation
│
├── epic_integration/
│   ├── fhir_queries.md              ← FHIR resource queries needed
│   └── smart_app_spec.md            ← SMART on FHIR app specification (Phase 2)
│
└── validation/
    └── study_design.md              ← Outline for prospective validation study
```

---

## Appendix B: FHIR Resources Required for Phase 2

These are the specific data fields needed from NGEMR's FHIR API:

```
MedicationRequest (outpatient prescriptions)
  → medication.display (drug name)
  → dosageInstruction.doseAndRate (dose, frequency)
  → authoredOn (prescription date)
  → status (active / completed / stopped)

MedicationAdministration (inpatient administration)
  → medication.display
  → dosage.dose
  → effective[x] (administration date/time)
  → status

Observation (lab results) — filtered by code:
  → 6690-2  WBC (LOINC)
  → 770-8   Neutrophils %
  → 26499-4 Neutrophils absolute
  → 713-8   Eosinophils %
  → 711-2   Eosinophils absolute
  → 777-3   Platelets
  → 1742-6  ALT
  → 1920-8  AST
  → 6768-6  ALP
  → 2324-2  GGT
  → 1975-2  Total Bilirubin
  → 2160-0  Creatinine
  → 33914-3 eGFR
  → 1988-5  CRP
  → 4537-7  ESR
  → 2276-4  Ferritin

(All LOINC codes; Epic's FHIR API supports LOINC-based Observation queries)
```

---

*This is a physician-led innovation initiative. It is not a formally approved clinical tool until prospective validation and institutional endorsement are complete.*
