# Paced Rhythms

Cardiac pacemakers generate electrical impulses that produce characteristic ECG patterns. Recognizing normal pacemaker function and identifying malfunction is essential for ECG interpretation. This document covers pacemaker spike recognition, pacing modes, normal appearances, malfunction patterns, and special considerations.

## Pacemaker Spikes on ECG

A pacemaker spike is a brief, sharp vertical deflection on the ECG caused by the device's electrical output:

- **Appearance**: narrow, vertical line preceding the paced complex.
- **Atrial spike**: precedes a paced P wave.
- **Ventricular spike**: precedes a paced QRS complex.
- **Spike amplitude**: varies by device and lead; may be small and easily missed on digital recordings.
- **Digital ECG caveat**: modern high-resolution ECG machines may filter or attenuate pacemaker spikes; always verify with the pacemaker marker channel if available.

## Pacing Mode Nomenclature (NBG Code)

Pacemaker modes are described using a 3–5 letter code:

| Position | Meaning | Options |
|----------|---------|---------|
| 1st | Chamber paced | A (atrium), V (ventricle), D (dual) |
| 2nd | Chamber sensed | A, V, D, O (none) |
| 3rd | Response to sensing | I (inhibit), T (trigger), D (dual), O (none) |
| 4th | Rate modulation | R (rate-responsive), O (none) |
| 5th | Multisite pacing | A, V, D, O |

## Single-Chamber Pacing

### AAI Mode (Atrial Pacing)

- **What it does**: paces and senses the atrium; inhibits when native atrial activity is detected.
- **ECG appearance**: pacemaker spike followed by a P wave; QRS is native (narrow, unless pre-existing BBB).
- **Indication**: sinus node dysfunction with intact AV conduction.
- **Key finding**: every spike should be followed by a P wave; native sinus beats inhibit the device.

### VVI Mode (Ventricular Pacing)

- **What it does**: paces and senses the ventricle; inhibits when native ventricular activity is detected.
- **ECG appearance**: pacemaker spike followed by a wide QRS complex (typically LBBB morphology if pacing from RV apex).
- **Indication**: atrial fibrillation with slow ventricular response; backup pacing.
- **Key finding**: no AV synchrony — P waves (if present) bear no fixed relationship to QRS.
- **QRS morphology**: paced from RV apex produces LBBB pattern with left axis deviation; paced from RV septum may produce a narrower QRS.

## Dual-Chamber Pacing (DDD)

- **What it does**: paces and senses both atrium and ventricle; provides AV synchrony.
- **ECG appearance** depends on which chambers need pacing:

| Scenario | Atrial Activity | Ventricular Activity |
|----------|----------------|---------------------|
| AV sequential pacing | Atrial spike → P wave | Ventricular spike → wide QRS |
| Atrial pacing only | Atrial spike → P wave | Native QRS (narrow) |
| Ventricular pacing only (P-synchronous) | Native P wave | Ventricular spike → wide QRS |
| Fully inhibited (normal conduction) | Native P wave | Native QRS |

- **AV interval**: the programmed delay between atrial and ventricular pacing (analogous to PR interval), typically 120–200 ms.
- **Indication**: complete heart block, symptomatic sinus node dysfunction with conduction disease.

## Biventricular Pacing (CRT)

Cardiac resynchronization therapy (CRT) uses pacing of both ventricles to improve synchrony in heart failure:

- **Lead placement**: right atrium, right ventricle, and left ventricle (via coronary sinus).
- **ECG appearance**:
  - Pacemaker spike followed by a QRS that is often **narrower** than the native BBB QRS.
  - QRS morphology varies depending on the LV lead position and fusion with native conduction.
  - The frontal plane axis typically shifts compared to native LBBB.
- **Key finding**: effective CRT narrows the QRS; if the paced QRS is wider than native, lead position or programming may be suboptimal.
- **Pseudo-fusion**: the spike falls on a native QRS without altering its morphology — indicates the native impulse arrived first.

## Normal Paced Rhythm Appearance

### Ventricular Paced Complexes

- Wide QRS (≥ 120 ms), typically 140–200 ms.
- LBBB morphology (dominant S in V1, broad R in V6) when pacing from RV apex.
- ST-T changes discordant to the QRS (similar to native LBBB — ST elevation in leads with dominant S wave).
- Rate corresponds to programmed lower rate or tracked atrial rate.

### Atrial Paced Complexes

- P-wave morphology differs from sinus P waves.
- P-wave axis depends on the atrial lead position.
- PR interval equals the programmed AV delay (not native AV conduction time).

### Dual-Chamber Appearance

- Consistent atrial spike → P wave → ventricular spike → QRS pattern with a fixed AV interval.
- Rate may increase with activity if rate-responsive (DDDR mode).

## Pacemaker Malfunction Patterns

### Failure to Capture

- **Definition**: pacemaker spike present but not followed by the expected myocardial depolarization.
- **ECG finding**: spike without subsequent P wave (atrial) or QRS (ventricular).
- **Causes**: lead dislodgement, lead fracture, exit block (fibrosis at lead tip), battery depletion, elevated pacing threshold, metabolic derangement (hyperkalemia, acidosis).
- **Clinical significance**: may result in symptomatic bradycardia if the patient is pacemaker-dependent.

### Failure to Sense (Undersensing)

- **Definition**: the pacemaker fails to detect native cardiac activity and delivers an inappropriate stimulus.
- **ECG finding**: pacemaker spikes occurring at the programmed rate regardless of native beats; spikes may fall within or near native complexes.
- **Danger**: ventricular spikes falling on the T wave can trigger ventricular tachycardia or fibrillation (R-on-T phenomenon).
- **Causes**: lead dislodgement, sensitivity programmed too low, lead insulation break, electrolyte abnormalities, low-amplitude native signals.

### Failure to Pace (No Output)

- **Definition**: no pacemaker spike is delivered when expected.
- **ECG finding**: absence of pacemaker spikes with pauses exceeding the programmed escape interval.
- **Causes**: battery depletion, lead fracture, oversensing (device inhibited by artifact — muscle artifact, electromagnetic interference), component failure.
- **Oversensing**: the device misinterprets non-cardiac signals (T waves, myopotentials, EMI) as native activity and inappropriately inhibits output.

### Summary of Malfunction Patterns

| Malfunction | Spike Present? | Followed by Depolarization? | Key Clue |
|-------------|---------------|----------------------------|----------|
| Failure to capture | Yes | No | Spike without P/QRS |
| Failure to sense | Yes (inappropriately) | Variable | Spikes at fixed rate ignoring native beats |
| Failure to pace | No | N/A | Pauses without spikes |

## Pacemaker-Mediated Tachycardia (PMT)

- **Mechanism**: in dual-chamber pacemakers, a retrograde P wave conducted back to the atrium is sensed by the atrial lead, triggering a ventricular pace — creating a reentrant loop.
- **ECG appearance**: regular tachycardia at or near the upper tracking rate, with ventricular paced complexes and retrograde P waves.
- **Rate**: equals the programmed upper tracking rate (typically 110–130 bpm).
- **Management**: apply a magnet (disables sensing), reprogram PVARP (post-ventricular atrial refractory period), or reduce upper tracking rate.

## Evaluating Ischemia in Paced Rhythms

Paced ventricular rhythms produce secondary ST-T changes that make ischemia detection challenging:

### Sgarbossa Criteria (for STEMI in Paced Rhythms)

Originally validated for LBBB, the Sgarbossa criteria apply to ventricular paced rhythms:

| Criterion | Points | Finding |
|-----------|--------|---------|
| Concordant ST elevation ≥ 1 mm | 5 | ST elevation in same direction as QRS |
| Concordant ST depression ≥ 1 mm in V1–V3 | 3 | ST depression where QRS is predominantly negative |
| Discordant ST elevation ≥ 5 mm | 2 | Excessive ST elevation opposite the QRS |

- A score ≥ 3 suggests acute MI.
- **Modified Sgarbossa (Smith criteria)**: replaces the 5 mm absolute criterion with a ratio of ST elevation to S-wave depth > 0.25 — improves sensitivity.

### Additional Considerations

- Cardiac memory T-wave changes can persist after pacing is discontinued, mimicking ischemia.
- Comparison with prior paced ECGs is especially valuable.
- When in doubt, obtain serial ECGs, troponins, and consider emergent cardiology consultation.

See [ST Segment](st-segment.md) and [STEMI Localization](stemi-localization.md) for non-paced ischemia evaluation.

## Magnet Mode

Applying a magnet over a pacemaker switches it to an asynchronous pacing mode:

| Device Type | Magnet Response |
|-------------|----------------|
| Pacemaker | Asynchronous pacing (AOO, VOO, or DOO) at a fixed rate |
| ICD | Disables tachycardia therapies (shock and ATP); pacing unchanged |

- **Magnet rate**: varies by manufacturer; a declining magnet rate may indicate battery depletion.
- **Clinical use**: apply magnet to terminate PMT, verify capture, assess battery status, or disable ICD shocks during surgery.
- **Caution**: asynchronous pacing eliminates sensing — competitive pacing may occur if the patient has an underlying rhythm.

## Special Considerations

### Pacemaker and Artifacts

- Pacemaker spikes can be confused with [artifact](artifacts-and-troubleshooting.md); verify with pacemaker interrogation.
- Electromagnetic interference (MRI, electrocautery) can inhibit pacing or trigger inappropriate sensing — see [Artifacts and Troubleshooting](artifacts-and-troubleshooting.md).

### Pacemaker and Axis

- RV apical pacing produces left axis deviation and LBBB pattern.
- RV septal or His-bundle pacing may produce a more normal axis and narrower QRS.
- BiV pacing axis depends on the relative contribution of RV and LV leads.

### Pacemaker in Pediatric Patients

- Epicardial leads are used in younger children; ventricular paced morphology may differ from endocardial pacing.
- Age-specific rate programming — see [Pediatric ECG](pediatric-ecg.md).

## Key Takeaways

1. Identify pacemaker spikes and determine which chambers are being paced.
2. Use the NBG code to understand the pacing mode and expected ECG appearance.
3. Recognize the three main malfunction patterns: failure to capture, failure to sense, and failure to pace.
4. Use Sgarbossa / modified Sgarbossa criteria to evaluate ischemia in paced rhythms.
5. Understand magnet behavior for both pacemakers and ICDs.
6. Always correlate ECG findings with device interrogation data when available.
