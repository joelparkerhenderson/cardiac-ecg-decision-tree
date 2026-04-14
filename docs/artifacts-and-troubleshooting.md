# Artifacts and Troubleshooting

ECG artifacts are signals on the recording that do not originate from cardiac electrical activity. Recognizing artifacts prevents misdiagnosis and unnecessary interventions. This document covers common artifact types, lead misplacement patterns, and a systematic troubleshooting approach.

## Baseline Wander

### Description

A slow, undulating shift of the ECG baseline, typically at a frequency of < 0.5 Hz.

### Causes

- **Respiratory motion**: the chest wall moves the electrodes during breathing.
- **Patient movement**: restlessness, shivering, or position changes.
- **Poor electrode contact**: dried gel, oily skin, excessive hair.
- **Diaphoresis**: moisture disrupts electrode adhesion.

### ECG Appearance

- The entire PQRST complex shifts up and down in a sinusoidal pattern.
- Can mimic ST elevation or depression if the wander is pronounced.

### Correction

- Ensure proper skin preparation (clean, dry, shave if needed).
- Use fresh electrodes with adequate gel.
- Ask the patient to remain still and breathe quietly.
- Apply a high-pass filter (0.05–0.5 Hz) if available — but note that aggressive filtering can distort ST segments.

## AC Interference (Powerline Artifact)

### Description

Regular, high-frequency oscillation superimposed on the ECG tracing at 60 Hz (North America) or 50 Hz (Europe and many other regions).

### ECG Appearance

- Uniform, fine, sawtooth-like oscillation visible on the baseline.
- Constant frequency and amplitude in affected leads.
- **Can mimic**: atrial flutter (but flutter has variable lead involvement and clinical context).

### Causes

- Electrical equipment near the patient or cables.
- Poor grounding of the ECG machine.
- Broken or unshielded cables.
- Dry or loose electrodes increasing impedance.

### Correction

- Ensure the right leg (RL) ground electrode is properly attached.
- Move or turn off nearby electrical devices.
- Check cable integrity and connections.
- Improve electrode contact.
- Use a notch filter (60 Hz or 50 Hz) as a last resort — this can also attenuate true signal near those frequencies.

## Muscle Tremor Artifact

### Description

High-frequency, irregular baseline distortion caused by skeletal muscle contraction.

### ECG Appearance

- Irregular, rapid oscillations that vary in amplitude and frequency.
- Often most prominent in limb leads.
- **Can mimic**: atrial fibrillation, atrial flutter, or ventricular tachycardia.

### Causes

- Parkinson's disease or essential tremor.
- Cold or anxious patient (shivering, tension).
- Patient gripping the bedrails or clenching fists.
- Pain or discomfort causing muscle guarding.

### Correction

- Warm the patient; provide reassurance.
- Support the limbs on pillows to reduce muscle tension.
- Move limb electrodes proximally (to shoulders and hips) to reduce tremor signal.
- Record during a calm, quiet moment if possible.

## Lead Misplacement Recognition and Correction

Incorrect electrode placement is one of the most common causes of ECG abnormalities that mimic pathology. See [ECG Fundamentals](ecg-fundamentals.md) for correct placement.

### Limb Lead Reversal Patterns

#### LA-RA Reversal (Left Arm / Right Arm Swap)

The most common limb lead reversal:

| Lead | Effect |
|------|--------|
| I | Inverted (becomes mirror image) |
| II | Becomes old III |
| III | Becomes old II |
| aVR | Becomes old aVL |
| aVL | Becomes old aVR |
| aVF | Unchanged |

**Key clue**: inverted P wave and QRS in lead I with a normal P wave in lead II. The ECG may suggest dextrocardia, but the precordial leads will have normal R-wave progression (unlike true dextrocardia).

**How to distinguish from dextrocardia**: in true dextrocardia, precordial leads show progressive decrease in R-wave amplitude from V1 to V6; in LA-RA reversal, precordial leads are normal.

#### RA-RL Reversal (Right Arm / Right Leg Swap)

| Lead | Effect |
|------|--------|
| II | Becomes near-isoelectric (records RA-RL potential, which is small) |
| I and III | Altered |

**Key clue**: lead II has very low amplitude or appears as a flat line.

#### LA-LL Reversal (Left Arm / Left Leg Swap)

**Key clue**: lead III becomes near-isoelectric; leads I and II appear similar.

#### Summary of Limb Lead Reversals

| Reversal | Diagnostic Clue |
|----------|----------------|
| LA-RA | Lead I fully inverted; P wave inverted in I but upright in II |
| RA-RL | Lead II near-flat or very low amplitude |
| LA-LL | Lead III near-flat; leads I and II look similar |
| RA-LA-RL (three-way) | Complex pattern; all limb leads look abnormal |

### Precordial Lead Misplacement

#### V1-V2 Placed Too High

- Can produce rSr' pattern mimicking Brugada or incomplete RBBB.
- ST elevation in V1–V2 that resolves when leads are repositioned.
- Poor R-wave progression may falsely suggest anterior MI.

#### Reversed Precordial Lead Order

- Loss of normal R-wave progression.
- Abrupt changes in QRS morphology between adjacent leads (e.g., tall R in V2 but deep S in V3).

#### V1 and V2 Swapped

- Subtle; may invert the normal V1-V2 morphology progression.

### Correction Strategy

1. If an ECG looks abnormal and the pattern matches a known reversal, **repeat the ECG** with verified lead placement.
2. Label the repeat ECG with a note about the correction.
3. Compare with prior ECGs to confirm the finding was artifactual.

## Loose Electrode Artifact

### ECG Appearance

- Abrupt, large-amplitude deflections in a single lead or lead group.
- Intermittent signal dropout (flat line) alternating with normal tracing.
- May appear as wandering baseline with sudden spikes.

### Causes

- Electrode gel dried out.
- Electrode not fully adhering (hair, sweat, skin oils).
- Damaged or corroded lead wire connector.

### Correction

- Reapply electrode after proper skin preparation.
- Replace old electrodes.
- Check cable connections at both the electrode and machine ends.

## Patient Movement Artifact

### ECG Appearance

- Large, irregular deflections that do not follow any cardiac pattern.
- May obscure the underlying rhythm entirely.
- Often affects all leads simultaneously.

### Causes

- Voluntary or involuntary movement (seizure, coughing, position changes).
- Talking or swallowing during recording.
- CPR artifact during resuscitation.

### Correction

- Ask the patient to remain still and quiet.
- Pause recording during position changes.
- During CPR, pause compressions briefly to assess the underlying rhythm (per ACLS guidelines).

## How Artifacts Can Mimic Pathology

| Artifact | Can Mimic | How to Differentiate |
|----------|----------|---------------------|
| Baseline wander | ST elevation or depression | Wander affects the entire complex; true ST changes are consistent across cycles |
| AC interference | Atrial flutter | Flutter has a consistent morphology and is visible in multiple leads with variable appearance; AC artifact is uniform |
| Muscle tremor | Atrial fibrillation | True AF has irregularly irregular R-R intervals; tremor has regular R-R intervals beneath the artifact |
| Muscle tremor | Ventricular tachycardia | VT has organized, wide QRS complexes; tremor has normal QRS complexes hidden within |
| Lead reversal (LA-RA) | Dextrocardia | Check precordial leads; normal R-wave progression excludes dextrocardia |
| V1-V2 too high | Brugada pattern, RBBB | Repeat with correct placement; true Brugada persists |
| Loose electrode | Ventricular fibrillation | VF is present in multiple leads and the patient is unresponsive; artifact is usually limited to one lead |
| Patient movement | Polymorphic VT | Check the patient; movement artifact resolves when the patient is still |

## Troubleshooting Checklist

When an ECG appears abnormal, use this checklist before interpreting:

### Before Interpretation

- [ ] **Verify patient identity**: correct patient, correct date and time.
- [ ] **Check calibration**: 1 mV = 10 mm standard signal present and correct.
- [ ] **Check paper speed**: standard 25 mm/s.
- [ ] **Inspect all leads**: all 12 leads recording; no flat lines.
- [ ] **Look for artifact**: baseline stable, no interference, no tremor.

### If Artifact Is Suspected

- [ ] **Check electrodes**: properly placed, good skin contact, fresh gel.
- [ ] **Check cables**: intact, properly connected, no damage.
- [ ] **Check patient**: still, warm, relaxed, not gripping anything.
- [ ] **Check environment**: no nearby electrical equipment, proper grounding.
- [ ] **Repeat the ECG** after corrections.

### If Lead Reversal Is Suspected

- [ ] **Lead I inverted** → suspect LA-RA reversal.
- [ ] **Lead II near-flat** → suspect RA-RL reversal.
- [ ] **Lead III near-flat** → suspect LA-LL reversal.
- [ ] **Abrupt precordial R-wave change** → suspect precordial lead reversal.
- [ ] **Verify placement** and repeat.

### Decision: Artifact or Pathology?

Ask these questions:

1. Does the abnormality appear in an anatomically logical lead group? (Pathology follows coronary territories; artifact often does not.)
2. Does the finding persist across multiple cardiac cycles? (Intermittent findings may be artifact.)
3. Is the clinical picture consistent? (Asymptomatic patient with "VF" in one lead → likely artifact.)
4. Does the abnormality resolve with lead adjustment or repeat recording?
5. Was the patient moving, trembling, or in an unusual position?

If any of these suggest artifact, repeat the ECG before making clinical decisions.

## Key Takeaways

1. Always inspect the ECG for artifact before interpretation.
2. Baseline wander, AC interference, and muscle tremor are the three most common artifacts.
3. LA-RA limb lead reversal is the most common placement error; look for inverted P/QRS in lead I.
4. Precordial leads placed too high can mimic Brugada or anterior ischemia.
5. Artifacts can mimic atrial fibrillation, flutter, VT, and VF — always check the patient.
6. When in doubt, repeat the ECG with verified lead placement and proper technique.
