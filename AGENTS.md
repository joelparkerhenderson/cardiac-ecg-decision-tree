# AGENTS.md

Instructions for AI agents working on this repository.

## Project Type

This is a **medical/cardiology educational reference project** — not a software application. It contains PlantUML decision tree diagrams and comprehensive Markdown documentation for systematic 12-lead ECG interpretation.

## Repository Structure

```
cardiac-ecg-decision-tree/
├── README.md              # Comprehensive project overview, documentation index
├── CLAUDE.md              # Claude Code project context
├── AGENTS.md              # This file — AI agent instructions
├── index.md               # Brief project summary
├── diagrams/              # PlantUML source (.plantuml) + rendered PNGs
└── docs/                  # 21 Markdown documentation files (~5,800 lines)
```

## Content Standards

### Clinical Accuracy

- All content must be clinically accurate and evidence-based.
- Cite ACC/AHA, ESC, and other major cardiology guidelines where applicable.
- Use standard medical terminology consistently.
- Include normal values with units, thresholds, and diagnostic criteria from established guidelines.
- When describing diagnostic criteria, specify sensitivity and specificity where known.

### Documentation Structure

Each doc file in `docs/` should follow this structure:

1. **Title and introduction** — What the topic covers and why it matters.
2. **Normal values table** — Reference parameters for the topic.
3. **Decision tree logic** — Step-by-step branching logic matching the PlantUML diagrams.
4. **Diagnostic criteria tables** — Evidence-based criteria with thresholds.
5. **Differential diagnosis tables** — Comprehensive differentials with distinguishing features.
6. **Clinical pearls** — 5-8 practical tips from clinical practice.
7. **Red flags / When to worry** — Dangerous findings requiring immediate action.
8. **Cross-references** — Relative links to related docs (e.g., `[ST Segment](st-segment.md)`).
9. **References** — Key guideline citations (ACC/AHA, ESC, landmark studies).

### Formatting Conventions

- Use Markdown tables for criteria, differentials, and reference data.
- Use code blocks for decision tree algorithms (text-based flowcharts).
- Use relative links for cross-references between docs: `[Topic Name](filename.md)`.
- Do not use emojis.
- Keep headers hierarchical (H1 for title, H2 for major sections, H3+ for subsections).

### PlantUML Diagrams

- Diagram source files use `.plantuml` extension in `diagrams/`.
- Use PlantUML activity diagram syntax.
- Apply consistent color coding:
  - `#Red` — STEMI / acute life-threatening emergencies
  - `#LightCoral` — Arrhythmias and conduction blocks
  - `#Orange` — Prior MI, ischemia, NSTEMI
  - `#Wheat` — Hypertrophy (LVH, RVH, atrial enlargement)
  - `#Khaki` — Bundle branch blocks
  - `#Plum` — Syndromes (Brugada, WPW, ARVC, Long QT)
  - `#Thistle` — Pericarditis
  - `#LightBlue` — Differential diagnosis considerations
  - `#LightGreen` — Normal / benign findings
- Use `stop` for terminal diagnostic endpoints.
- Use `detach` for branches to sub-trees.
- Include notes for important clinical caveats.

## Decision Tree Framework

The ECG interpretation follows 8 sequential steps:

1. **Rate** — Classify as bradycardia (<60), normal (60-100), or tachycardia (>100)
2. **Rhythm** — Regular, regularly irregular, or irregularly irregular
3. **P-wave morphology** — Present/absent, shape, atrial enlargement
4. **Intervals** — PR (AV blocks, WPW), QRS duration (BBBs), QT/QTc
5. **Axis** — Normal, LAD, RAD, extreme
6. **QRS morphology & voltage** — Hypertrophy, Q waves, R-wave progression
7. **ST segment** — Elevation (STEMI, pericarditis, BER) or depression (ischemia)
8. **T-wave & U-wave** — Inversions, hyperacute, peaked, flattened

Plus sub-trees for tachycardia (narrow vs wide complex), bradycardia, and special patterns.

## Working Guidelines for Agents

### When Adding New Content

- Read existing related docs first to avoid duplication and maintain consistency.
- Add cross-references to and from existing docs when introducing new topics.
- Maintain the established documentation structure (see above).
- Include a References section with guideline citations.
- Verify that new content is consistent with existing diagnostic criteria and thresholds.

### When Modifying Existing Content

- Do not remove existing content without clear justification.
- When updating diagnostic criteria, cite the source guideline and year.
- Ensure cross-references remain valid after any file renames or restructuring.
- Keep color coding consistent in PlantUML diagrams.
- Re-render PNGs after modifying PlantUML source files.

### When Modifying Diagrams

- Edit the `.plantuml` source file, not the PNG.
- After editing, render with: `plantuml diagrams/filename.plantuml`
- Verify the rendered PNG displays correctly.
- Maintain color coding conventions (see above).
- Ensure terminal diagnostic endpoints use `stop`.
- Ensure sub-tree branching uses `detach`.

### Quality Checks

Before considering work complete:

- Verify clinical accuracy of diagnostic criteria and normal values.
- Confirm all cross-references between docs are valid and bidirectional.
- Check that tables are properly formatted (pipes aligned, headers present).
- Ensure new content has Clinical Pearls, Red Flags, Cross-References, and References sections.
- Verify PlantUML diagrams render without errors.

## Disclaimer

All content in this repository is for **educational and reference purposes only**. It is not a substitute for clinical judgment, formal medical training, or direct patient care by qualified healthcare professionals.
