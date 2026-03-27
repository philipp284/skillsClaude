# CLAUDE.md — AI Assistant Guide for skillsClaude

This file provides guidance for AI assistants (Claude Code and others) working in this repository.

---

## Repository Overview

**skillsClaude** is the official Anthropic repository of **Agent Skills** — instruction packages for Claude Code. Each skill is a folder containing a `SKILL.md` file with YAML frontmatter and Markdown instructions that tell Claude how to perform a specialized capability (e.g., generate PDFs, build MCP servers, create GIFs).

Skills are distributed via the Claude Code marketplace and installed by users to extend Claude's built-in behaviors.

---

## Repository Structure

```
skillsClaude/
├── .claude-plugin/
│   └── marketplace.json        # Plugin registry for Claude Code marketplace
├── skills/                     # All skills live here (18 total)
│   ├── algorithmic-art/
│   ├── brand-guidelines/
│   ├── canvas-design/
│   ├── claude-api/
│   ├── doc-coauthoring/
│   ├── docx/
│   ├── frontend-design/
│   ├── internal-comms/
│   ├── mcp-builder/
│   ├── pdf/
│   ├── pptx/
│   ├── skill-creator/
│   ├── slack-gif-creator/
│   ├── theme-factory/
│   ├── web-artifacts-builder/
│   ├── webapp-testing/
│   └── xlsx/
├── spec/
│   └── agent-skills-spec.md    # Points to https://agentskills.io/specification
├── template/
│   └── SKILL.md                # Minimal starter template for new skills
├── README.md
├── THIRD_PARTY_NOTICES.md
└── CLAUDE.md                   # This file
```

---

## Skill Anatomy

Every skill follows this structure:

```
skill-name/
├── SKILL.md          # Required — YAML frontmatter + Markdown instructions
├── LICENSE.txt       # License for the skill
├── scripts/          # Optional Python/shell helper scripts
├── reference/        # Optional reference documentation (Markdown)
├── templates/        # Optional code templates
├── examples/         # Optional example files or outputs
└── <resources>/      # Skill-specific assets (fonts, components, etc.)
```

### SKILL.md Frontmatter

```yaml
---
name: skill-identifier        # Lowercase, hyphens (no spaces)
description: >
  Concise description of when this skill activates and what it does.
  This is used by Claude to decide whether to invoke the skill.
license: MIT                  # Optional
compatibility: requires X     # Optional — note tool/env requirements
---

# Skill instructions follow here in Markdown
```

The `description` field is critical — it controls when Claude triggers the skill. It must be precise and unambiguous. Use the `skill-creator` skill to evaluate and improve descriptions.

---

## Marketplace Registration

`/.claude-plugin/marketplace.json` registers skill groups for distribution:

```json
{
  "name": "anthropic-agent-skills",
  "plugins": [
    { "name": "document-skills",  "strict": false },
    { "name": "example-skills",   "strict": false },
    { "name": "claude-api",       "strict": false }
  ]
}
```

When adding a new skill to a plugin group, update this file accordingly.

---

## Skill Categories

### Document Processing (production-quality)
| Skill | Purpose |
|-------|---------|
| `pdf` | PDF extraction, merging, form filling, OCR |
| `docx` | Word document creation and editing |
| `pptx` | PowerPoint generation via pptxgenjs |
| `xlsx` | Excel spreadsheet processing |
| `doc-coauthoring` | Collaborative document writing |

### Design & Visual
| Skill | Purpose |
|-------|---------|
| `canvas-design` | Visual designs output as PNG/PDF using 80+ bundled fonts |
| `algorithmic-art` | Generative art with p5.js and seeded randomness |
| `theme-factory` | Color scheme and visual theme generation |
| `frontend-design` | Frontend design patterns and component styling |
| `brand-guidelines` | Anthropic brand colors and typography specs |

### Development & Engineering
| Skill | Purpose |
|-------|---------|
| `claude-api` | Claude API/SDK reference (Python, TypeScript, Go, Java, PHP, Ruby, cURL) |
| `mcp-builder` | Guide for building high-quality MCP servers |
| `web-artifacts-builder` | React + TypeScript single-file artifact bundling |
| `webapp-testing` | Web app automation and testing |

### Content & Communication
| Skill | Purpose |
|-------|---------|
| `internal-comms` | Internal communication templates and formatting |
| `slack-gif-creator` | Optimized animated GIFs for Slack (emoji/message sizes) |

### Meta / Tooling
| Skill | Purpose |
|-------|---------|
| `skill-creator` | Full skill creation, evaluation, and iteration framework |

---

## Development Workflows

### Creating a New Skill

1. Copy `template/SKILL.md` into a new `skills/<skill-name>/` folder.
2. Write YAML frontmatter (`name`, `description`).
3. Write clear Markdown instructions that Claude should follow.
4. Add `LICENSE.txt`.
5. If Python or shell helper scripts are needed, place them in `scripts/` with a `requirements.txt`.
6. Register the skill in `.claude-plugin/marketplace.json` under the appropriate plugin group.
7. Use `skill-creator` scripts to evaluate trigger accuracy and iterate.

### Evaluating a Skill

The `skill-creator` skill provides a full evaluation harness:

```bash
# Run evaluation against benchmark prompts
python skills/skill-creator/scripts/run_eval.py

# Quick validation
python skills/skill-creator/scripts/quick_validate.py

# Improve the description field automatically
python skills/skill-creator/scripts/improve_description.py

# Package skill for distribution
python skills/skill-creator/scripts/package_skill.py
```

### MCP Server Development

Use `mcp-builder` as a reference. It includes:
- `scripts/evaluation.py` — Evaluation harness using `anthropic>=0.39.0` and `mcp>=1.1.0`
- `reference/mcp_best_practices.md` — Key patterns
- `reference/python_mcp_server.md` / `reference/node_mcp_server.md`

### Web Artifact Development

`web-artifacts-builder` uses React 18 + TypeScript + Vite + Tailwind CSS + shadcn/ui:

```bash
# Initialize a new artifact project
bash skills/web-artifacts-builder/scripts/init-artifact.sh

# Bundle into a single self-contained HTML file
bash skills/web-artifacts-builder/scripts/bundle-artifact.sh
```

Requires Node 18+ and pnpm.

---

## Code Conventions

### Python
- Shebang: `#!/usr/bin/env python3`
- Type hints throughout (Python 3.8+ union types with `|`)
- `pathlib.Path` over string paths
- Class names: `CamelCase`; functions/variables: `snake_case`
- Module and function docstrings (Google style)
- Error handling: explicit `try/except` with meaningful messages
- Line length: ~88 characters

### Shell Scripts
- `#!/bin/bash` + `set -e`
- Color output with status emoji for UX clarity
- macOS/Linux cross-platform `sed` detection
- Verbose status messages with clear section headers

### SKILL.md Instructions
- Write instructions in second person ("You should...", "Use X when...")
- Be explicit about output format (file type, size constraints, etc.)
- Include examples where the behavior is non-obvious
- Reference helper scripts with relative paths from the skill root

---

## Key Dependencies

### Python Skills
| Skill | Key Packages |
|-------|-------------|
| `slack-gif-creator` | pillow, imageio, imageio-ffmpeg, numpy |
| `mcp-builder` | anthropic>=0.39.0, mcp>=1.1.0 |
| `skill-creator` | anthropic (evaluation harness) |
| `webapp-testing` | playwright or similar (see SKILL.md) |

### JavaScript Skills
| Skill | Key Packages |
|-------|-------------|
| `web-artifacts-builder` | React 18, TypeScript, Vite, Tailwind CSS 3.4.1, shadcn/ui, Parcel |
| `algorithmic-art` | p5.js (loaded via CDN in generated code) |
| `pptx` | pptxgenjs (referenced in SKILL.md) |

---

## Git Workflow

- **Main branch:** `main` — stable, deployed state
- **Feature branches:** `claude/<description>` or conventional names
- **Commit style:** `type: description (#PR)` (e.g., `chore: update claude-api skill [auto-sync] (#730)`)
- Auto-sync commits are used for API documentation updates

When working on this repo:
1. Branch from `main`
2. Make changes in the relevant `skills/<name>/` directory
3. Test skill trigger accuracy using `skill-creator` evaluation scripts
4. Commit with a descriptive message
5. Push and open a PR against `main`

---

## Important Constraints

- **No root-level build system** — there is no `package.json` or `pyproject.toml` at the root. Each skill is independently deployable.
- **No CI/CD workflows** — there are no `.github/workflows` files. Testing is manual via the `skill-creator` evaluation framework.
- **Skill descriptions are load-bearing** — the `description` in `SKILL.md` frontmatter directly controls whether Claude invokes the skill. Poorly written descriptions cause false positives or missed triggers.
- **License compliance** — third-party dependencies are tracked in `THIRD_PARTY_NOTICES.md`. When adding new dependencies (especially GPL-licensed), update this file.
- **canvas-design fonts** — the `canvas-design/canvas-fonts/` directory contains 80+ TTF font files (~5.6 MB). Do not add more fonts without justification.

---

## Reference Links

- Agent Skills specification: https://agentskills.io/specification
- Claude Code documentation: https://support.claude.com
- Marketplace owner: Keith Lazuka (klazuka@anthropic.com)
