# QT Interval

The QT interval represents the total duration of ventricular depolarization and repolarization — from the beginning of the QRS complex to the end of the T wave. Abnormalities of the QT interval carry significant arrhythmia risk.

## Normal Values

| Parameter | Value |
|-----------|-------|
| QT interval | Varies with heart rate (longer at slower rates) |
| QTc (corrected) — Males | ≤ 450 ms |
| QTc (corrected) — Females | ≤ 460 ms |
| Borderline prolonged | 450–470 ms (males), 460–480 ms (females) |
| Prolonged | > 470 ms (males), > 480 ms (females) |
| High risk | > 500 ms |
| Short QT | < 320 ms |

## QTc Correction Formulas

The QT interval must be corrected for heart rate because it naturally shortens with faster rates.

**Bazett formula (most widely used):**
```
QTc = QT / √RR (in seconds)
```

**Fridericia formula (more accurate at extreme heart rates):**
```
QTc = QT / ∛RR (in seconds)
```

**Practical tips:**
- Measure QT from the earliest QRS onset to the end of the T wave
- Use leads II or V5–V6 (where the T wave is usually most clearly defined)
- If a U wave is present, measure to the nadir between the T and U waves, not to the end of the U wave
- At a heart rate of 60 bpm, QT = QTc (since RR = 1 second)

## Prolonged QTc

### Causes

#### Congenital Long QT Syndromes (LQTS)

| Type | Gene | Channel | ECG Pattern | Triggers |
|------|------|---------|-------------|----------|
| LQTS 1 | KCNQ1 | IKs (K+ loss of function) | Broad-based T waves | Exercise (especially swimming) |
| LQTS 2 | KCNH2 (HERG) | IKr (K+ loss of function) | Low-amplitude, notched T waves | Emotional stress, sudden auditory stimuli |
| LQTS 3 | SCN5A | INa (Na+ gain of function) | Late-onset peaked T waves, long ST segment | Rest, sleep |

#### Acquired Causes

**Medications (common culprits):**
- Antiarrhythmics: sotalol, amiodarone, procainamide, quinidine, dofetilide
- Antibiotics: macrolides (azithromycin, erythromycin), fluoroquinolones (levofloxacin, moxifloxacin)
- Antipsychotics: haloperidol, quetiapine, ziprasidone
- Antidepressants: citalopram, escitalopram (at high doses)
- Antiemetics: ondansetron, droperidol
- Antifungals: fluconazole
- Methadone

**Electrolyte abnormalities:**
- Hypokalemia
- Hypomagnesemia
- Hypocalcemia

**Other causes:**
- Myocardial ischemia
- Intracranial pathology (subarachnoid hemorrhage)
- Hypothermia
- Hypothyroidism
- Bradycardia
- Malnutrition / anorexia nervosa

### Risk of Torsades de Pointes

| QTc | Risk Level |
|-----|-----------|
| < 470 ms | Low risk |
| 470–500 ms | Moderate risk |
| > 500 ms | High risk — Torsades de Pointes likely |

**Torsades de Pointes** is a polymorphic ventricular tachycardia occurring in the setting of prolonged QT. The QRS complexes appear to "twist" around the baseline. It is life-threatening and can degenerate to ventricular fibrillation.

**Treatment:** IV magnesium, isoproterenol or temporary overdrive pacing (to shorten QT), withdraw offending drugs, correct electrolytes.

## Short QTc

### Causes

| Cause | Mechanism |
|-------|-----------|
| Hypercalcemia | Shortened ST segment (phase 2 shortening) |
| Digoxin effect | Accelerated repolarization |
| Short QT Syndrome | Congenital ion channelopathy (rare) |
| Acidosis | |
| Hyperthermia | |

### Short QT Syndrome

- Congenital disorder with QTc < 320 ms
- Associated with atrial fibrillation, syncope, and sudden cardiac death
- Tall, peaked, symmetric T waves
- Very rare; may require ICD implantation

## Key Points

- Always correct QT for heart rate — an uncorrected QT is unreliable for clinical decisions.
- QTc > 500 ms is a critical value that requires immediate action: review medications, check electrolytes, and consider telemetry monitoring.
- Multiple QT-prolonging factors are additive — a patient on a QT-prolonging drug who develops hypokalemia is at much higher risk than either factor alone.
- LBBB and ventricular pacing make QT assessment unreliable since they alter depolarization and repolarization patterns.
- When in doubt, the Fridericia formula is preferred over Bazett at heart rates < 50 or > 90 bpm.

## Comprehensive Drug Interaction Tables for QT Prolongation

### High-Risk QT-Prolonging Drugs (Risk of Torsades de Pointes)

| Drug Class | Specific Drugs | Degree of QT Prolongation | Notes |
|-----------|---------------|--------------------------|-------|
| **Class III antiarrhythmics** | Sotalol, dofetilide, ibutilide | High | Dose-dependent; monitor QTc before each dose adjustment |
| **Class IA antiarrhythmics** | Quinidine, procainamide, disopyramide | High | Quinidine can cause TdP even at therapeutic levels |
| **Antipsychotics** | Thioridazine, haloperidol IV, droperidol | High | IV haloperidol higher risk than oral |
| **Antibiotics** | Erythromycin IV, pentamidine | High | Erythromycin especially with CYP3A4 inhibitors |
| **Antimalarials** | Chloroquine, hydroxychloroquine (high dose) | Moderate-High | Risk compounded in acute illness |
| **Methadone** | Methadone | High | Risk increases above 100 mg/day; ECG monitoring recommended |

### Moderate-Risk QT-Prolonging Drugs

| Drug Class | Specific Drugs | Notes |
|-----------|---------------|-------|
| **SSRI antidepressants** | Citalopram, escitalopram | FDA limit: citalopram max 40 mg (20 mg in elderly) |
| **Fluoroquinolones** | Moxifloxacin > levofloxacin > ciprofloxacin | Moxifloxacin highest risk among fluoroquinolones |
| **Macrolides** | Azithromycin, clarithromycin | Azithromycin less risk than erythromycin but still significant |
| **Antifungals** | Fluconazole, voriconazole | Risk increases with dose and CYP2C19 inhibition |
| **Antiemetics** | Ondansetron (high dose), domperidone | Single-dose ondansetron 4 mg is relatively safe |
| **Atypical antipsychotics** | Ziprasidone, quetiapine | Ziprasidone highest risk among atypicals |
| **Other** | Amiodarone, ranolazine | Amiodarone prolongs QT but TdP is rare (< 1%) |

### Dangerous Drug Combinations

| Combination | Risk | Mechanism |
|------------|------|-----------|
| Two QT-prolonging drugs together | Very high | Additive QT prolongation |
| QT-prolonging drug + CYP3A4 inhibitor | Very high | Increased drug levels (e.g., erythromycin + ketoconazole) |
| QT-prolonging drug + diuretic | High | Diuretic-induced hypokalemia/hypomagnesemia potentiates QT prolongation |
| QT-prolonging drug + bradycardia-inducing drug | High | Bradycardia amplifies QT prolongation |
| Methadone + benzodiazepine + antipsychotic | Very high | Triple QT-prolonging potential |

## QT Monitoring Protocols

### When to Obtain Baseline and Serial QTc

| Clinical Scenario | Recommended Monitoring |
|------------------|----------------------|
| Starting a known QT-prolonging drug | Baseline ECG + repeat at steady state (5 half-lives) |
| Dose increase of QT-prolonging drug | ECG within 24–72 hours of dose change |
| Adding a second QT-prolonging drug | ECG within 24 hours |
| Acute hypokalemia (K+ < 3.5 mEq/L) | ECG immediately; repeat after correction |
| ICU patient on multiple medications | Daily ECG; continuous telemetry |
| New-onset renal impairment on QT-prolonging drug | ECG immediately (drug accumulation risk) |
| Overdose of any QT-prolonging agent | Continuous telemetry for >= 24 hours |

### Action Thresholds

| QTc Change | Action |
|-----------|--------|
| QTc remains < 470 ms | Continue current therapy with routine monitoring |
| QTc increases by > 60 ms from baseline | Reassess risk-benefit; reduce dose or switch medication |
| QTc reaches 500 ms | STOP the offending drug; check electrolytes; continuous telemetry |
| QTc > 500 ms + symptoms (syncope, palpitations) | Urgent cardiology consultation; consider admission |
| Torsades de Pointes occurs | IV magnesium 2 g; temporary overdrive pacing; stop all QT-prolonging drugs |

## Congenital vs. Acquired Long QT: Detailed Comparison

| Feature | Congenital LQTS | Acquired LQTS |
|---------|----------------|---------------|
| Etiology | Ion channel gene mutations | Drugs, electrolytes, metabolic |
| Age of onset | Childhood/adolescence (can present at any age) | Any age; related to trigger exposure |
| Family history | Often positive; sudden death in young relatives | Usually negative |
| Baseline QTc | Persistently prolonged (may fluctuate) | Normal at baseline; prolonged with trigger |
| Triggers | Type-specific (exercise, emotional stress, sleep) | Drug initiation, electrolyte derangement |
| T-wave morphology | Type-specific (broad, notched, late-peaked) | Variable, non-specific |
| Treatment | Beta-blockers (LQTS 1, 2), mexiletine (LQTS 3), ICD, left cardiac sympathetic denervation | Remove trigger, correct electrolytes, magnesium |
| Genetic testing | Diagnostic and guides therapy | Not indicated |
| Prognosis | Lifelong risk management needed | Resolves when trigger removed |

## Differentiating LQTS Type 1 vs. Type 2 vs. Type 3 vs. Brugada Syndrome

| Feature | LQTS 1 | LQTS 2 | LQTS 3 | Brugada Syndrome |
|---------|--------|--------|--------|-----------------|
| Gene | KCNQ1 | KCNH2 (HERG) | SCN5A | SCN5A |
| Channel | IKs (loss of function) | IKr (loss of function) | INa (gain of function) | INa (loss of function) |
| T-wave | Broad-based | Notched, bifid, low-amplitude | Long isoelectric ST, then peaked T | Coved ST elevation V1-V3 |
| QTc | Prolonged | Prolonged | Prolonged (often longest) | Usually normal |
| Triggers | Exercise (especially swimming) | Auditory stimuli, emotional stress | Rest, sleep, bradycardia | Fever, rest, vagal tone |
| Beta-blocker efficacy | Excellent | Good | Poor (may worsen) | Not indicated |
| Specific therapy | Beta-blockers, avoid competitive sports | Beta-blockers, avoid loud alarm clocks | Mexiletine (Na+ blocker), ICD | ICD, quinidine, avoid fever |
| Risk of SCD | Moderate if untreated | High if untreated | High; events are often fatal | Variable (risk stratification) |

## Short QT Syndrome: Expanded

Short QT syndrome (SQTS) is a rare but dangerous channelopathy.

**Diagnostic criteria (Gollob score):**

| Criterion | Points |
|----------|--------|
| QTc < 370 ms | 1 |
| QTc < 350 ms | 2 |
| QTc < 330 ms | 3 |
| J-point to T-peak interval < 120 ms | 1 |
| Clinical history: sudden cardiac arrest | 2 |
| Clinical history: documented polymorphic VT/VF | 2 |
| Clinical history: unexplained syncope | 1 |
| Family history: 1st/2nd degree relative with high-probability SQTS | 2 |
| Family history: sudden cardiac death at age < 40 | 1 |
| Genotype positive | 2 |
| **Score >= 4: High probability SQTS** | |

**Types:**
- SQTS1 (KCNH2 gain of function): Most common. Tall, narrow, symmetric T waves.
- SQTS2 (KCNQ1 gain of function): Less common.
- SQTS3 (KCNJ2 gain of function): Associated with asymmetric T waves.

## Red Flags

- QTc > 500 ms on any ECG: immediately review all medications, check potassium, magnesium, and calcium levels, and place the patient on continuous telemetry.
- QTc > 500 ms + wide QRS or frequent PVCs: imminent risk of Torsades de Pointes. Preemptive IV magnesium is appropriate.
- QTc increase of > 60 ms from baseline after starting a new drug: discontinue or switch the offending medication regardless of absolute QTc value.
- Syncope in a patient with known or newly discovered prolonged QT: assume Torsades de Pointes until proven otherwise.
- Prolonged QT in a young patient with family history of sudden death: consider congenital LQTS; refer for genetic testing and cardiology evaluation.
- Congenital LQTS 3 patient on beta-blockers alone: beta-blockers are less effective in LQTS 3 and may worsen bradycardia-triggered events. Consider mexiletine or ICD.

## Clinical Pearls

1. The Bazett formula overestimates QTc at high heart rates and underestimates it at low heart rates. Use Fridericia (QT / cube root of RR) for heart rates outside 60-100 bpm.
2. A quick bedside rule: if the QT interval is more than half the RR interval (at normal heart rates), it is likely prolonged.
3. Hypomagnesemia is the most commonly overlooked potentiator of QT prolongation. Always check magnesium when QT is prolonged, especially if hypokalemia is also present.
4. Amiodarone is a unique QT-prolonging drug in that it rarely causes Torsades de Pointes (< 1%) despite marked QT prolongation. This is because it blocks multiple channels simultaneously, creating a more homogeneous repolarization.
5. Hypothermia prolongs the QT interval significantly. Do not diagnose long QT syndrome in a hypothermic patient without repeating the ECG after rewarming.
6. In congenital LQTS, the T-wave morphology provides clues to the genotype: broad-based T in LQTS 1, notched T in LQTS 2, and late-peaking T with long ST segment in LQTS 3.
7. The "R on T" phenomenon (a PVC landing on the T wave) in the setting of prolonged QT is the classic trigger for Torsades de Pointes. Avoid suppressing PVCs with antiarrhythmics that further prolong QT.
8. When measuring QT, avoid leads where the T wave is flat or merged with a U wave. Leads II and V5 typically provide the clearest T-wave termination.

## Cross-References

- For T-wave morphology abnormalities: [T-Wave and U-Wave](t-wave-and-u-wave.md)
- For Torsades de Pointes (polymorphic VT with prolonged QT): [Tachycardia](tachycardia.md)
- For drug effects on the ECG: [Special Patterns](special-patterns.md)
- For electrolyte effects on QT: [Special Patterns](special-patterns.md)
- For normal QTc values: [Normal Values Reference](normal-values-reference.md)
- For Brugada syndrome ST changes: [ST Segment](st-segment.md)

## References

- Al-Khatib SM, et al. 2017 AHA/ACC/HRS Guideline for Management of Patients with Ventricular Arrhythmias and the Prevention of Sudden Cardiac Death. *Circulation*. 2018;138:e272–e391.
- Priori SG, et al. 2015 ESC Guidelines for the Management of Patients with Ventricular Arrhythmias and the Prevention of Sudden Cardiac Death. *Eur Heart J*. 2015;36:2793–2867.
- Schwartz PJ, et al. Prevalence of the Congenital Long-QT Syndrome. *Circulation*. 2009;120:1761–1767.
- Drew BJ, et al. Prevention of Torsade de Pointes in Hospital Settings: AHA/ACCF Scientific Statement. *Circulation*. 2010;121:1047–1060.
- Woosley RL, Romero KA. CredibleMeds: QTdrugs List (www.crediblemeds.org). Accessed 2025.
