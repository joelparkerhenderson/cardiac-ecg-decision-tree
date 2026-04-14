# Cardiac ECG Decision Tree

A comprehensive, structured decision tree for interpreting 12-lead electrocardiograms (ECGs/EKGs). This repository provides a systematic, step-by-step algorithmic approach used in clinical cardiology and emergency medicine to analyze ECG tracings and reach diagnostic conclusions.

## Contents

- [Overview](#overview)
- [Decision Tree Steps](#decision-tree-steps)
- [Diagrams](#diagrams)
- [Documentation](#documentation)
- [Diagnostic Endpoints](#diagnostic-endpoints)
- [Quick Reference](#quick-reference)
- [Repository Structure](#repository-structure)
- [How to Use This Resource](#how-to-use-this-resource)
- [Rendering Diagrams](#rendering-diagrams)
- [Disclaimer](#disclaimer)

## Overview

An ECG decision tree is a standardized method for interpreting electrocardiograms by sequentially evaluating key parameters — rate, rhythm, waveform morphology, intervals, axis, and segment changes — to identify cardiac pathologies including arrhythmias, conduction disorders, ischemia, infarction, and structural abnormalities.

This project includes:

- **PlantUML decision tree diagrams** — 13 individual step diagrams plus rendered PNGs covering 60+ diagnostic endpoints
- **Comprehensive clinical documentation** — 21 doc files (~5,800 lines) with clinical criteria, differential diagnosis tables, decision algorithms, clinical pearls, and guideline references
- **Quick-reference tables** — Normal values, lead territories, diagnostic criteria, electrolyte signatures, and medication effects

## Decision Tree Steps

The systematic ECG interpretation follows 8 sequential steps, plus specialized sub-trees:

### Main Interpretation Flow

| Step | Parameter | Key Decisions | Documentation |
|------|-----------|---------------|---------------|
| 1 | **Rate** | Bradycardia (<60) / Normal (60–100) / Tachycardia (>100) | [docs/rate-and-rhythm.md](docs/rate-and-rhythm.md) |
| 2 | **Rhythm** | Regular / Regularly irregular / Irregularly irregular | [docs/rate-and-rhythm.md](docs/rate-and-rhythm.md) |
| 3 | **P-Wave Morphology** | Present/absent, shape, atrial enlargement | [docs/p-wave-morphology.md](docs/p-wave-morphology.md) |
| 4A | **PR Interval** | Normal / Short (WPW) / Prolonged (AV blocks) | [docs/pr-interval-and-av-blocks.md](docs/pr-interval-and-av-blocks.md) |
| 4B | **QRS Duration** | Narrow / Wide (bundle branch blocks) | [docs/qrs-complex.md](docs/qrs-complex.md) |
| 4C | **QT/QTc Interval** | Normal / Prolonged / Short | [docs/qt-interval.md](docs/qt-interval.md) |
| 5 | **Axis** | Normal / LAD / RAD / Extreme | [docs/axis-determination.md](docs/axis-determination.md) |
| 6 | **QRS Morphology & Voltage** | Hypertrophy, Q waves, R-wave progression | [docs/qrs-voltage-and-morphology.md](docs/qrs-voltage-and-morphology.md) |
| 7 | **ST Segment** | Elevation (STEMI) / Depression (ischemia) | [docs/st-segment.md](docs/st-segment.md) |
| 8 | **T-Wave & U-Wave** | Inversions, hyperacute, peaked, flattened | [docs/t-wave-and-u-wave.md](docs/t-wave-and-u-wave.md) |

### Sub-trees

| Sub-tree | Scope | Documentation |
|----------|-------|---------------|
| **Tachycardia** | Narrow vs. wide complex, SVT vs VT, Brugada algorithm, Vereckei algorithm | [docs/tachycardia.md](docs/tachycardia.md) |
| **Bradycardia** | Sinus bradycardia, AV blocks, escape rhythms, ACLS algorithm | [docs/bradycardia.md](docs/bradycardia.md) |
| **Special Patterns** | PE, tamponade, hypothermia, electrolytes, drug effects, Takotsubo, athlete's heart | [docs/special-patterns.md](docs/special-patterns.md) |

### Interpretation Flow Summary

```
Start
  │
  ├─ Step 1: Rate ─── <60 bpm ──────────── Bradycardia Sub-tree
  │                 ├─ 60-100 bpm ────────── Continue
  │                 └─ >100 bpm ──────────── Tachycardia Sub-tree
  │
  ├─ Step 2: Rhythm ── Regular ───────────── Continue to P-wave analysis
  │                  ├─ Regularly irregular ── Grouped beating (Wenckebach, flutter)
  │                  └─ Irregularly irregular ─ AF, MAT, frequent ectopy
  │
  ├─ Step 3: P-Wave Morphology ──── Present/absent, shape, enlargement
  ├─ Step 4A: PR Interval ─────── Normal / Short (WPW) / Prolonged (AV blocks)
  ├─ Step 4B: QRS Duration ────── Narrow / Wide (BBB, ventricular)
  ├─ Step 4C: QT/QTc ──────────── Normal / Prolonged / Short
  ├─ Step 5: Axis ──────────────── Normal / LAD / RAD / Extreme
  ├─ Step 6: Voltage & Morphology ─ LVH, RVH, Q waves, R-wave progression
  ├─ Step 7: ST Segment ────────── Elevation (STEMI) / Depression (ischemia)
  ├─ Step 8: T-Wave & U-Wave ──── Inversions, hyperacute, peaked, flattened
  │
  └─ Special Patterns ──────────── Recognize at any step (PE, tamponade,
                                    hypothermia, electrolytes, drug effects)
```

## Diagrams

### Individual Step Diagrams

Each interpretation step and sub-tree has its own PlantUML diagram with a pre-rendered PNG in the [`diagrams/`](diagrams/) directory:

| Diagram | PlantUML Source | Rendered PNG |
|---------|----------------|--------------|
| Step 1: Rate | [step-1-rate.plantuml](diagrams/step-1-rate.plantuml) | [step-1-rate.png](diagrams/step-1-rate.png) |
| Step 2: Rhythm | [step-2-rhythm.plantuml](diagrams/step-2-rhythm.plantuml) | [step-2-rhythm.png](diagrams/step-2-rhythm.png) |
| Step 3: P-Wave Morphology | [step-3-p-wave-morphology.plantuml](diagrams/step-3-p-wave-morphology.plantuml) | [step-3-p-wave-morphology.png](diagrams/step-3-p-wave-morphology.png) |
| Step 4A: PR Interval | [step-4a-pr-interval.plantuml](diagrams/step-4a-pr-interval.plantuml) | [step-4a-pr-interval.png](diagrams/step-4a-pr-interval.png) |
| Step 4B: QRS Duration | [step-4b-qrs-duration.plantuml](diagrams/step-4b-qrs-duration.plantuml) | [step-4b-qrs-duration.png](diagrams/step-4b-qrs-duration.png) |
| Step 4C: QT/QTc Interval | [step-4c.plantuml](diagrams/step-4c.plantuml) | [step-4c.png](diagrams/step-4c.png) |
| Step 5: Axis | [step-5-axis.plantuml](diagrams/step-5-axis.plantuml) | [step-5-axis.png](diagrams/step-5-axis.png) |
| Step 6: QRS Morphology & Voltage | [step-6-qrs-morphology-and-voltage.plantuml](diagrams/step-6-qrs-morphology-and-voltage.plantuml) | [step-6-qrs-morphology-and-voltage.png](diagrams/step-6-qrs-morphology-and-voltage.png) |
| Step 7: ST Segment | [step-7-st-segment.plantuml](diagrams/step-7-st-segment.plantuml) | [step-7-st-segment.png](diagrams/step-7-st-segment.png) |
| Step 8: T-Wave & U-Wave | [step-8-t-wave-and-u-wave.plantuml](diagrams/step-8-t-wave-and-u-wave.plantuml) | [step-8-t-wave-and-u-wave.png](diagrams/step-8-t-wave-and-u-wave.png) |
| Tachycardia Sub-tree | [tachycardia-subtree.plantuml](diagrams/tachycardia-subtree.plantuml) | [tachycardia-subtree.png](diagrams/tachycardia-subtree.png) |
| Bradycardia Sub-tree | [bradycardia-subtree.plantuml](diagrams/bradycardia-subtree.plantuml) | [bradycardia-subtree.png](diagrams/bradycardia-subtree.png) |
| Special Patterns | [special-patterns-at-any-step.plantuml](diagrams/special-patterns-at-any-step.plantuml) | [special-patterns-at-any-step.png](diagrams/special-patterns-at-any-step.png) |

### Color Coding

The diagrams use consistent color coding across all steps:

| Color | Category | Examples |
|-------|----------|----------|
| Red | STEMI / acute life-threatening emergencies | Anterior STEMI, left main disease |
| LightCoral | Arrhythmias and conduction blocks | AF, VT, AV blocks, junctional rhythms |
| Orange | Prior MI, ischemia, NSTEMI | Pathological Q waves, ST depression, Wellens |
| Wheat | Hypertrophy and enlargement | LVH, RVH, LAE, RAE |
| Khaki | Bundle branch blocks | RBBB, LBBB, bifascicular, trifascicular |
| Plum | Syndromes and channelopathies | Brugada, WPW, ARVC, Long QT, PE |
| Thistle | Pericardial disease | Acute pericarditis |
| LightBlue | Differential diagnosis considerations | Broad differentials requiring clinical correlation |
| LightGreen | Normal / benign findings | Normal ECG, benign early repolarization |

## Documentation

Comprehensive clinical documentation is in the [`docs/`](docs/) directory (21 files, ~5,800 lines total).

### Core Interpretation Steps

| Document | Description | Key Topics |
|----------|-------------|------------|
| [ECG Fundamentals](docs/ecg-fundamentals.md) | 12-lead system, PQRST physiology | Lead placement, conduction system, Einthoven's triangle |
| [Systematic Interpretation Approach](docs/systematic-interpretation-approach.md) | How to use the 8-step method | Step connections, pitfalls, reporting standards |
| [Rate and Rhythm](docs/rate-and-rhythm.md) | Heart rate calculation, rhythm classification | 300/1500/6-second methods, special populations, sinus arrhythmia |
| [P-Wave Morphology](docs/p-wave-morphology.md) | P-wave analysis, atrial enlargement | LAE/RAE criteria, ectopic atrial rhythms, P-wave axis |
| [PR Interval and AV Blocks](docs/pr-interval-and-av-blocks.md) | AV conduction, AV block classification | WPW, Lyme carditis, drug-induced blocks, EPS indications |
| [QRS Complex](docs/qrs-complex.md) | Duration, bundle branch blocks | RBBB vs LBBB, fascicular blocks, Ashman phenomenon |
| [QT Interval](docs/qt-interval.md) | QTc calculation, long/short QT | Drug tables, LQTS types, monitoring protocols, Torsades risk |
| [Axis Determination](docs/axis-determination.md) | Quadrant method, axis deviations | LAFB/LPFB algorithms, pediatric axis, pregnancy |
| [QRS Voltage and Morphology](docs/qrs-voltage-and-morphology.md) | Hypertrophy criteria, Q waves | Romhilt-Estes scoring, pseudo-infarct patterns, R-wave progression |
| [ST Segment](docs/st-segment.md) | STEMI, ischemia, ST mimics | Sgarbossa/Smith criteria, Takotsubo, cocaine, Type 1 vs Type 2 MI |
| [T-Wave and U-Wave](docs/t-wave-and-u-wave.md) | T-wave inversions, hyperacute T | Wellens algorithm, de Winter, cardiac memory, pseudonormalization |

### Sub-trees and Special Topics

| Document | Description | Key Topics |
|----------|-------------|------------|
| [Tachycardia](docs/tachycardia.md) | Narrow/wide complex tachycardia | Brugada algorithm, Vereckei algorithm, adenosine use, cardioversion, AF rate vs rhythm control |
| [Bradycardia](docs/bradycardia.md) | Sinus brady, escape rhythms | ACLS algorithm, chronotropic incompetence, pacemaker indications (ACC/AHA), post-transplant |
| [Special Patterns](docs/special-patterns.md) | Cross-cutting ECG findings | PE, tamponade, pericarditis stages, hyperkalemia progression, digoxin toxicity, Takotsubo, athlete's heart, early repolarization risk, COVID-19 |
| [STEMI Localization](docs/stemi-localization.md) | Coronary territories, culprit artery ID | Wraparound LAD, de Winter pattern, Wellens as pre-STEMI, left main equivalents, supply vs demand ischemia |

### Reference and Specialized Topics

| Document | Description | Key Topics |
|----------|-------------|------------|
| [Normal Values Reference](docs/normal-values-reference.md) | Quick-reference tables | Age-adjusted values, gender differences, athlete variants, medication effects, red flags |
| [Paced Rhythms](docs/paced-rhythms.md) | Pacemaker ECG interpretation | AAI/VVI/DDD/CRT modes, malfunction patterns, Sgarbossa in paced rhythms |
| [Artifacts and Troubleshooting](docs/artifacts-and-troubleshooting.md) | ECG artifacts and technical issues | Baseline wander, AC interference, lead misplacement patterns, troubleshooting checklist |
| [Pediatric ECG](docs/pediatric-ecg.md) | Age-related interpretation | Neonatal RV dominance, age-adjusted normals, congenital heart disease patterns |
| [Clinical Decision Algorithms](docs/clinical-decision-algorithms.md) | ACLS integration, clinical workflows | Cardiac arrest rhythms, chest pain evaluation, syncope workup, pre-op screening |
| [Glossary](docs/glossary.md) | A-Z ECG terminology | Definitions of all terms, abbreviations, and concepts |

### Documentation Features

Every doc file includes:

- **Normal values and criteria** — Evidence-based diagnostic thresholds
- **Decision tree logic** — Step-by-step algorithmic branching
- **Differential diagnosis tables** — Comprehensive differentials with distinguishing features
- **Clinical pearls** — 5-8 practical tips per topic from clinical practice
- **Red flags** — Dangerous findings requiring immediate action
- **Cross-references** — Links to related docs for integrated interpretation
- **References** — ACC/AHA, ESC, and key guideline citations

## Diagnostic Endpoints

The decision tree covers 60+ diagnoses across these categories:

### Rhythm Disorders

Sinus tachycardia, sinus bradycardia, sinus arrhythmia, sinus arrest, sick sinus syndrome (tachy-brady), atrial fibrillation, atrial flutter (2:1, 3:1, 4:1, variable), AVNRT (typical/atypical), AVRT (orthodromic/antidromic), focal atrial tachycardia, multifocal atrial tachycardia (MAT), wandering atrial pacemaker, junctional rhythm, accelerated junctional rhythm, junctional tachycardia, monomorphic VT, polymorphic VT, Torsades de Pointes, ventricular fibrillation, idioventricular rhythm, accelerated idioventricular rhythm (AIVR), asystole

### Conduction Disorders

First-degree AV block, second-degree AV block (Mobitz Type I / Wenckebach, Mobitz Type II), 2:1 AV block, high-grade AV block, third-degree (complete) AV block, RBBB, LBBB, incomplete RBBB, incomplete LBBB, LAFB, LPFB, bifascicular block (RBBB+LAFB, RBBB+LPFB), trifascicular block, WPW / pre-excitation, SA exit block

### Ischemia and Infarction

Anterior STEMI (LAD), inferior STEMI (RCA/LCx), lateral STEMI (LCx), posterior STEMI, RV infarction (proximal RCA), extensive anterior STEMI (proximal LAD), NSTEMI, Wellens syndrome (Type A/B), de Winter T-wave pattern, left main / three-vessel disease, prior MI (Q waves), LV aneurysm

### Structural Abnormalities

LVH (with/without strain), RVH (with/without strain), left atrial enlargement, right atrial enlargement, biatrial enlargement, hypertrophic cardiomyopathy, dilated cardiomyopathy, ARVC

### Pericardial Disease

Acute pericarditis (4 stages), pericardial effusion, cardiac tamponade

### Syndromes and Channelopathies

Brugada syndrome (Type 1/2), Long QT syndrome (LQTS 1/2/3), Short QT syndrome, WPW syndrome

### Systemic and Metabolic

Acute pulmonary embolism, hypothermia (Osborn waves), hyperkalemia (all stages), hypokalemia, hypercalcemia, hypocalcemia, hypomagnesemia, digoxin effect, digoxin toxicity, sodium channel blocker toxicity (TCA, flecainide), Takotsubo cardiomyopathy, benign early repolarization

## Quick Reference

### Normal ECG Values

| Parameter | Normal Value |
|-----------|-------------|
| Heart rate | 60–100 bpm |
| P-wave duration | < 120 ms |
| P-wave amplitude | < 2.5 mm (lead II) |
| PR interval | 120–200 ms |
| QRS duration | 60–100 ms |
| QTc (males) | ≤ 450 ms |
| QTc (females) | ≤ 460 ms |
| QRS axis | −30° to +90° |

### Lead Territories

| Territory | Leads | Coronary Artery |
|-----------|-------|----------------|
| Septal | V1–V2 | LAD (septal perforators) |
| Anterior | V3–V4 | LAD |
| Lateral | I, aVL, V5–V6 | LCx |
| Inferior | II, III, aVF | RCA (85%) or LCx (15%) |
| Posterior | V7–V9 | RCA or LCx |
| Right ventricle | V3R–V6R | Proximal RCA |

### Emergency Red Flags

| Finding | Immediate Concern | Action |
|---------|------------------|--------|
| ST elevation + reciprocal depression | STEMI | Activate cath lab |
| QTc > 500 ms | Torsades de Pointes risk | Stop offending drugs, check electrolytes, telemetry |
| Wide QRS + tachycardia | VT until proven otherwise | Prepare for cardioversion |
| Complete heart block + wide QRS escape | Infranodal block, asystole risk | Temporary pacing |
| Peaked T + wide QRS + absent P | Severe hyperkalemia | IV calcium, insulin/glucose |
| Low voltage + electrical alternans | Tamponade | Emergent echocardiography |
| New LBBB + chest pain | STEMI equivalent | Sgarbossa criteria, consider cath lab |

## Repository Structure

```
cardiac-ecg-decision-tree/
├── README.md                          # This file
├── CLAUDE.md                          # AI assistant project context
├── AGENTS.md                          # AI agent instructions
├── index.md                           # Brief project summary
│
├── diagrams/                          # PlantUML diagrams + rendered PNGs
│   ├── step-1-rate.plantuml           # Step 1: Heart rate assessment
│   ├── step-1-rate.png
│   ├── step-2-rhythm.plantuml         # Step 2: Rhythm regularity
│   ├── step-2-rhythm.png
│   ├── step-3-p-wave-morphology.plantuml
│   ├── step-3-p-wave-morphology.png
│   ├── step-4a-pr-interval.plantuml
│   ├── step-4a-pr-interval.png
│   ├── step-4b-qrs-duration.plantuml
│   ├── step-4b-qrs-duration.png
│   ├── step-4c.plantuml              # Step 4C: QT/QTc interval
│   ├── step-4c.png
│   ├── step-5-axis.plantuml
│   ├── step-5-axis.png
│   ├── step-6-qrs-morphology-and-voltage.plantuml
│   ├── step-6-qrs-morphology-and-voltage.png
│   ├── step-7-st-segment.plantuml
│   ├── step-7-st-segment.png
│   ├── step-8-t-wave-and-u-wave.plantuml
│   ├── step-8-t-wave-and-u-wave.png
│   ├── tachycardia-subtree.plantuml
│   ├── tachycardia-subtree.png
│   ├── bradycardia-subtree.plantuml
│   ├── bradycardia-subtree.png
│   ├── special-patterns-at-any-step.plantuml
│   └── special-patterns-at-any-step.png
│
└── docs/                              # Comprehensive clinical documentation
    ├── ecg-fundamentals.md            # 12-lead system, PQRST, conduction
    ├── systematic-interpretation-approach.md
    ├── rate-and-rhythm.md
    ├── p-wave-morphology.md
    ├── pr-interval-and-av-blocks.md
    ├── qrs-complex.md
    ├── qt-interval.md
    ├── axis-determination.md
    ├── qrs-voltage-and-morphology.md
    ├── st-segment.md
    ├── t-wave-and-u-wave.md
    ├── tachycardia.md
    ├── bradycardia.md
    ├── special-patterns.md
    ├── stemi-localization.md
    ├── normal-values-reference.md
    ├── paced-rhythms.md
    ├── artifacts-and-troubleshooting.md
    ├── pediatric-ecg.md
    ├── clinical-decision-algorithms.md
    └── glossary.md
```

## How to Use This Resource

### For Systematic ECG Interpretation

1. Start with [ECG Fundamentals](docs/ecg-fundamentals.md) if you need background on the 12-lead system.
2. Follow the [Systematic Interpretation Approach](docs/systematic-interpretation-approach.md) for the overall method.
3. Work through each step sequentially, using the corresponding docs for criteria and differentials.
4. Branch to sub-trees (tachycardia, bradycardia) as indicated by rate assessment.
5. Check [Special Patterns](docs/special-patterns.md) for cross-cutting findings at any point.
6. Use [Normal Values Reference](docs/normal-values-reference.md) as a quick lookup during interpretation.

### For Specific Topics

- **"Is this VT or SVT?"** — [Tachycardia](docs/tachycardia.md) (Brugada and Vereckei algorithms)
- **"Is this a STEMI?"** — [ST Segment](docs/st-segment.md) and [STEMI Localization](docs/stemi-localization.md)
- **"What's causing the wide QRS?"** — [QRS Complex](docs/qrs-complex.md)
- **"Is the QT prolonged and what do I do?"** — [QT Interval](docs/qt-interval.md)
- **"What does this paced rhythm mean?"** — [Paced Rhythms](docs/paced-rhythms.md)
- **"Is this artifact or pathology?"** — [Artifacts and Troubleshooting](docs/artifacts-and-troubleshooting.md)
- **"Is this normal for a child?"** — [Pediatric ECG](docs/pediatric-ecg.md)

### For Quick Reference

- **Normal values** — [Normal Values Reference](docs/normal-values-reference.md)
- **Term definitions** — [Glossary](docs/glossary.md)
- **Drug effects on ECG** — [Normal Values Reference](docs/normal-values-reference.md) (medication table) and [QT Interval](docs/qt-interval.md) (QT drugs)

## Rendering Diagrams

The PlantUML diagram sources are in `diagrams/*.plantuml`. Pre-rendered PNGs are included. To re-render:

```sh
# Using PlantUML CLI (render all diagrams)
plantuml diagrams/*.plantuml

# Using Docker
docker run -v $(pwd)/diagrams:/data plantuml/plantuml /data/*.plantuml

# Single diagram
plantuml diagrams/step-7-st-segment.plantuml

# Online: paste .plantuml content at https://www.plantuml.com/plantuml/uml
```

## Disclaimer

This decision tree is intended for **educational and reference purposes only**. It is not a substitute for clinical judgment, formal medical training, or direct patient care by qualified healthcare professionals. Always correlate ECG findings with patient history, physical examination, and clinical context. Clinical decisions should be guided by current ACC/AHA/ESC guidelines and institutional protocols.
