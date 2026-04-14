# ECG Fundamentals

An introduction to the electrocardiogram, the 12-lead system, waveform physiology, and the cardiac conduction system. This document provides the foundational knowledge required before using the systematic [interpretation approach](systematic-interpretation-approach.md).

## What Is an ECG?

An electrocardiogram (ECG or EKG) is a non-invasive recording of the electrical activity of the heart over time. Surface electrodes detect small voltage changes produced as cardiac muscle depolarizes and repolarizes during each heartbeat. The ECG does **not** measure mechanical contraction directly; it records the summation of all electrical vectors at each instant.

Key points:

- The ECG measures **voltage (mV)** on the vertical axis and **time (seconds)** on the horizontal axis.
- Each deflection corresponds to depolarization or repolarization of a specific cardiac region.
- A normal tracing reflects the sequential activation of atria, conduction system, and ventricles.

## The Standard 12-Lead Configuration

Twelve leads provide 12 different "views" of the same electrical activity, derived from 10 physical electrodes.

### Limb Leads (Frontal Plane)

| Lead | Positive Electrode | Negative Electrode | Primary View |
|------|-------------------|--------------------|--------------|
| I | Left arm (LA) | Right arm (RA) | Lateral |
| II | Left leg (LL) | Right arm (RA) | Inferior |
| III | Left leg (LL) | Left arm (LA) | Inferior |

### Augmented Limb Leads (Frontal Plane)

| Lead | Positive Electrode | Reference | Primary View |
|------|-------------------|-----------|--------------|
| aVR | Right arm | LA + LL | Cavity (right shoulder) |
| aVL | Left arm | RA + LL | High lateral |
| aVF | Left leg (foot) | RA + LA | Inferior |

### Precordial Leads (Horizontal Plane)

| Lead | Electrode Position | Primary View |
|------|--------------------|--------------|
| V1 | 4th intercostal space, right sternal border | Septal |
| V2 | 4th intercostal space, left sternal border | Septal |
| V3 | Midway between V2 and V4 | Anterior |
| V4 | 5th intercostal space, midclavicular line | Anterior |
| V5 | Same level as V4, anterior axillary line | Lateral |
| V6 | Same level as V4, midaxillary line | Lateral |

### Anatomical Groupings

| Territory | Leads | Coronary Supply |
|-----------|-------|----------------|
| Septal | V1, V2 | LAD (septal perforators) |
| Anterior | V3, V4 | LAD |
| Lateral | I, aVL, V5, V6 | LCx |
| Inferior | II, III, aVF | RCA (85%) or LCx (15%) |
| Right ventricle | V1, V4R | RCA |
| Posterior | V7, V8, V9 (reciprocal changes V1–V3) | RCA or LCx |

See [STEMI Localization](stemi-localization.md) for detailed ischemic territory mapping.

## Lead Placement and Anatomical Correlation

Correct electrode placement is critical. Misplacement produces [artifacts](artifacts-and-troubleshooting.md) that can mimic pathology.

- **Limb electrodes**: placed on the distal extremities (wrists and ankles) or proximal limbs (shoulders and hips for modified placement). LA-RA reversal is a common error — see [Artifacts and Troubleshooting](artifacts-and-troubleshooting.md).
- **Precordial electrodes**: placed in specific intercostal spaces. The most common error is placing V1–V2 too high (2nd or 3rd intercostal space), which can mimic Brugada pattern or anterior ischemia.
- **Right-sided leads** (V3R–V6R): mirror precordial placement on the right chest; used for right ventricular infarction.
- **Posterior leads** (V7–V9): placed along the posterior axillary line, the scapular line, and the left paravertebral line at the V6 level.

## The PQRST Complex

Each cardiac cycle produces a characteristic waveform sequence:

| Component | Represents | Normal Duration / Amplitude |
|-----------|-----------|----------------------------|
| **P wave** | Atrial depolarization | < 120 ms, < 2.5 mm |
| **PR interval** | AV conduction time (P onset to QRS onset) | 120–200 ms |
| **QRS complex** | Ventricular depolarization | 80–120 ms |
| **ST segment** | Early ventricular repolarization (isoelectric plateau) | At baseline (isoelectric) |
| **T wave** | Ventricular repolarization | Concordant with QRS in most leads |
| **QT interval** | Total ventricular electrical activity | Rate-dependent; QTc 350–460 ms |
| **U wave** | Late repolarization (Purkinje fibers or M cells) | Small, same polarity as T; often absent |

Detailed analysis of each component is covered in the dedicated docs:

- [P-Wave Morphology](p-wave-morphology.md)
- [PR Interval and AV Blocks](pr-interval-and-av-blocks.md)
- [QRS Complex](qrs-complex.md)
- [QT Interval](qt-interval.md)
- [ST Segment](st-segment.md)
- [T-Wave and U-Wave](t-wave-and-u-wave.md)

## Paper Speed, Calibration, and Measurements

Standard ECG recording parameters:

| Parameter | Standard Value |
|-----------|---------------|
| Paper speed | 25 mm/s |
| Calibration | 10 mm = 1 mV |
| Small box (1 mm) | 0.04 s (40 ms) horizontally; 0.1 mV vertically |
| Large box (5 mm) | 0.20 s (200 ms) horizontally; 0.5 mV vertically |

### Measurement Guidelines

- **Time**: measure from the onset of the first deflection to the end of the last deflection of the component.
- **Amplitude**: measure from the isoelectric baseline (the TP segment) to the peak (or nadir) of the deflection.
- **ST deviation**: measure at the J-point relative to the TP segment (or PR segment if TP is not available).
- **Always verify calibration**: a non-standard calibration (e.g., half-standard at 5 mm/mV) will halve all voltage measurements.
- **Alternative paper speeds**: 50 mm/s is used in some countries and for detailed analysis; it doubles the temporal resolution.

See [Normal Values Reference](normal-values-reference.md) for a complete table of normal parameters.

## The Cardiac Conduction System

The electrical impulse follows a precise pathway:

```
SA Node (60–100 bpm)
    │
    ▼
Atrial Myocardium → P wave
    │
    ▼
AV Node (40–60 bpm) → PR interval delay
    │
    ▼
Bundle of His
    │
    ├──→ Right Bundle Branch → Right ventricle
    │
    └──→ Left Bundle Branch
            │
            ├──→ Left Anterior Fascicle → Anterosuperior LV
            │
            └──→ Left Posterior Fascicle → Posteroinferior LV
                        │
                        ▼
                Purkinje Fibers → Ventricular myocardium → QRS complex
                        │
                        ▼
                Ventricular Repolarization → ST-T wave
```

### Intrinsic Rates

| Pacemaker Site | Intrinsic Rate (bpm) | Escape Rhythm |
|---------------|---------------------|---------------|
| SA node | 60–100 | Normal sinus rhythm |
| AV junction | 40–60 | Junctional escape |
| Ventricular | 20–40 | Ventricular escape |

### Clinical Significance

- Conduction delays produce prolonged intervals or bundle branch block patterns — see [QRS Complex](qrs-complex.md).
- Complete block at the AV node produces [third-degree AV block](pr-interval-and-av-blocks.md).
- Accessory pathways bypass the AV node, producing pre-excitation — see [Special Patterns](special-patterns.md).

## Einthoven's Triangle and the Hexaxial Reference System

### Einthoven's Triangle

Willem Einthoven modeled the three limb leads as an equilateral triangle around the heart:

- **Lead I**: left arm (+) to right arm (−), oriented at 0°.
- **Lead II**: left leg (+) to right arm (−), oriented at +60°.
- **Lead III**: left leg (+) to left arm (−), oriented at +120°.

**Einthoven's Law**: Lead II = Lead I + Lead III. This relationship can be used to verify correct lead placement.

### The Hexaxial Reference System

Adding the augmented leads creates six axes in the frontal plane, each separated by 30°:

| Lead | Angle |
|------|-------|
| I | 0° |
| II | +60° |
| III | +120° |
| aVR | −150° |
| aVL | −30° |
| aVF | +90° |

### Axis Determination

The mean QRS axis is determined using the hexaxial system:

| Axis Range | Classification |
|-----------|---------------|
| −30° to +90° | Normal axis |
| −30° to −90° | Left axis deviation |
| +90° to +180° | Right axis deviation |
| −90° to −180° (or +180° to +270°) | Extreme axis deviation |

For detailed axis analysis, see [Axis Determination](axis-determination.md).

## Key Takeaways

1. The ECG records cardiac electrical activity from 12 perspectives using 10 electrodes.
2. Each lead provides a unique anatomical view; grouping leads by territory aids in localizing pathology.
3. The PQRST sequence maps directly to the conduction system and myocardial activation.
4. Standard calibration (25 mm/s, 10 mm/mV) must be verified before any measurement.
5. Einthoven's triangle and the hexaxial system form the geometric foundation for axis determination.
