# VeraCare — Design & Planning

Design artifacts for **VeraCare** — an AI-assisted clinical documentation and intelligence system for aged care.
*From the floor, for the floor.*

This repository holds the planning and design files, kept separate from the application code
(`aged-care-ui` frontend, `Aged_care_physio_mvp` backend).

## Files

**`VeraCare_Prototype.html`** — Interactive single-file prototype. Open in any browser (no server needed).
- **Section Z — Allocation:** staff database, AI-generated weekly roster (human-approved), published roster, AIN view (with carer/resident split and full resident task view), RN view, noticeboard.
- **Section A — Admission:** residents list, add resident (two save states), arrival cascade, resident dashboard hub, background information form (four sources: admin, GP, family, nurse), assessment cascade (placeholders pending the A.2–A.28 build).
- The resident task view (David Bailey, Room 56) shows the full model: timed shift tasks carrying their source-assessment instructions, welfare checks (QR in-room / location when elsewhere) with equipment verification and RN escalation, live timestamped ticking, pure-tick progress note published at end of shift, and carer flag-to-RN.

**`PhysioCare_Complete_Workflow_Cascade.md`** — The dependency-and-trigger workflow.
Sections Z (allocation) through I (gaps), covering the admission cascade, progress notes, trigger table, and the four incident pathways (fall, skin, deterioration, SIRS).

**`PhysioCare_Master_Build_Plan_FINAL.md`** — The reconciled master build plan.
Aged-care-system spine, clinical-first, versioned (v1 clinical core → v2 AI → v3 operational → v4 compliance/integration → v5+ hardware). Supersedes all previous build-plan versions.

## Status

- v1 clinical core in design + prototype
- Backend build target: 27-assessment pilot system, December 2026
- The prototype is the visual blueprint the backend is built from
