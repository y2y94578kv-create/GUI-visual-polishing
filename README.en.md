# Design Audit + Polish

> Eliminate the "AI-generated" look from your code assistant's output. Validate with strict standards first, then polish the visuals.

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Overview

**design-audit-polish** is an OpenCode skill that chains two powerful design tools into one seamless workflow:

1. **[Impeccable](https://github.com/pbakaus/impeccable)** (23 design rules + 44 detection checks) → rigorous validation of layout, accessibility, and performance
2. **[Taste Skill](https://github.com/Leonxlnx/taste-skill)** (3-dial anti-template system) → visual polish to remove AI coding assistant tells

Together, they deliver production-grade design that follows industry standards and doesn't look templated.

## Workflow

```
/design-audit-polish
```

| Phase | Tool | What It Does |
|-------|------|-------------|
| **Phase 1: Critique** | Impeccable Critique | Heuristic design review: visual hierarchy, information density, brand consistency |
| **Phase 2: Audit** | Impeccable Audit | Technical checks: WCAG contrast, DOM performance, responsive behavior, code quality |
| **Phase 3: Polish** | Taste Skill Polish | 3-dial anti-template optimization: VARIANCE=8 (asymmetric layout), MOTION=6 (moderate motion), DENSITY=4 (generous whitespace) |

## Installation

### Prerequisites

- [OpenCode](https://opencode.ai) Desktop or CLI
- `oh-my-openagent@latest` plugin (included by default in OpenCode)

### Steps

```bash
# 1. Clone
git clone https://github.com/your-username/design-audit-polish.git

# 2. Copy to OpenCode skills directory
# Windows:
cp -Recurse design-audit-polish $env:USERPROFILE\.config\opencode\skills\
# macOS / Linux:
cp -r design-audit-polish ~/.config/opencode/skills/

# 3. Restart OpenCode (or reload)
```

### Manual Install

Copy the `design-audit-polish/` folder to:

| Platform | Path |
|----------|------|
| Windows | `C:\Users\YOUR_USERNAME\.config\opencode\skills\` |
| macOS | `~/.config/opencode/skills/` |
| Linux | `~/.config/opencode/skills/` |

## Usage

### Full pipeline

```
/design-audit-polish
```

### Target a specific file

```
/design-audit-polish src/components/Header.tsx
```

### Run a single phase

```
/design-audit-polish critique      # critique only
/design-audit-polish audit         # audit only
/design-audit-polish polish        # polish only
```

### Skip phases

```
/design-audit-polish --no-critique
/design-audit-polish --no-audit
/design-audit-polish --polish-only
```

### Override dials (conversational)

During Phase 3, override the three dials in conversation:

- **VARIANCE** (1-10, default 8): Layout asymmetry. Higher = more artsy/chaotic
- **MOTION** (1-10, default 6): Motion intensity. Higher = more cinematic
- **DENSITY** (1-10, default 4): Content density. Higher = more packed

```
"Set VARIANCE to 5, I want a more restrained layout"
```

## Credits

- **[Impeccable](https://github.com/pbakaus/impeccable)** — Design audit system by Philipp Bakaus with 23 design rules and 44 detection checks
- **[Taste Skill](https://github.com/Leonxlnx/taste-skill)** — Anti-template frontend skill by Leonxlnx for eliminating AI code assistant design tells

## License

[MIT](LICENSE)
