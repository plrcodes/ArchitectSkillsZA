# ArchitectSkillsZA

A collection of reusable AI agent skills for South African architectural, engineering, and BIM workflows. Designed for use with **Claude Code**, **AGY**, and MCP-connected BIM modelling platforms (such as **ConstructCraft**).

## Available Skills

### 1. `sans-drawing-standards`

Enforces South African building drawing practice (**SANS 10143 / SABS 0143**) and National Building Regulations administration requirements (**SANS 10400-A:2022**) when generating, configuring, or auditing 2D drawings via BIM MCP tools.

**Key Capabilities:**
- **Supported Drawing Types:** `SITE PLAN`, `MUNICIPAL DRAWINGS`, `STRUCTURAL DRAWINGS`, `DUCTWORK`, `SKETCH DRAWINGS`, and `DESIGN PROCESS DRAWINGS`.
- **Dual Colour Modes:**
  - **Monochrome (Default):** Standard SANS 10143 hatching and 1:2:4 line-weight hierarchy (minimum `0.25 mm`).
  - **SANS 10400-A Colours (Municipal Submissions Only):** NBR Regulation A5(6) and A5(7) colour coding for materials, site works, drainage (`SP`/`WP`/`VP`), and green fire escape routes.
- **Drafting & Notation Compliance:** Approved metric scales (Table 2 & Reg A5(5)), minimum `2.5 mm` uppercase text height (Reg A5(8)), decimal comma (`0,15`), space thousands separator (`1 204`), and standard floor designations (`B`, `G`, `1`, `Mez. G-1`).
- **Titleblock Integration:** Populates uploaded office titleblock templates with statutory SACAP/ECSA registration and owner sign-off metadata.
- **Pre-Export Verification:** Audits drawing sets against SANS 10400-A Annex F requirements and flags required external submission documents (Form 1, Form 2, SG Diagram, Title Deed, Privy Seal).

## Repository Structure

```text
ArchitectSkillsZA/
└── sans-drawing-standards/
    ├── SKILL.md
    └── references/
        ├── drawing-types.md
        └── part-a-colours-and-scales.md
```

## Installation & Usage

### Claude Code

Clone the repository and copy the desired skill folder into your project or global skills directory:

```bash
git clone [https://github.com/plrcodes/ArchitectSkillsZA.git](https://github.com/plrcodes/ArchitectSkillsZA.git)

# Project-level installation
cp -r ArchitectSkillsZA/sans-drawing-standards .claude/skills/

# Or global installation
cp -r ArchitectSkillsZA/sans-drawing-standards ~/.claude/skills/
```

### AGY

Clone the repository and place the `sans-drawing-standards/` folder into your AGY skills directory.

### Example Prompt

> *"Using ConstructCraft, set up a municipal submission Site Plan and Ground Floor layout using our A1 titleblock template. Apply SANS 10400-A colours and verify all Annex F items before export."*

## Notes

- **Titleblock Templates:** Keep your practice's titleblock templates in your BIM platform or a local `templates/` subfolder and reference them by name when prompting.
- **Standards Reference:** This repository encodes workflow guidance and checklists derived from SABS 0143 (SANS 10143) and SANS 10400-A:2022. Always verify final municipal submissions against current local authority by-laws and the official SABS publications.
