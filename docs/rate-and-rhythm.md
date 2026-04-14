# Rate and Rhythm

The first step in systematic ECG interpretation is assessing the heart rate and rhythm. These two parameters immediately categorize the clinical picture and determine which subsequent decision branches to follow.

## Heart Rate

### Calculation Methods

**Method 1: 300 Method (regular rhythms)**

Divide 300 by the number of large boxes between consecutive R waves:

- 1 large box = 300 bpm
- 2 large boxes = 150 bpm
- 3 large boxes = 100 bpm
- 4 large boxes = 75 bpm
- 5 large boxes = 60 bpm
- 6 large boxes = 50 bpm

**Method 2: 1500 Method (precise)**

Divide 1500 by the number of small boxes between consecutive R waves.

**Method 3: 6-Second Strip (irregular rhythms)**

Count the number of QRS complexes in a 6-second strip (30 large boxes) and multiply by 10.

### Rate Classification

| Category | Rate (bpm) | Next Step |
|----------|-----------|-----------|
| Bradycardia | < 60 | Go to bradycardia sub-tree |
| Normal | 60–100 | Continue to rhythm analysis |
| Tachycardia | > 100 | Go to tachycardia sub-tree |

### Clinical Context

Normal resting heart rate varies by age and fitness:

- Neonates: 110–150 bpm
- Children: 70–110 bpm
- Adults: 60–100 bpm
- Well-trained athletes: 40–60 bpm (physiologic sinus bradycardia)

## Rhythm Assessment

### Step-by-Step Rhythm Analysis

1. **Are QRS complexes present?** If not, consider asystole or ventricular fibrillation.
2. **Is the ventricular rhythm (RR interval) regular or irregular?** Use calipers or mark paper.
3. **Classify the irregularity pattern.**

### Rhythm Classification

#### Regular Rhythm

All RR intervals are equal (within 0.04 seconds / 1 small box).

- **Regular + normal rate + sinus P waves** → Normal Sinus Rhythm
- **Regular + fast** → Sinus tachycardia, SVT, atrial flutter, VT
- **Regular + slow** → Sinus bradycardia, junctional rhythm, complete heart block

#### Regularly Irregular

A repeating pattern of irregular RR intervals (grouped beating):

- **Progressive PR prolongation with dropped beat** → Second-degree AV Block, Mobitz Type I (Wenckebach)
- **Grouped beating without PR prolongation** → Atrial flutter with variable block, SA exit block
- **Bigeminy/trigeminy pattern** → Premature beats in a fixed coupling pattern (e.g., every other beat is a PVC)

#### Irregularly Irregular

No discernible pattern to the RR intervals:

- **No P waves, fibrillatory baseline** → Atrial Fibrillation (most common cause)
- **≥3 different P-wave morphologies with varying PP and PR intervals** → Multifocal Atrial Tachycardia (MAT) if rate >100, Wandering Atrial Pacemaker if rate <100
- **Otherwise regular rhythm disrupted by early beats** → Frequent Premature Atrial Complexes (PACs) or Premature Ventricular Complexes (PVCs)

## Decision Points Summary

```
Heart Rate
├── < 60 bpm → BRADYCARDIA SUB-TREE
├── 60–100 bpm → Assess RR regularity
│   ├── Regular → Continue to P-wave analysis (Step 3)
│   ├── Regularly irregular → Grouped beating analysis
│   │   ├── Wenckebach pattern → 2nd degree AVB Type I
│   │   └── Other grouped patterns → Flutter/SA block
│   └── Irregularly irregular
│       ├── No P waves → Atrial Fibrillation
│       ├── ≥3 P morphologies → MAT / Wandering pacemaker
│       └── Ectopy in regular rhythm → PACs / PVCs
└── > 100 bpm → TACHYCARDIA SUB-TREE
```

## Key Points

- Always calculate both the atrial rate (PP interval) and ventricular rate (RR interval) — discrepancy suggests AV block or AV dissociation.
- A ventricular rate of exactly ~150 bpm should raise suspicion for atrial flutter with 2:1 block (atrial rate ~300 bpm).
- Sinus arrhythmia (rate variation with respiration) is a normal finding, especially in young adults — the rhythm varies with inspiration and expiration but P-wave morphology remains constant.
- When the rhythm is irregular, always use the 6-second method to calculate rate.

## Differential Diagnosis by Rate and Rhythm Pattern

| Rate | Regularity | Likely Diagnoses | Next Step |
|------|-----------|-----------------|-----------|
| 60-100 | Regular | Normal sinus rhythm | Continue systematic interpretation |
| 60-100 | Irregularly irregular | Atrial fibrillation (controlled rate) | Confirm absent P waves; assess CHA2DS2-VASc |
| 60-100 | Regularly irregular | PACs/PVCs in bigeminy, Wenckebach | Identify the pattern of grouped beating |
| > 100 | Regular, narrow QRS | Sinus tachycardia, SVT, atrial flutter | P-wave analysis; consider adenosine |
| > 100 | Regular, wide QRS | VT, SVT with aberrancy, pre-excited tachycardia | Apply Brugada or Vereckei algorithm |
| > 100 | Irregularly irregular | AF with RVR, MAT, AF with pre-excitation | Check P-wave morphology and QRS width |
| < 60 | Regular, narrow QRS | Sinus bradycardia, junctional rhythm | Check P waves and PR relationship |
| < 60 | Regular, wide QRS | Ventricular escape rhythm, complete heart block | Emergency; assess for pacing need |
| < 60 | Irregular | Sinus bradycardia with pauses, Wenckebach | Evaluate for sick sinus, AV block |
| ~150 | Regular | Atrial flutter with 2:1 block | Search for flutter waves; consider adenosine |
| > 250 | Irregular, wide, varying width | Pre-excited AF (WPW) | Avoid AV nodal blockers; consider procainamide or cardioversion |

## Approach to the "Flat Line" ECG

When the ECG appears to show no electrical activity:

1. **Check the patient first** — assess responsiveness and pulse.
2. **Verify connections** — check that all leads are attached and the cable is connected.
3. **Check gain** — ensure the calibration is set to standard (10 mm/mV).
4. **Check multiple leads** — fine VF can appear flat in one lead but show activity in another. Always confirm in at least two leads.
5. **Increase gain** — if available, double the gain to 20 mm/mV to detect low-amplitude activity.
6. **Consider causes** — true asystole vs. fine VF vs. lead disconnection vs. very low voltage (severe hypothermia, massive pericardial effusion).

## Rate in Special Populations

### Elderly Patients

- Resting heart rate tends to decrease slightly with age due to fibrosis of the sinus node.
- Maximum heart rate declines (approximately 220 minus age, though this is an imperfect formula).
- Sinus bradycardia below 50 bpm in elderly patients warrants evaluation for sick sinus syndrome even if asymptomatic.
- Beta-blocker and calcium channel blocker use is prevalent in this population and is the most common cause of bradycardia.

### Pediatric Patients

| Age Group | Normal Resting HR (bpm) | Tachycardia Threshold |
|-----------|------------------------|----------------------|
| Newborn (0–1 month) | 110–150 | > 190 |
| Infant (1–12 months) | 100–150 | > 180 |
| Toddler (1–3 years) | 90–130 | > 170 |
| Preschool (4–5 years) | 80–120 | > 140 |
| School age (6–12 years) | 70–110 | > 130 |
| Adolescent (13–18 years) | 60–100 | > 100 |

Pediatric heart rates are significantly faster than adults, and applying adult criteria for tachycardia or bradycardia to children leads to frequent misclassification. Always use age-adjusted norms.

### Pregnant Patients

- Heart rate increases by 10–20 bpm above baseline during pregnancy, peaking in the third trimester.
- Resting heart rate of 90–100 bpm is physiologic in late pregnancy.
- Sinus tachycardia above 100 bpm may be normal but should still prompt exclusion of anemia, thyroid disease, pulmonary embolism, and peripartum cardiomyopathy.
- Benign PACs and PVCs increase in frequency during pregnancy.

## Sinus Arrhythmia in Detail

Sinus arrhythmia is a physiologic variation in the PP interval linked to the respiratory cycle. It is the most common cause of a mildly irregular rhythm in young adults and children.

**Respiratory sinus arrhythmia:**
- Heart rate increases with inspiration (decreased vagal tone) and decreases with expiration (increased vagal tone).
- PP intervals vary by more than 0.12 seconds (3 small boxes).
- P-wave morphology remains constant and sinus in origin.
- Most prominent in children, adolescents, and young adults; diminishes with age.
- Absence of sinus arrhythmia in young patients may reflect autonomic dysfunction.

**Non-respiratory sinus arrhythmia:**
- Less common; does not correlate with the breathing cycle.
- May be seen in elderly patients or those with digoxin use.
- Generally benign but warrants further evaluation if associated with pauses > 3 seconds.

**Ventriculophasic sinus arrhythmia:**
- Seen in the setting of complete heart block.
- PP intervals containing a QRS complex are shorter than PP intervals without one.
- Mechanism: the ventricular contraction transiently improves coronary perfusion to the sinus node.

## Rate Calculation Practice Examples

**Example 1:** A regular rhythm with 4 large boxes between R waves.
- 300 / 4 = 75 bpm. This is a normal heart rate.

**Example 2:** A regular rhythm with 2.5 large boxes between R waves.
- 300 / 2.5 = 120 bpm. This is tachycardia. Proceed to the tachycardia sub-tree.

**Example 3:** An irregular rhythm. Counting QRS complexes in a 6-second strip yields 8 complexes.
- 8 x 10 = 80 bpm. The average rate is normal, but irregularity must be classified (regularly irregular vs. irregularly irregular).

**Example 4:** Using the 1500 method: there are 17 small boxes between two R waves.
- 1500 / 17 = 88 bpm.

**Example 5:** The rhythm is regular with exactly 2 large boxes between R waves.
- 300 / 2 = 150 bpm. This rate should immediately prompt a search for flutter waves (atrial flutter with 2:1 block).

## When Heart Rate Alone Indicates an Emergency

| Rate | Clinical Context | Emergency Implication |
|------|-----------------|----------------------|
| > 150 bpm | Wide complex | Assume VT; prepare for cardioversion |
| > 180 bpm | Any QRS width | Hemodynamic instability likely imminent |
| Exactly ~150 bpm | No visible P waves | Atrial flutter with 2:1 block until proven otherwise |
| > 250 bpm | Irregular, wide, varying morphology | Pre-excited AF (WPW); avoid AV nodal blockers |
| < 30 bpm | Any context | Escape rhythm failing; transcutaneous pacing standby |
| < 40 bpm | Wide QRS | Ventricular escape; high risk of asystole |
| Any rate | Pulseless | Cardiac arrest algorithm (PEA, VF, asystole) |

A heart rate that is disproportionately fast or slow for the clinical scenario (e.g., bradycardia in a septic patient, tachycardia at rest in an athlete) is itself a red flag and requires urgent evaluation.

## Red Flags

- New-onset irregular rhythm with rapid ventricular rate and hemodynamic instability: consider atrial fibrillation with rapid ventricular response or pre-excited AF.
- Regular tachycardia at exactly 150 bpm without clear P waves: do not dismiss as sinus tachycardia without excluding flutter.
- Profound bradycardia (< 40 bpm) with wide QRS: suggests infranodal escape rhythm with high risk of progression to asystole.
- Heart rate that does not increase appropriately with exercise or physiologic stress: consider chronotropic incompetence (see [Bradycardia](bradycardia.md)).
- Sudden onset/offset of tachycardia: suggests re-entrant mechanism (AVNRT, AVRT) rather than sinus tachycardia.

## Clinical Pearls

1. Always measure both the atrial rate (PP interval) and ventricular rate (RR interval) independently. A discrepancy between the two is the hallmark of AV block or AV dissociation (see [PR Interval and AV Blocks](pr-interval-and-av-blocks.md)).
2. When the ventricular rate is exactly 150 bpm, resist the urge to call it sinus tachycardia. Perform carotid sinus massage or administer adenosine to unmask flutter waves.
3. In atrial fibrillation, a completely regular ventricular rate (regularized AF) should raise suspicion for complete heart block with a junctional escape rhythm, particularly in the setting of digoxin use.
4. An irregularly irregular rhythm with a ventricular rate > 200 bpm and wide QRS complexes of varying width is pre-excited atrial fibrillation (WPW + AF) until proven otherwise. This is a life-threatening emergency (see [Tachycardia](tachycardia.md)).
5. Use calipers (or mark paper) to detect subtle irregularity. The human eye is poor at distinguishing regular from regularly irregular rhythms without measurement.
6. Rate-related ST and T-wave changes are common during tachycardia and do not necessarily indicate ischemia. Always repeat the ECG after rate control before making ischemia diagnoses (see [ST Segment](st-segment.md) and [T-Wave and U-Wave](t-wave-and-u-wave.md)).
7. In pediatric patients, SVT typically presents with rates of 220–280 bpm in infants, much faster than the usual adult SVT rate of 150–250 bpm.
8. The Valsalva maneuver (bearing down for 15–20 seconds) is a bedside tool that can both diagnose and terminate re-entrant SVTs. A modified Valsalva with leg elevation and supine positioning increases success rates.

## Common Pitfalls in Rate and Rhythm Assessment

| Pitfall | Consequence | How to Avoid |
|---------|------------|-------------|
| Using the 300 method for irregular rhythms | Inaccurate rate (based on one RR interval) | Use the 6-second strip method for irregular rhythms |
| Calling any tachycardia at ~150 "sinus tachycardia" | Missing atrial flutter with 2:1 block | Always search for flutter waves when rate is ~150 |
| Ignoring atrial rate when ventricular rate is normal | Missing AV block with adequate escape rhythm | Always measure PP and RR intervals independently |
| Mistaking artifact for atrial fibrillation | Unnecessary anticoagulation, inappropriate treatment | Verify with multiple leads; check for motion artifact |
| Assuming regular rhythm without measuring | Missing subtle irregularity (e.g., early Wenckebach) | Use calipers or paper-marking technique |
| Applying adult rate criteria to children | Overdiagnosis of bradycardia or tachycardia | Use age-adjusted heart rate tables |

## Cross-References

- For narrow complex tachycardia evaluation: [Tachycardia](tachycardia.md)
- For bradycardia management: [Bradycardia](bradycardia.md)
- For P-wave analysis after rhythm classification: [P-Wave Morphology](p-wave-morphology.md)
- For AV block classification when P waves outnumber QRS: [PR Interval and AV Blocks](pr-interval-and-av-blocks.md)
- For normal rate values by age: [Normal Values Reference](normal-values-reference.md)

## References

- Kusumoto FM, et al. 2018 ACC/AHA/HRS Guideline on the Evaluation and Management of Patients with Bradycardia and Cardiac Conduction Delay. *Circulation*. 2019;140:e382–e482.
- Page RL, et al. 2015 ACC/AHA/HRS Guideline for the Management of Adult Patients with Supraventricular Tachycardia. *Circulation*. 2016;133:e506–e574.
- Brugada J, et al. 2019 ESC Guidelines for the Management of Patients with Supraventricular Tachycardia. *Eur Heart J*. 2020;41:655–720.
- Fleming S, et al. Normal ranges of heart rate and respiratory rate in children from birth to 18 years of age: a systematic review of observational studies. *Lancet*. 2011;377:1011–1018.
