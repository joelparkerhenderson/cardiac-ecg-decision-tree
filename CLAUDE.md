# CLAUDE.md

## Project Overview

This repository contains a comprehensive cardiac ECG decision tree for systematic 12-lead ECG interpretation. It is an educational/reference project — not a software application.

## Repository Structure

- `README.md` — Comprehensive project overview, documentation index, rendering instructions, quick reference tables
- `AGENTS.md` — AI agent instructions, content standards, quality checks
- `index.md` — Brief summary of ECG decision tree concepts
- `diagrams/` — 13 PlantUML source files (`.plantuml`) + pre-rendered PNGs for each interpretation step
- `docs/` — 21 comprehensive clinical documentation files (~5,800 lines total)

## Content Guidelines

- This is a medical/cardiology reference project. All content must be clinically accurate and evidence-based.
- The decision tree follows the standard 8-step systematic ECG interpretation: Rate → Rhythm → P-waves → PR interval → QRS → QT → Axis → ST/T-wave.
- Separate sub-trees exist for tachycardia (narrow vs wide complex), bradycardia, and special patterns.
- Each doc file includes: normal values, decision tree logic, diagnostic criteria tables, differential diagnoses, clinical pearls, red flags, cross-references, and guideline references.

## Diagrams

- PlantUML source files are in `diagrams/` with `.plantuml` extension.
- Pre-rendered PNGs are alongside the source files.
- Color coding: Red (STEMI emergencies), LightCoral (arrhythmias), Orange (ischemia/prior MI), Wheat (hypertrophy), Khaki (BBBs), Plum (syndromes), Thistle (pericarditis), LightBlue (differentials), LightGreen (normal/benign).
- Render with: `plantuml diagrams/*.plantuml`

## Documentation Standards

- Each doc covers one interpretation step with structured sections (see AGENTS.md for full specification).
- Cross-references between docs use relative markdown links: `[Topic](filename.md)`.
- Tables are used for criteria, differentials, and quick-reference data.
- All content includes a clinical disclaimer — educational purposes only.
- References cite ACC/AHA, ESC, and key clinical guidelines.

## Key Commands

```sh
# Render all diagrams
plantuml diagrams/*.plantuml

# Render a specific diagram
plantuml diagrams/step-7-st-segment.plantuml

# Count documentation lines
wc -l docs/*.md
```
