# Cardiac ECG decision tree

A cardiac ECG decision tree is a structured, algorithmic approach to interpreting electrocardiograms, analyzing components like rate, rhythm, and QRS duration to identify pathologies such as arrhythmia or infarction. It systematically evaluates P-waves, PR intervals, and ST segments to differentiate normal from abnormal cardiac activity, often used in automated AI diagnosis. 

## Core ECG Interpretation Decision Tree

A standard clinical approach to interpreting an ECG follows a structured path: 

- Rate & Rhythm: Is it regular? Calculate the RR interval.
- Irregularly Irregular: Suggests Atrial Fibrillation.
- Regular, fast/slow: Sinus tachycardia/bradycardia or atrial flutter.
- P-Wave Analysis: Are P-waves present?
- Yes, upright in II: Normal sinus rhythm.
- No/Absent: Atrial fibrillation or junctional rhythm.
- Sawtooth Pattern: Atrial flutter.
- PR Interval: Is it consistently 120-200ms?
- Prolonged (>200ms): First-degree AV block.
- Variable: Second or third-degree block.
- QRS Complex (Width): Is it narrow (<120ms) or wide (>120ms)?
- Narrow: Supraventricular origin.
- Wide: Ventricular origin, Bundle Branch Block (RSR' in V1 = RBBB, Wide R in V6 = LBBB).
- ST Segment & T-Waves: Are there changes?
- ST Elevation: Suggests acute STEMI.
- ST Depression/T-Wave Inversion: Suggests ischemia. 

## Machine Learning (AI) Decision Tree Method 

In automated ECG analysis, decision trees (often CART algorithms) are trained to classify heartbeats using specific features. 

- Preprocessing: Noise reduction and detection of PQRST waves.
- Feature Extraction: Identifying key parameters such as RR intervals, QRS width, and spectral power.
- Classification: The tree splits data based on rules (e.g., "If QRS duration > 120ms AND V6 morphology is M-shaped, then LBBB").
- Optimization: Using techniques like boosting or random forests to enhance accuracy for classifying arrhythmia. 

## Key Diagnostic Decision Points

- STEMI Protocol: Elevated ST segments + symptoms require immediate reperfusion (PCI/thrombolytics).
- Arrhythmia Classification: Utilizing decision trees allows for high-accuracy identification of premature ventricular contractions (PVCs) vs. normal beats.
- Ischemia Checklist: ST depression + T-wave inversion (non-STEMI) requires cardiac markers. 
