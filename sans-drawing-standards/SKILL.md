---
name: sans-drawing-standards
description: Enforce South African building drawing standards (SANS 10143 / SABS 0143 and SANS 10400-A:2022) when generating, configuring, or auditing architectural, structural, and MEP drawings via BIM MCP tools (such as ConstructCraft). Use whenever the user asks to produce, set up, annotate, export, or check a Site Plan, Municipal Submission Drawing, Structural Drawing, Ductwork/HVAC Drawing, Sketch Drawing, or Design Process Drawing in South Africa, or mentions SANS 10143, SANS 10400-A, NBR compliance, Part A colours, or municipal plan submission.
---

# SANS Drawing Standards (SANS 10143 & SANS 10400-A)

Ensure all drawings produced through BIM modelling MCP tools (e.g., ConstructCraft) comply with South African building drawing practice (SANS 10143 / SABS 0143) and National Building Regulations administration requirements (SANS 10400-A:2022).

## When to Use

- Generating or configuring 2D views, sheets, annotations, or exports from a BIM model via MCP.
- Preparing Site Plans, Municipal Submission Drawings, Structural Drawings, Ductwork/HVAC layouts, Sketch Drawings, or Design Process Drawings.
- Switching between monochrome working-drawing conventions and SANS 10400-A municipal submission colour coding.
- Auditing a drawing set against the SANS 10400-A Annex F examiner checklist before submission.

## Core Workflow

### Step 1: Identify Drawing Type and Colour Standard

Before issuing BIM MCP commands to create views or sheets, determine:

1. **Drawing Type** (select one or more):
   - `SITE PLAN`
   - `MUNICIPAL DRAWINGS` (council submission set: layout plans, sections, elevations, drainage, fire protection/installation)
   - `STRUCTURAL DRAWINGS` (general structural arrangements, concrete, steelwork, reinforcement)
   - `DUCTWORK` (mechanical ventilation and air-conditioning layouts and sections)
   - `SKETCH DRAWINGS` (preliminary concept/client sketches)
   - `DESIGN PROCESS DRAWINGS` (design development and coordination drawings)

2. **Colour Standard**:
   - **Monochrome (Default)**: Use for working drawings, structural drawings, ductwork, sketch drawings, and design process drawings. Rely on SANS 10143 hatching and line-weight hierarchy (1:2:4 ratio, minimum 0.25 mm).
   - **SANS 10400-A Colours (Municipal Submissions Only)**: Apply NBR Regulation A5(6) and A5(7) colour coding strictly when producing `MUNICIPAL DRAWINGS` or a council-submission `SITE PLAN`.

Load `references/part-a-colours-and-scales.md` for exact colour mappings, scales, line weights, and notation rules.

### Step 2: Configure BIM Views, Scales, and Notation

Apply these mandatory drafting rules across all BIM views:

- **Scales**: Select only standard scales for the drawing type (see `references/part-a-colours-and-scales.md`). State the scale clearly on every view and sheet.
- **Units and Dimensioning**:
  - Express all linear dimensions in millimetres (mm) without decimals.
  - If metres and millimetres must appear on the same drawing, write metres to three decimal places using a comma (e.g., `2,100`), and omit unit symbols only when unambiguous (no decimal = mm; decimal comma = m).
  - Use a comma for decimals with a leading zero below unity (e.g., `0,15`) and a space as the thousands separator for 4+ digits (e.g., `1 204`).
  - Orient dimension numerals to be read from the bottom or right-hand edge of the sheet.
  - Tabulate component dimensions in strict order: Length, Width, Depth/Height (Thickness always last).
  - Append `NTS` after any dimension not drawn to scale.
- **Text and Legibility**:
  - Set uppercase lettering and symbols to a minimum plotted height of **2.5 mm** (SANS 10400-A Reg A5(8)).
  - Write instructions in the positive imperative mood and keep notes concise.
- **Floor Naming**:
  - Use `G` for ground floor, `B` (or `B1`, `B2` downward from `G`) for basements, `1`, `2`, etc. upward, and `Mez. G-1` for mezzanines. For complex levels, state height above datum (e.g., `9,600 AD`).

### Step 3: Populate Drawing-Specific Elements

Consult `references/drawing-types.md` for the required elements, symbols, and checklists for the selected drawing type:

- **Site Plans**: Boundaries, stand/adjacent stand numbers, servitudes, building lines, NGL/FGL contours, datum, north point, municipal service connections, access, and drainage.
- **Municipal Drawings**: All NBR Reg A2, A7, A8, and Annex F items, including area schedules (FAR, coverage, height), Part XA fenestration/insulation notes, damp-proofing, disabled access (Part S), drainage (SP/WP/VP with gradients and access points), and green fire escape routes.
- **Structural Drawings**: Imposed floor loads, concrete grades/cover, structural material grades, fire resistance ratings, cut-member shading vs. dotted hidden elements, and consistent section viewing directions (downwards for columns; top or left for other elements).
- **Ductwork**: Heavy lines for ducts, riser/return dimensions sequenced top-to-bottom, transition sizes on both sides of changes, branch dimensions above and below, and overall structural hole sizes (allowing for lagging/fixings).
- **Sketch & Design Process Drawings**: Maintain preferred standard scales, north point, clear room designations, and overall setting-out dimensions while omitting construction-stage clutter.

### Step 4: Apply Uploaded Titleblock Template

Do not draw a custom titleblock from scratch. Load the user's uploaded titleblock template in the BIM platform via MCP and populate all required metadata fields:

- **Project & Site**: Project title, Erf/Stand number, Township, Street address.
- **Drawing Metadata**: Drawing title, Drawing number, Revision, Date, Scale(s), Drawn by, Checked by.
- **Statutory Details (Mandatory for Municipal Submissions per Act Section 3)**:
  - Owner's name and signature block.
  - Architectural/Engineering professional's name, address, profession, and statutory registration number (SACAP / ECSA / etc.).
  - Copyright stamp and date print issued.

### Step 5: Pre-Export Compliance Verification

Before finalizing or exporting drawings from the BIM platform, run a structured check:

1. Verify every view uses an approved scale and the scale is stated on the sheet.
2. Confirm minimum plotted uppercase text height is >= 2.5 mm.
3. Confirm colour mode matches the drawing purpose (monochrome vs. SANS 10400-A colours).
4. Confirm all required checklist items from `references/drawing-types.md` are present and uncluttered.
5. For `MUNICIPAL DRAWINGS`, verify all applicable SANS 10400-A Annex F items (titleblock registration details, area schedule, north point, Part XA notes, drainage, and fire routes) and flag any missing external documents (e.g., Form 1, Form 2, SG Diagram, Title Deed, Privy Seal) for the user to attach.

## Gotchas

- **Do not mix colour standards**: Never apply SANS 10400-A colours to default working, structural, or ductwork drawings unless explicitly requested for a municipal submission.
- **Do not duplicate dimensions or views**: Follow SANS 10143 Section 2.1(f) and 9.1 - avoid repeating the same building part at multiple scales unnecessarily, and never duplicate dimensions across chains.
- **Decimal commas vs. periods**: South African standards specify a decimal comma (`0,15`) and space thousands separator (`1 204`). Check BIM project unit settings via MCP before generating dimension strings.
- **External submission documents**: Remind the user that BIM drawings alone do not complete a municipal submission; Form 1, Form 2 (where rational design applies), Title Deed, Zoning Certificate, SG Diagram, and SACAP Privy Seal must accompany the drawing set.
