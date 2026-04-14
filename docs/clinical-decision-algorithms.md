# Clinical Decision Algorithms

This document integrates ECG interpretation with clinical workflows, including ACLS algorithms, chest pain evaluation, syncope workup, and risk stratification. It serves as the bridge between ECG findings and clinical action.

## ACLS Tachycardia Algorithm Integration

When a tachycardia (rate > 100 bpm) is identified, the following algorithm applies. See [Tachycardia](tachycardia.md) for detailed ECG differential diagnosis.

### Unstable Tachycardia

Signs of hemodynamic instability require immediate intervention regardless of rhythm diagnosis:

- Hypotension (SBP < 90 mmHg)
- Altered mental status
- Signs of shock (cool, clammy, mottled skin)
- Ischemic chest pain
- Acute heart failure (pulmonary edema)

**Action**: synchronized cardioversion.

| Rhythm | Initial Energy (Biphasic) |
|--------|--------------------------|
| Narrow regular (SVT, atrial flutter) | 50–100 J |
| Narrow irregular (atrial fibrillation) | 120–200 J |
| Wide regular (VT) | 100 J |
| Wide irregular (polymorphic VT / torsades) | Defibrillation dose (200 J) |

### Stable Tachycardia

If the patient is hemodynamically stable, proceed with rhythm-specific management:

#### Narrow QRS (< 120 ms)

| Rhythm | Management |
|--------|-----------|
| Regular: SVT (AVNRT, AVRT) | Vagal maneuvers → adenosine 6 mg IV → 12 mg IV |
| Regular: atrial flutter | Rate control (diltiazem, beta-blocker) or cardioversion |
| Irregular: atrial fibrillation | Rate control (diltiazem, beta-blocker, or digoxin); assess for anticoagulation |
| Irregular: MAT | Treat underlying cause (hypoxia, COPD, electrolytes); magnesium |

#### Wide QRS (≥ 120 ms)

| Rhythm | Management |
|--------|-----------|
| Regular: monomorphic VT (stable) | Amiodarone 150 mg IV over 10 min; or procainamide |
| Regular: SVT with aberrancy | Treat as SVT if diagnosis is certain; otherwise treat as VT |
| Irregular: polymorphic VT / torsades | IV magnesium 2 g; overdrive pacing; isoproterenol if pause-dependent |
| Irregular: AF with WPW | Avoid AV nodal blockers; procainamide or ibutilide |
| Irregular: AF with BBB | Rate control (treat as narrow-complex AF) |

**Key rule**: when uncertain whether a wide-complex tachycardia is VT or SVT with aberrancy, treat as VT. See [Tachycardia](tachycardia.md) for differentiation criteria (Brugada algorithm, Vereckei criteria).

## ACLS Bradycardia Algorithm Integration

When bradycardia (rate < 60 bpm) with symptoms is identified. See [Bradycardia](bradycardia.md) for detailed ECG analysis.

### Assessment

Determine if symptoms are caused by the bradycardia:

- Hypotension, altered mental status, signs of shock, ischemic chest pain, acute heart failure.

### Treatment Algorithm

```
Symptomatic bradycardia
        │
        ▼
Atropine 1 mg IV (may repeat q3–5 min, max 3 mg)
        │
        ▼ (if atropine ineffective)
        │
   ┌────┴────┐
   ▼         ▼
Dopamine   Transcutaneous
2–20       pacing
mcg/kg/min
   │         │
   └────┬────┘
        ▼
Transvenous pacing (if persistent)
```

### Atropine Limitations

- **Ineffective** in infranodal block (Mobitz II, third-degree with wide escape).
- **Contraindicated** in cardiac transplant patients (denervated heart).
- For infranodal block, proceed directly to pacing.

### Special Considerations

| Cause | Treatment |
|-------|-----------|
| Beta-blocker overdose | Glucagon 3–10 mg IV; high-dose insulin |
| Calcium channel blocker overdose | Calcium chloride 1–2 g IV; high-dose insulin |
| Digoxin toxicity | Digoxin-specific antibody fragments (Digibind/DigiFab) |
| Hyperkalemia | Calcium, insulin/glucose, bicarbonate, kayexalate, dialysis |
| Hypothermia | Active rewarming; avoid atropine if temp < 30°C |

See [PR Interval and AV Blocks](pr-interval-and-av-blocks.md) for AV block classification.

## Cardiac Arrest Rhythms

Four rhythms are encountered in cardiac arrest:

### Shockable Rhythms

| Rhythm | ECG Appearance | Treatment |
|--------|---------------|-----------|
| Ventricular fibrillation (VF) | Chaotic, irregular waveform; no identifiable QRS | Defibrillation 200 J biphasic → CPR → epinephrine/amiodarone |
| Pulseless VT | Organized, wide-complex regular tachycardia | Defibrillation 200 J biphasic → CPR → epinephrine/amiodarone |

### Non-Shockable Rhythms

| Rhythm | ECG Appearance | Treatment |
|--------|---------------|-----------|
| PEA (pulseless electrical activity) | Organized electrical activity without palpable pulse | CPR + epinephrine; identify and treat reversible causes (H's and T's) |
| Asystole | Flat line (confirm in 2 leads; check connections) | CPR + epinephrine; identify and treat reversible causes |

### The H's and T's (Reversible Causes)

| H's | T's |
|-----|-----|
| Hypovolemia | Tension pneumothorax |
| Hypoxia | Tamponade (cardiac) |
| Hydrogen ion (acidosis) | Toxins |
| Hypo/hyperkalemia | Thrombosis (pulmonary) |
| Hypothermia | Thrombosis (coronary) |

### Differentiating VF from Artifact

VF must be confirmed in at least 2 leads. Fine VF can resemble asystole — increase gain. Loose electrode artifact can mimic VF — check the patient's pulse and electrode connections. See [Artifacts and Troubleshooting](artifacts-and-troubleshooting.md).

## Chest Pain Evaluation Workflow

### Initial ECG Assessment

An ECG should be obtained within **10 minutes** of presentation for any patient with chest pain.

```
Chest Pain + ECG
      │
      ├──→ STEMI criteria met → Activate cath lab
      │
      ├──→ New LBBB (consider STEMI-equivalent) → Apply Sgarbossa criteria
      │
      ├──→ ST depression / T-wave inversion → ACS pathway (NSTEMI/UA)
      │
      ├──→ Diffuse ST elevation + PR depression → Consider pericarditis
      │
      ├──→ Normal ECG → Serial ECGs + troponins (does not exclude ACS)
      │
      └──→ Other findings → Evaluate for PE, aortic dissection, etc.
```

### STEMI Criteria

ST elevation measured at the J-point:

| Criteria | Leads |
|----------|-------|
| ≥ 1 mm in 2 contiguous limb leads | II/III/aVF, I/aVL |
| ≥ 2 mm in 2 contiguous precordial leads (men ≥ 40) | V1–V6 |
| ≥ 2.5 mm in V2–V3 (men < 40) | V2, V3 |
| ≥ 1.5 mm in V2–V3 (women) | V2, V3 |

See [STEMI Localization](stemi-localization.md) for territory mapping and reciprocal changes.

### STEMI Equivalents

- New LBBB with appropriate clinical presentation (use Sgarbossa criteria).
- De Winter T waves (upsloping ST depression + hyperacute T waves in precordial leads).
- Wellens' syndrome (biphasic or deeply inverted T waves in V2–V3 in pain-free interval).
- Isolated posterior STEMI (ST depression V1–V3; confirm with posterior leads V7–V9).
- ST elevation in aVR with diffuse ST depression (left main or severe 3-vessel disease).

### When the Initial ECG Is Normal

- A normal ECG does **not** exclude ACS.
- Repeat ECG at 15–30 minute intervals if symptoms persist.
- Obtain serial troponins (0h, 3h, 6h or high-sensitivity 0h/1h protocol).
- Consider additional leads (V7–V9, V4R) if clinical suspicion remains high.

## Syncope Evaluation and ECG

ECG is mandatory in the evaluation of syncope to screen for cardiac causes:

### High-Risk ECG Findings in Syncope

| Finding | Possible Diagnosis |
|---------|-------------------|
| Bifascicular block (RBBB + LAFB or LPFB) | Risk of intermittent complete heart block |
| Mobitz II or third-degree AV block | Cardiogenic syncope |
| Sinus pause > 3 seconds | Sick sinus syndrome |
| Long QT (QTc > 500 ms) | Risk of torsades de pointes |
| Short QT (QTc < 340 ms) | Short QT syndrome |
| Brugada pattern | Brugada syndrome |
| Epsilon wave, T-wave inversion V1–V3 | ARVC |
| Pre-excitation (WPW) | Risk of rapid AF over accessory pathway |
| Pathological Q waves | Prior MI with risk of VT |
| Hypertrophic cardiomyopathy pattern | LVH with repolarization abnormalities |

See [Special Patterns](special-patterns.md) for diagnostic criteria.

### Low-Risk ECG Features

- Normal sinus rhythm with no conduction disease.
- Normal intervals, axis, and morphology.
- Absence of all high-risk features above.

## Pre-Operative ECG Screening

### When to Obtain a Pre-Operative ECG

Guidelines vary, but generally recommended for:

| Indication | Rationale |
|-----------|-----------|
| Known cardiovascular disease | Baseline for perioperative comparison |
| Age > 65 (for intermediate/high-risk surgery) | Higher prevalence of silent ischemia and conduction disease |
| Symptoms (chest pain, dyspnea, syncope) | Evaluate for cardiac cause |
| High-risk surgery (cardiac, vascular, thoracic) | Baseline reference |
| Medications affecting conduction (digoxin, antiarrhythmics) | Identify drug effects |

### Pre-Operative ECG Red Flags

- Active ischemia (ST changes, new Q waves) → cardiology consultation before elective surgery.
- High-grade AV block → may require temporary pacing.
- Long QT → avoid QT-prolonging anesthetic agents.
- Uncontrolled tachyarrhythmia → rate or rhythm control before surgery.

## Risk Stratification Using ECG

### Acute Coronary Syndrome

| ECG Finding | Risk Level | Implication |
|------------|-----------|------------|
| STEMI | Highest | Emergent reperfusion |
| ST depression ≥ 2 mm | High | Early invasive strategy |
| Dynamic ST-T changes | High | Recurrent ischemia |
| T-wave inversion (deep, symmetric) | Intermediate | Consider early invasive strategy |
| Normal or non-diagnostic | Lower (but not zero) | Serial ECGs + troponins |

### Pulmonary Embolism

ECG findings supporting PE diagnosis (none are sensitive or specific alone):

- Sinus tachycardia (most common).
- S1Q3T3 pattern (deep S in I, Q in III, inverted T in III).
- Right axis deviation.
- RBBB (new).
- T-wave inversion in V1–V4 (right heart strain).
- Atrial fibrillation (new onset).

### Heart Failure

- LVH with strain pattern suggests systolic HF with concentric hypertrophy.
- LBBB (QRS > 150 ms) identifies patients who may benefit from CRT — see [Paced Rhythms](paced-rhythms.md).
- Low voltage may indicate dilated cardiomyopathy or pericardial effusion.
- Atrial fibrillation is both a cause and consequence of HF.

## When to Obtain Additional Leads

### Right-Sided Leads (V3R–V6R)

| Indication | Rationale |
|-----------|-----------|
| Inferior STEMI (ST elevation in II, III, aVF) | Detect RV infarction (ST elevation in V4R) |
| Hypotension with inferior MI | RV involvement changes management (volume loading, avoid nitroglycerin) |
| Suspected dextrocardia | Right-sided leads show normal R-wave progression |

### Posterior Leads (V7–V9)

| Indication | Rationale |
|-----------|-----------|
| ST depression in V1–V3 without anterior ST elevation | May represent isolated posterior STEMI |
| Suspected circumflex occlusion | Posterior territory not well seen on standard 12-lead |
| Dominant R wave in V1 with chest pain | May be posterior Q-wave equivalent |

ST elevation ≥ 0.5 mm in V7–V9 is diagnostic of posterior STEMI.

### High Lateral Leads

- Leads placed one interspace higher than standard V5–V6 may detect high lateral ischemia not visible on standard leads.

## Serial ECG Monitoring Indications

| Clinical Scenario | Frequency | Rationale |
|------------------|-----------|-----------|
| Chest pain with non-diagnostic initial ECG | Every 15–30 minutes | Detect evolving STEMI |
| Post-thrombolysis / post-PCI | At reperfusion, then serially | Confirm reperfusion, detect re-occlusion |
| Acute drug overdose (TCA, antiarrhythmics) | Continuous or q1–2 hours | Monitor QRS widening, QT prolongation |
| Hyperkalemia during treatment | After each intervention | Track QRS narrowing, T-wave normalization |
| New arrhythmia | Continuous monitoring | Detect recurrence or degeneration |
| Syncope evaluation (inpatient) | Continuous telemetry | Capture intermittent arrhythmia |
| Post-cardiac arrest | Continuous | Detect re-arrest, evolving STEMI |

## Integration with the Decision Tree

This clinical algorithms document connects ECG findings to clinical action:

1. **Identify the ECG finding** using the [Systematic Interpretation Approach](systematic-interpretation-approach.md).
2. **Classify the urgency**: unstable (immediate intervention) vs. stable (algorithm-guided management).
3. **Apply the appropriate clinical algorithm** from this document.
4. **Obtain additional data** as needed: additional leads, serial ECGs, troponins, echocardiography.
5. **Reassess**: repeat ECG interpretation after interventions to confirm response.

## Key Takeaways

1. Unstable tachycardia and symptomatic bradycardia require immediate intervention per ACLS algorithms.
2. In wide-complex tachycardia of uncertain origin, treat as VT.
3. Obtain an ECG within 10 minutes for all chest pain presentations; a normal ECG does not exclude ACS.
4. Know the STEMI equivalents: new LBBB, de Winter pattern, Wellens' syndrome, posterior MI, aVR elevation.
5. ECG is mandatory in syncope evaluation; multiple high-risk patterns warrant urgent workup.
6. Use right-sided and posterior leads when standard 12-lead findings are inconclusive but clinical suspicion is high.
7. Serial ECG monitoring is essential in evolving clinical scenarios.
