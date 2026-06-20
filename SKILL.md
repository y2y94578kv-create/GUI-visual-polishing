---
name: design-audit-polish
description: Combined design audit + visual polish workflow. First runs Impeccable (critique + audit) for systematic standards validation, then applies Taste Skill (dials-driven visual optimization) to eliminate AI-template telltales. Use when you want production-grade design with both technical rigor and premium aesthetics.
version: 1.0.0
user-invocable: true
argument-hint: "[target]"
license: MIT
---

# Design Audit + Polish Workflow

> A chained pipeline: **Impeccable (critique → audit)** → **Taste Skill (visual optimization)**
>
> Both skills are already installed. This skill orchestrates them sequentially so you don't have to run multiple commands.

## Quick Start

```bash
# Run full pipeline on a project
/design-audit-polish

# Run on a specific surface (page, component, directory)
/design-audit-polish src/pages/index.tsx
```

## Pipeline Steps

### Phase 1: Impeccable Critique (Design Review)
Runs a heuristic design review with scoring. Covers:
- Visual hierarchy & information architecture
- Cognitive load & content density
- Aesthetic consistency & brand adherence
- Interaction design & micro-interactions

Output: scored critique report with P0/P1/P2 issues.

### Phase 2: Impeccable Audit (Technical Check)
Runs technical quality checks:
- Accessibility (WCAG AA contrast, ARIA, keyboard navigation)
- Performance (DOM cost, animation budget, bundle impact)
- Responsive behavior (breakpoints, overflow, mobile collapse)
- Code quality (semantic HTML, z-index discipline)

Output: audit report with specific violations to fix.

### Phase 3: Taste Skill Visual Optimization
Applies Taste Skill's anti-slop dials to fix common AI design tells:
- `DESIGN_VARIANCE`: 8 (breaks symmetrical grids, forced asymmetric layout)
- `MOTION_INTENSITY`: 6 (adds intentional motion, replaces jank)
- `VISUAL_DENSITY`: 4 (generous whitespace, premium breathing room)

Key corrections applied:
- **Typography**: Replace default Inter with Geist/Satoshi/Cabinet Grotesk
- **Color**: Remove AI-purple/blue gradients, apply neutral base + single accent
- **Layout**: Break centered-hero bias, force split-screen or offset structures
- **Cards**: Remove unnecessary card containers, use borders/space instead
- **Eyebrows**: Enforce max 1 eyebrow per 3 sections, remove wired kickers
- **Hero**: Ensure viewport-fit, max 2 headline lines, CTAs visible without scroll

## Usage

### Full pipeline (recommended)
```
/design-audit-polish
```
Runs all three phases in sequence. Start here for most projects.

### Pipeline with specific surface
```
/design-audit-polish app/page.tsx
```
Targets a specific file or directory. Useful for iterative polish of one component.

### Phase-only commands
These bypass the pipeline and run a specific phase directly:
```
/design-audit-polish critique [target]    # Phase 1 only
/design-audit-polish audit [target]       # Phase 2 only
/design-audit-polish polish [target]      # Phase 3 only
```

## Configuration

### Overriding Taste Skill dials
You can override the three dials conversationally during Phase 3:
- **VARIANCE** (1-10, default 8): Layout asymmetry. Higher = more chaotic/artsy
- **MOTION** (1-10, default 6): Animation intensity. Higher = more cinematic
- **DENSITY** (1-10, default 4): Content density. Higher = more packed

Example: "Use VARIANCE=5 for a more restrained layout"

### Skipping phases
```
/design-audit-polish --no-critique    # Skip critique, run audit + polish
/design-audit-polish --no-audit       # Skip audit, run critique + polish
/design-audit-polish --polish-only    # Run only visual optimization
```

## Impeccable Hooks

This pipeline enables Impeccable's hooks system for continuous detection:
```bash
/impeccable hooks on
```
Hooks auto-run the design detector after UI file edits and surface findings as system reminders. Disable with:
```bash
/impeccable hooks off
```

## Routing Rules

1. **No argument**: Show context-aware menu with pipeline buttons. Auto-detect project type via Impeccable's context.mjs.
2. **First word matches a phase** (critique/audit/polish): Run only that phase.
3. **First word is a file path**: Run full pipeline scoped to that path.
4. **`--help` or `help`**: Show this documentation.

## Dependencies
- `C:\Users\open\.config\opencode\skills\impeccable\SKILL.md` (Impeccable v3.7.1)
- `C:\Users\open\.config\opencode\skills\taste-skill\SKILL.md` (design-taste-frontend v2)
- `C:\Users\open\.config\opencode\skills\taste-skill-v1\SKILL.md` (v1 alternative, available on request)
