# PhysioCare
## Master Build Plan — The Complete Reconciled Edition
### Aged care system · clinical-first · built through versions toward complete facility management

**Built by Abdelrahman Abdelaal** — Physiotherapist, Roshana Care Group (3 Sydney sites) · Self-taught full-stack developer since 26 December 2025

**This edition supersedes all previous build plans** (16 June, 23 June "FINAL", 29 June "UPDATED", and the "V2" and "2026–2028" drafts). It reconciles every one of them, and folds in everything from the project files (including the full Ideas bundle), the July architecture work, and the strategic layer — so nothing is lost in one place.

**HOW TO READ THIS:** Every feature uses three lines — **WHAT IT IS** (plain language), **WHY IT MATTERS** (the clinical or business reason), **WHO BENEFITS** (the person it helps). No jargon assumed. Anyone can read this document.

---

# PART 0 — THE VISION AND THE SPINE

**PhysioCare is an aged care system.** Not a physiotherapy tool. Not a vague "global healthcare platform." It is a system for aged care — but, eventually, the *whole* of aged care: every clinical and operational thing a facility does.

**The entry point is clinical.** Version 1 is the clinical documentation core — tick-based assessments, cross-validation between forms, trigger cascades, auto-assembled progress notes, and the real incident pathways. Clinical is first because that is where the pain is sharpest, the evidence is strongest, and the founder's own expertise is deepest.

**It grows through versions.** Clinical core first, proven in a pilot. Then outward — the operational layers (staff, equipment, laundry, cleaning, compliance), the intelligence layers (AI features), the integrations (My Health Record, funding systems, medication systems), and the hardware layer — each added in its own version, on the foundation the previous one proved.

**The destination is a complete aged-care management system** — one platform managing everything a facility does, clinical and operational, replacing the fragmented stack of separate systems facilities run today. That destination is stated honestly as a multi-year arc, not crammed into v1.

**The core insight — "ticking, not typing":** replace free-text prose documentation with structured checkboxes and auto-populated forms that assemble into readable notes. A new resident assessment currently takes 2–3 hours of typing after a 10–15 minute clinical session. Structured ticking reduces this to approximately 15 minutes, and produces cleaner data that can be validated, searched, and analysed.

**The defensible differentiator — clinical reasoning as computable rules:** no existing Australian aged care platform (iCare, Leecare, eCase, Telstra Health, AlayaCare, Manad Plus) implements **field-level cross-validation** or **trigger-based conditional form generation**. They are all filing cabinets — structure without cross-checking. PhysioCare encodes the clinical reasoning that currently lives only in staff memory. That is the moat.

**The one discipline that protects all of it:** finish the clinical core, prove it in a pilot, *then* expand. Everything downstream — grants, partnerships, integrations, AI, hardware — waits patiently behind a working, evidenced v1. Scope creep is the single biggest risk to this project. This document is organised to hold that line.

---

# PART 1 — CURRENT STATUS (what is real today)

The system is live and working:

- **Frontend:** https://aged-care-ui.vercel.app (Next.js, Vercel)
- **Backend:** https://aged-care-physio-mvp.onrender.com (FastAPI, Render)
- **Database:** Supabase PostgreSQL, Sydney servers
- **43/43 automated backend tests passing** — every endpoint confirmed working
- **13/15 browser tests passing** (2 remaining are test-selector bugs, not real problems)
- **Three roles working:** Admin, Senior Physio, Physio — each sees the right things
- **Assessment versioning working:** updating an assessment auto-archives the old version rather than deleting it
- **Full post-login flow:** Login → Welcome → Home → Dashboard
- **Physio and Mobility assessment pages:** read-only view, edit mode, save-as-new-version, archive all working
- **Reports page** working for Admin and Senior Physio

**Key testing finding:** small local AI models (Phi-3) fabricated patient details when given minimal input. This confirmed the decision to use the Anthropic Claude API for production AI — hallucination risk is too high with smaller models. A real test, not a theoretical concern.

**iCare data audit complete:** every resident data field from the real iCare system has been extracted and mapped. This audit is the foundation for the trigger table and cross-assessment rules — every rule built from real form fields, not assumptions.

**Tooling:** AI-assisted coding via Cline (VS Code) + GLM Coding Pro (Z.ai). Data analysis via pandas + Google Colab. Diagrams via mermaid.live and the "Markdown Preview Mermaid Support" VS Code extension.

**Repos:** `Abdelrahman-97/Aged_care_physio_mvp` (backend), `Abdelrahman-97/aged-care-ui` (frontend).

---

# PART 2 — THE VERSIONED ROADMAP

| Version | Theme | What it delivers |
|---|---|---|
| **v1** | **Clinical documentation core** | Tick-based assessments, cross-validation engine, trigger cascades, four entry points, auto-assembled progress notes, real incident pathways, the admission cascade. This is the pilot. |
| **v2** | **AI intelligence layer** | AI note generation, the AI inconsistency checker, dual RAG safety foundation, voice-to-note, the clinical agents. Additions on top of a working deterministic system. |
| **v3** | **Operational layer** | Staff time tracking, attendance verification, carer allocation, welfare/repositioning/sighting QR system, equipment tracking, laundry, cleaning verification, call-bell audit. |
| **v4** | **Compliance & integration layer** | CompliSpace replacement, BestMed integration, My Health Record integration, AN-ACC optimisation, MOA/NACMQIP automation, immutable audit logging. |
| **v5+** | **Hardware & frontier layer** | The connected goniometer, smart walker, and the full sensor toolbox; computer vision; the research/side-project tools. |

**Nothing in v2 and beyond is required for the pilot or the first grant.** The clinical core (v1) is a complete, valuable, evidence-generating system on its own. Everything after is expansion.

---

# PART 3 — VERSION 1: THE CLINICAL CORE (the current build)

This is what is being built now. Everything here runs on deterministic rules — **no AI is required for any of it.**

## 3.1 — The foundation features

### Structured Forms — Ticking Not Typing
**WHAT IT IS:** Instead of typing free-text notes, staff select from structured options — tick boxes, dropdowns, chip selectors — pre-populated with clinically relevant choices personalised to each resident's active care plan. Completed checklists assemble into a readable note automatically.
**WHY IT MATTERS:** A new resident assessment drops from 2–3 hours to ~15 minutes. It also produces clean, consistent, searchable data instead of free text that can't be analysed.
**WHO BENEFITS:** Physios, nurses, and carers who currently spend hours after their shift typing documentation.

### Resident Summary Dashboard
**WHAT IT IS:** Each resident has an auto-updated summary card showing current status across pain trend, falls risk, mobility, compliance, and cognition. Updates every time an assessment is saved. Opening a new assessment pre-fills previous answers so the clinician only updates what changed.
**WHY IT MATTERS:** Understanding a resident's status currently means reading multiple separate documents. This gives a one-screen snapshot that's always current.
**WHO BENEFITS:** Physios, nurses (quick status check), CNMs (facility overview), management (compliance snapshot).

### The Four Entry Points *(July architecture — in no previous build plan)*
**WHAT IT IS:** The whole system springs into action from one of four real events, each mapped to Roshana's actual facility pathways: **Admission** (new resident arrives), **Fall** (Post Fall Management Pathway), **Skin event** (Skin Integrity Compromise Event), and **Deterioration** (Deteriorating Resident pathway). Nothing else opens the system on its own; everything after an entry point is dependency-driven and trigger-driven, never date-driven.
**WHY IT MATTERS:** This is the true shape of clinical work. Forms aren't done once and filed — real events reach back in and bring the right chain of forms back to life, automatically, on the facility's own protocols.
**WHO BENEFITS:** All clinical staff — the right forms appear at the right moment without anyone remembering which ones.

### Admission Cascade — Dependency-Driven, Not Date-Driven *(July architecture)*
**WHAT IT IS:** When a resident is saved as "arrived," the assessment set opens in the order the *dependency chain* requires — not on a calendar. A form stays locked (with the reason shown) until the forms it reads from exist. Background Diagnosis → Cognition/MMSE → Sensation → PT → Mobility → ADL/FRAT/etc., each unlocking the next. Charts (bowel 7-day, urinary 3-day) run from admission and unlock their assessments when complete.
**WHY IT MATTERS:** Roshana's own admission checklist uses calendar days (Day 1, 5, 11, 28), but the honest driver is data readiness — the Ballarat Bowel assessment *literally cannot* be completed without 7 days of chart data. Dependency-driven unlocking is more rigorous and never breaks when a resident arrives on a Friday or a specific nurse is off.
**WHO BENEFITS:** Nurses (never face a form they can't properly complete), CNMs (admission completeness tracked automatically).

### Two Save States — Profile vs Arrived *(July design)*
**WHAT IT IS:** A new resident can be saved two ways — "Profile only" (record exists, nothing fires, used before arrival) or "Arrived at facility" (fires the whole admission cascade). The arrival save is the single trigger for everything.
**WHY IT MATTERS:** A family can pre-register weeks ahead, but nothing clinical starts until the resident is physically present. Clean, honest, matches reality.
**WHO BENEFITS:** Admin and CNMs managing intake.

### Pre-Admission Family Email Intake *(confirmed v1 scope)*
**WHAT IT IS:** When a resident is added, the family receives a secure emailed form covering what only they know — food preferences, routines, cultural/religious needs, life history, what calms and upsets the resident, usual bowel pattern, funeral arrangements, marital status. Their answers become prefills on the Background Form, marked "from family — please confirm."
**WHY IT MATTERS:** Every downstream form has history/preference fields. None should ask from scratch — they pull from what family already provided. The nurse confirms, never silently trusts.
**WHO BENEFITS:** Families (heard, involved early), nurses (start from filled forms, not blank), residents (care that fits them from day one).

### The Background Form + Document Intake *(July design)*
**WHAT IT IS:** One canonical Background Form holds the resident's baseline. The family email fills a subset. A documents column lets the nurse open uploaded PDFs (discharge summary, ACAT) and either read-and-type or use OCR to auto-fill matching fields ("from [document] — confirm"). Tickable wherever options are defined; typed only for identifiers and genuinely individual answers. Flexible-with-rules: the nurse can save incomplete, sees on-screen which critical fields are still needed, the save is logged, and the task stays in her queue until complete. The RN task queue stays locked until all *critical* fields are filled.
**WHY IT MATTERS:** Real admission is chaotic. Blocking urgent care behind perfect paperwork is wrong; losing track of missing data is also wrong. This is flexible in the moment, rigorous in the record.
**WHO BENEFITS:** Nurses (work the way nursing actually works), CNMs and auditors (every incomplete save is timestamped and visible).

### Observation Parameters & Alerts — GP-Sourced *(July gap fix)*
**WHAT IT IS:** A Background Form section holding each resident's baseline min/max for pulse, BP, blood glucose, oxygen saturation, respiratory rate, weight, temperature — plus per-parameter alert toggles. **The GP is the source:** the admission GP referral carries this form; the GP sets the ranges; the returned values pre-fill "from GP — confirm." The nurse confirms, never invents the numbers.
**WHY IT MATTERS:** This is the engine of the whole alert and deterioration system — an observation is only "abnormal" relative to *this* resident's baseline. Clinically, only the GP should decide what abnormal means for a specific resident. Until the GP returns ranges, the alert system stays partially inactive (same as family email — it waits for its source).
**WHO BENEFITS:** All clinical staff (accurate alerts), residents (safe deterioration detection).

### Administrative & Financial Block — Admin-Filled *(July gap fix)*
**WHAT IT IS:** A separate Background Form section for pensioner status, DVA card details, private health insurance, ambulance membership, transport scheme, diabetic association number, admission source, previous residence, and the four My Health Record consent toggles (advance care directive / event summary / hospital transfer / shared health summary upload approvals). Filled by admin, not the nurse. Consent toggles are legal permissions signed at admission.
**WHY IT MATTERS:** Captures every real iCare field a facility needs, without cluttering the clinical flow or burdening the nurse.
**WHO BENEFITS:** Admin, billing, compliance.

## 3.2 — Field-Level Cross-Validation Engine — THE MOAT

**WHAT IT IS:** A set of IF/THEN clinical rules that run automatically across assessment forms to flag inconsistencies. Examples: if FRAT scores High risk, the medication chart is checked for falls-risk medications; if weight and BMI are both recorded, the calculated BMI must match the documented BMI; if a wound is present in one form but not mentioned in another, a flag is raised; if a shift note asserts "no pain" on a shift where a PRN analgesic was given, flag it. Encoded as computable logic, not a reminder list. *(16 rules mapped; the master interconnection matrix defines which fields across which forms should logically agree.)*
**WHY IT MATTERS:** No current aged care software does this. Existing systems accept a resident described as "independently mobile" in one form and "requires full hoist" in another without comment. Documentation inconsistency is the number-one finding in ACQS audits. This catches contradictions automatically.
**WHO BENEFITS:** CNMs (audit protection), management (compliance assurance), auditors (confidence the record is internally consistent).
*This is the strongest competitive differentiator in the entire system.*

## 3.3 — Conditional Form Generation & The Trigger Engine

**WHAT IT IS:** The system watches for specific findings and automatically opens the form that's now needed. MMSE below threshold → PainAD required. Wound present → Wound Assessment. Powered wheelchair → Electric Mobility Assessment. Any bed-equipment tick anywhere → Bed Safety opens prefilled. Swelling ticked → Oedema form opens. These fire automatically after each assessment saves.
**WHY IT MATTERS:** Currently a nurse completing an MMSE must *remember* that a low score means also completing PainAD — clinical knowledge that agency and new staff may not have. Automatic triggering removes the dependence on memory.
**WHO BENEFITS:** All clinical staff, especially agency and new employees.

## 3.4 — The Standardised Assessment Forms (with auto-scoring)

Each form auto-calculates its score, interprets it (e.g. "High Risk"), compares to the previous score, updates the Resident Summary, and triggers an alert if it worsens significantly.

- **FRAT (Falls Risk)** — with a 9-item automatic high-risk gate (Parkinson's, postural hypotension, existing pressure injury, significant visual impairment, recent functional change, sedating meds, anticoagulant, cognitive impairment, clinical judgment); any gate item = High Risk, scoring skipped.
- **Detailed Pain Assessment** — location, type, frequency, triggers; trends compared over time; the scale auto-selects (numeric vs PainAD/Abbey) based on cognition.
- **MMSE — Hybrid Digital** — structured scored fields for most items; the write-a-sentence and copy-the-pentagons items done on a tablet canvas with finger/stylus, saved as a timestamped image, shown side-by-side across assessments to visualise cognitive decline. *(MMSE is currently done on paper at Roshana.)*
- **Braden Scale** — 6-item pressure injury risk with its own auto-high-risk gate; most sub-scores read-through from other forms.
- **MNA — Nutrition** — screening gate to a fuller assessment; most items read-through; only MAC and calf circumference measured fresh.
- **Goal Setting** — SMART goals with tracked review dates and automatic reminders.
- **Seating & Positioning** — correct positioning and equipment needs.
- **Sensory Assessment (Pain Modalities)** — which modalities (heat, cold, TENS, ultrasound, wax) are safe; a hard safety gate that blocks unsafe modalities downstream.
- **DEMMI** — mobility for residents with dementia (observation-based).
- **Berg Balance Scale** — 14-item balance; strongest single predictor of falls.
- **Physical Mobility Scale (PMS)** — required for AN-ACC funding.
- **Repositioning Chart** — the two-hourly clock (back/right/left), each turn ticked, missed slots visible.
- **Best Physiotherapy Assessment Bundle** — TUG, Berg, SPPB, gait speed, 5× sit-to-stand, combined with incident history, medication context, continence, and environment — comprehensive enough to satisfy auditors who require clinical reasoning, not just a risk score.

## 3.5 — The Full Nursing Assessment Form Suite

63 structured forms across 6 clinical domains, each mandatory or conditional based on clinical status, with the system flagging which are required and which are triggered:

- **Sensation & Pain (5 forms)** — Pain & management plan, PainAD (auto-triggered when MMSE low), Sensation & Upper Limb function, Sensory assessment for pain modalities, Baseline pain score.
- **Nutrition (3 forms)** — Dietary assessment, MNA, Enteral feeding (triggered on tube feeding).
- **Injuries & Wound (5 forms)** — Braden, Skin Integrity, Wound Assessment (triggered by a wound), Oedema management (triggered by oedema), Skin Integrity Issue Identifier (on admission/return from hospital).
- **Falls & Mobility (9 forms)** — ADL, Barthel ADL Index, Mobility, PMS, Physiotherapy, FRAT, Bed Safety, Seating & Positioning, Electric Mobility.
- **Behaviour & Psychological** — Behaviour assessment & care plan, Cognition, Communication, MMSE, GDS/Cornell depression scale, Psychotropic medication assessment, Palliative care.
- **Continence** — Ballarat Bowel & Bladder (frequency, type, management, referral), gated behind chart completion.

## 3.6 — The Real Incident Pathways *(July architecture — in no previous plan)*

### Post Fall Management Pathway
**WHAT IT IS:** The three real Roshana pathways — Pathway 1 (witnessed, no head strike), Pathway 2 (unwitnessed), Pathway 3 (head strike) — with actual observation schedules (P3: neuro obs 15-min first hour → 4-hourly ×24hr → BD ×3 days). **A hard rule:** any resident on anticoagulant or antiplatelet therapy is forced to Pathway 3 automatically, regardless of head strike — the system reads the medication chart and selects the pathway so nobody has to remember at 3am that the resident takes warfarin. RN red-flag screen first (bleeding, deformity, bone protrusion, shortened/rotated limb, can't weight-bear → immediate hospital). RN and AIN duty lists deal themselves out. The incident form's follow-ups each reopen the right form (FRAT, Mobility, Skin, charts, referrals); fracture/head injury → Facility Manager auto-notified.
**WHY IT MATTERS:** Falls are the most common serious incident in aged care. This encodes the facility's real protocol so the rules that matter most never depend on memory.
**WHO BENEFITS:** All clinical staff, residents (correct monitoring), CNMs (the system can honestly answer "was the correct pathway followed?" from its timestamps).

### Skin Integrity Compromise Event
**WHAT IT IS:** Five event types (pressure injury, skin tear, IAD, bruise/haematoma, other) → the five-step chain (assess & document → incident form → update Skin Integrity → Wound Assessment [auto-skipped for bruise] → Wound Chart with photo). Wound stage/category is **bidirectionally synced** between Wound Assessment and Wound Chart — one canonical value, change either side and the other updates (logged, confirmed). Two endings: healed (photo, archive, and clean every care-plan reference to the wound) or not-healing (GP, specialist, swab, PT/OT, dietitian). A psychological-impact question captures the human side, notifying the CNM if the resident is withdrawn/anxious.
**WHY IT MATTERS:** Wound documentation is one of the most audited areas; this ensures the right forms at the right time, care plans updated, and nothing stale left behind.
**WHO BENEFITS:** Nurses, wound specialists, auditors, residents.

### Deteriorating Resident Pathway
**WHAT IT IS:** The fourth entry point — not a fall, not a wound, just "not himself." RN duty list (full obs, BGL, consult AINs/RN/senior team, notify doctor and family, arrange care plan, ambulance *only if GP/family advise*) and AIN list (comfort, obs hourly×4 → 4-hourly×24 → BD×3 days, urinalysis for MSU, close monitoring, report behavioural change) deal themselves out from one tick, obs schedule pre-loaded.
**WHY IT MATTERS:** Catches decline early, on the facility's real protocol, without waiting for a fall. In aged care, ambulance isn't automatically right for a frail resident — the protocol says so, and the system respects it.
**WHO BENEFITS:** All clinical staff, residents.

### SIRS — Government Reporting Layer
**WHAT IT IS:** Eight reportable incident categories (unreasonable force, unlawful sexual contact, psychological abuse, unexpected death, stealing/coercion, neglect, restrictive practices, unexplained absence). When the CNM sets a risk rating, the system asks: reportable? which priority? Priority 1 = 24-hour clock; Priority 2 = 30-day clock. A visible countdown, not a memory task.
**WHY IT MATTERS:** A statutory reporting deadline should never live in someone's memory.
**WHO BENEFITS:** CNMs, facility management, compliance.

## 3.7 — Progress Notes: Written By The Day Itself

**WHAT IT IS:** Almost nobody "writes" a note. The physio ticks his SOAP plan (each item Done + short outcome / Not done + why / Declined + why) → assembled into a note that can't drift from the plan. Everyone else's notes assemble from chart ticks, medication completions, and assessment changes. On a quiet day the note is NOT blank and does not say "no change" — every active assessment writes its current state as a full sentence with the resident's real data ("continues on minced-moist diet, full assist, tolerating well; mobility unchanged, standing lifter; skin intact, repositioned two-hourly…"). The full picture, every day. Notes are ISBAR-shaped, so handover sheets and the 10-minute shift huddle assemble from the same data.
**WHY IT MATTERS:** Analysis of 1,597 real facility notes showed ~55% is already machine-generated; the human-written 45% is highly formulaic (night welfare notes are ~95% tickable, six-slot structure). Ticking is 5–10× faster than typing, with zero spelling errors and clean structured data.
**WHO BENEFITS:** Everyone who writes notes — hours returned per week.

## 3.8 — Dignity of Risk (the single register)

**WHAT IT IS:** Built on Roshana's real DoR form. **Single signatory** — the consumer signs if they have capacity (checked from the Cognitive Summary), otherwise the substitute decision maker signs. A professionals-aware tick list (GP, Speech Path, Physio, OT, Dietitian, CNM) matches exactly which forms can trigger a DoR. "The consumer…" sentence sections auto-draft from the triggering context. One record per choice, context-labelled, all visible in one CNM register.
**WHY IT MATTERS:** Residents have the right to informed choices that carry risk; the facility must document them proportionately. The real form has one signatory, not the NOK→Guardian→GP chain earlier drafts assumed — corrected against the actual document.
**WHO BENEFITS:** Residents (autonomy respected), CNMs (one register of every risk-choice), auditors.

## 3.9 — Referrals, Charts, Care Plan

- **Referral Engine** — ~20 auto-suggest points across the system pre-draft the reason; two skins (Allied Health + GP), one lifecycle (create → save-and-exit → assignee completes outcome → close); urgency band sets follow-up.
- **Charts** — ADL, repositioning, bowel/bladder, pain, observation — each a per-shift tick surface that feeds the notes and gates its assessment.
- **Care Plan** — not written, *assembled*. Every confirmed decision flows into domain-mapped entries; the CNM reviews and finalises rather than building from scratch. Version-controlled.

## 3.10 — Supporting v1 features

- **Multi-Facility Support** — each facility's data private; one login, switch between sites (Roshana has ~20).
- **Welcome & Home Screen** — greeting by name, quote, staff birthday notice; card-based home; role-based colour theming (Admin=teal, Senior Physio=blue, Physio=violet). *Colour is role-based, not gender-based — gender coding was considered and rejected as reductive in a clinical/audit context.*
- **Filter Records by Role or Name** — find notes by author or role, facility-wide or per-resident.
- **Resident Communication & Change Log** — a running timeline of everything relevant to a resident (GP verbal instructions, family concerns, med changes, incident flags), distinct from formal progress notes.
- **Automatic Clinical Alerts** — pain up 3 sessions, falls score rising, assessment overdue >3 months, two documents contradicting, a fall requiring physio update, a significant MMSE drop.
- **Digital Signature Capture** — written (finger/stylus), voice (spoken name/date, transcribed), or verbal ("I confirm" with identity/role/timestamp/IP). Legally equivalent for most clinical documentation in Australia.
- **Categorised Progress Notes with Smart Search & Follow-Up Flags** — every note tagged (Pain, Mobility, Falls, Behaviour, Wound, Nutrition, Family, GP, Medication, Cognitive, Discharge, Other); filterable; a Follow-Up flag surfaces notes needing action until resolved.
- **In-App Data Viewer** — spreadsheet-style grid of records inside the app, no Excel export needed.
- **Clinical Analytics Charts** — falls by time of day, mobility vs pain trend, incident distribution by wing — generated server-side as images.
- **High Falls Risk Room Label** — auto-generated printable wall label (name, room, risk, factors, QR) when falls risk crosses High; the QR links the physical label to the digital welfare-check trail. *Already physically in use at Roshana before being added to the system.*

---

# PART 4 — VERSION 2: THE AI INTELLIGENCE LAYER

**The non-negotiable rule for every AI feature:** the AI drafts, the clinician reviews, the clinician approves, then the system saves. The AI never saves anything without human sign-off. **Study rule:** study a new AI concept for a maximum of two days, then build with it — never study without building.

**None of this is required for the pilot or the first grant.** It is seasoning on a meal that is already complete.

### Dual RAG Architecture — The AI Safety Foundation
**WHAT IT IS:** The AI answers only from two sources — the facility's own resident database and the facility's own approved clinical guidelines. No internet, no Wikipedia, no external source. Enforced at the code level. Every output traceable to a source document.
**WHY IT MATTERS:** Hallucination is the single biggest risk in clinical AI. Restricting the AI to facility data eliminates it by architecture, not by prompting. This is non-negotiable and cannot be relaxed.
**WHO BENEFITS:** Residents, clinicians, auditors, management.

### AI-Generated Clinical Notes from Structured Input
After a clinician ticks a structured form, the system drafts a professional note; the clinician edits and approves; it saves with a permanent "AI-generated, reviewed by [name]" label. 15–30 minutes of typing becomes 30 seconds of review.

### AI Inconsistency Checker
The AI compares all of a resident's documents nightly and flags contradictions (e.g. "independently mobile" vs "requires full hoist"). *The CNM at Roshana currently requests the manual HTML version of this every month.* Automates what she already values.

### Other v2 AI features
Voice Memo to Clinical Note (SOAP from a spoken memo) · Streaming Note Generation (words appear as written) · Nightly Audit Agent (scans every record overnight for gaps) · Care Minutes Calculator (215-min/day target, RN minimums) · MCP Server (lets AI query live data safely) · Real-Time Cross-Discipline Alerts via WebSockets · PII Redaction Before AI Processing (Privacy Act compliance) · AN-ACC Funding Optimisation Advisor · Automated Incident Pattern Analysis *(validated: a manual version sent by the CNM to a GP led to a real medication change)* · Wound Care RAG · AI Wound Assessment Support · Automated GP/Specialist Notification · Clinical Coordination Intelligence · LangGraph Clinical Documentation Agent · Multi-Agent Compliance System (supervisor/researcher/reviewer/writer) · Clinical Reasoning Chatbot (facility-RAG constrained) · Living Guidelines — Email-Triggered Literature Sync (reads journal alerts, screens for relevance, proposes guideline updates for CNM approval).

---

# PART 5 — VERSION 3: THE OPERATIONAL LAYER

Features that expand PhysioCare from clinical documentation toward whole-facility management.

### Welfare, Repositioning & Sighting QR System — HIGH VALUE
**WHAT IT IS:** Each room has a door QR code. A carer's scan records three things at once — repositioned, welfare-checked, sighted. An overdue check raises an alert that cannot be dismissed until the scan is done, and escalates to the senior nurse if ignored. **Design requirement:** the "doesn't stop until scanned" alert needs a circuit-breaker/escalation hierarchy (auto-notify RN after a grace period) to prevent alert fatigue if a carer is genuinely tied up in an emergency.
**WHY IT MATTERS:** Missed repositioning → pressure injury, missed welfare check → unwitnessed fall, missed sighting → wandering — the three failure modes that most often reach coronial inquests. Paper charts can be batch-signed after the fact; this makes it structurally impossible to record a check without physically being at the door at that time. A liability pitch, which closes faster than an efficiency pitch.
**WHO BENEFITS:** Residents (safer), carers (protected from false blame), CNMs and management (audit-proof, legal protection).

### Other v3 operational features
Staff Time Tracking (auto clock in/out, productivity reports, care-minutes proof) · Secure Attendance Verification (GPS / rotating QR / tablet PIN + photo — prevents buddy-clocking) · Carer Allocation & Dynamic Shift Checklists (*framed as protection FOR carers, not surveillance OF them* — the framing determines success) · Equipment Asset Tracking (QR-tagged, prevents double-assignment) · Smart Laundry & Wardrobe Tracking (photo + heat-resistant QR labels; *GPS/RFID rejected — destroyed by industrial wash, fire/battery hazard*) · Digital Cleaning Verification (QR-gated checklists, 10% supervisor audit) · IoT Call-Bell Verification (press-to-response-time audit trail) · Hospital Transfer Analytics (transfer patterns + auto-filled transfer paperwork) · Automated GP & Family Communication (weekly summary emails, immediate alerts for critical events) · Meeting Agenda & Minutes Manager (meetings linked to residents/incidents/compliance) · Smart Outlook Email Organisation (structured subject lines → auto-sorting; AI layer links emails to resident records) · Hardware & Tablet Strategy (~90% tablets $300–600, ~10% desktops $800–1,200; document at point of care).

---

# PART 6 — VERSION 4: COMPLIANCE & INTEGRATION LAYER

### CompliSpace Replacement Layer
**WHAT IT IS:** A governance module covering policies/procedures, staff training tracking, incident reporting, and mapping to the 7 Strengthened ACQS — the four functions Roshana currently runs in CompliSpace.
**WHY IT MATTERS:** Roshana runs three disconnected systems (iCare, CompliSpace, BestMed). A complaint in CompliSpace has no idea a resident fell in iCare. PhysioCare sees all of it in one place. *Incident reporting under the Aged Care Act 2024 has direct legal consequences — this module requires careful legal review before deployment.*

### MOA / NACMQIP Benchmarking Automation *(from chat analysis — in no plan)*
**WHAT IT IS:** The CNM currently downloads Excel from iCare, manually counts data, and uploads to MOA. But **every MOA monthly (59 questions) and NACMQIP quarterly field is already a byproduct of PhysioCare's structured data capture** — so these reports can be generated automatically.
**WHY IT MATTERS:** A recurring manual burden on the CNM, eliminated as a free byproduct of structured capture.
**WHO BENEFITS:** CNMs, facility management, government reporting.

### BestMed Integration
**WHAT IT IS:** BestMed dominates Australian aged care medication management (1,250+ facilities) and covers only medications. Do NOT build a competing medication system — integrate via its API so medication data flows into PhysioCare for cross-referencing (falls risk, mobility trends). *Building a competing med system would need TGA registration, eNRMC conformance, PBS integration — millions of dollars, 2–4 years. Partnership is the correct path.*

### My Health Record Integration *(Phase 3+ — see strategic notes)*
**WHAT IT IS:** The automated pipe pulling hospital records/medications/diagnoses from the national system into the Background Form — the fully-automated version of family-email + document-OCR.
**Reality:** no access fee, but requires ADHA developer registration (paperwork, no personal certificates), NASH PKI security certificates, two testing phases (Notice of Connection + Conformance/Compliance/Declaration), the ISM-based Security Conformance Profile, paid independent penetration testing, and 3-year re-conformance. Mostly security/compliance work, not features. **Roshana can use PhysioCare fully without it** — a nurse views records through Roshana's existing National Provider Portal access and types/OCRs them (the manual path). Design the Background Form "source" pattern so "from My Health Record" slots in later as just another source. *Do not connect unregistered software to the national system via Roshana's access, even for a pilot.*

---

# PART 7 — VERSION 5+: HARDWARE & FRONTIER LAYER

**Philosophy (from the Ideas bundle):** "build models, not products" — buy components once, build small models one at a time, no parallel builds, no premature product thinking. "Convert existing equipment (walkers, beds, belts) rather than replace it." Foundation: ESP32 for low-power sensing + Raspberry Pi as local hub. Purpose: learning and intuition, not immediate commercialisation. Parked ideas are documented, acknowledged, not actively built — to prevent overload and burnout.

### The strongest near-term hardware concept
**Connected Goniometer — Automatic ROM Measurement:** a sensor on a standard goniometer auto-detects the stable joint angle (<1° movement for 2 seconds) and sends it to the app; the physio confirms before saving (never autonomous). Prototype: IMU (MPU-6050/BNO055) ~$50–100 AUD; production: rotary encoder in the hinge. Strongest because it's simple, easy to validate, and fits directly into existing workflow.

### The full hardware toolbox *(from Ideas bundle — most in no prior plan)*
Smart Walker Sensor (IMU + pressure, gait instability/fall precursors) · Smart Shoe / in-shoe sensors (foot loading, gait phases, asymmetry) · Waist-Worn Sensor (fall detection, motion profiling) · **Airbag / Hip-Protection** (waist sensor triggers hip cushion on fall — *parked: high mechanical/timing/safety/regulatory complexity*) · Smart Cushion (pressure + sitting duration → reposition alerts) · Pressure Mapping & Relief (map high-load areas, possible offloading) · Smart Bed-Exit Alert (load sensors under bed legs, no camera — for dementia residents at night) · Transfer Quality Checker (IMU on transfer aids detects jerky/unsafe transfers) · Smart Gait Belt (tension sensor measures carer force — manual-handling safety, staff education) · Repositioning Compliance Tracker (button/NFC tap logs turns) · Smart Wheelchair Anti-Slide (detects forward pelvic sliding) · Smart Mobility Score (derived daily metric: steps + transfers + sitting duration + movement frequency).

### Frontier software/AI *(from Ideas bundle)*
Voice-to-Risk Assessment (speech → structured falls/PI/mobility assessment) · AI Physio-Clinic Intake Chatbot (text/voice website intake — categorises MSK/neuro/sports, stores, suggests evidence-based options to the physio) · Camera-Based Exercise Monitoring (form correction for home exercises) · Image-to-Instruction Documentation Agent (upload images → extract, structure, save) · Computer Vision Pose Estimation (depth-sensor gait analysis — pre-fall) · AI Computer Vision Fall Detection (thermal/radar, privacy-safe, ~30s bed-exit prediction, incident clipping — *premium tier, IT approval + Privacy Act considerations*) · Vitalcare IoT Webhook Integration (use existing facility sensors) · Smart Wound Analysis (photo → size/colour/inflammation/healing trend; *depth needs a depth camera or reference marker — 2D can't measure depth reliably*) · AI Phone Caller (Bland.ai post-discharge family follow-up) · VR Pre-hab/Rehab (AI-guided balance/strength, adjusts to heart rate).

### The research toolset (side projects — different build philosophy: Claude designs, GLM implements)
Dysarthria ASR (personalised speech recognition for impaired speech — stroke, Parkinson's, CP, ALS, TBI; a fine-tuning/ML problem, not hardware; *highest ML-learning value of all ideas*) · Biostatistics AI Agent (study design, test selection, interpretation, manuscript-ready output) · Systematic Review AI Agents (search, screening, extraction, risk-of-bias, synthesis) · Complete AI Research System (end-to-end: idea → protocol → review → stats → manuscript → submission) · AI Research Statistics Assistant (upload Excel → analysis plan → Python/R script in Colab → APA results; monetise pay-per-analysis) · Physiotherapy Latest-Updates Agent (tracks new research, flags practice-changing findings) · FES/NMES Smart Prototype (opto-isolated, sensor-triggered stimulation — learning only).

---

# PART 8 — STRATEGIC & BUSINESS LAYER

*(Full detail in PhysioCare_Strategic_Business_Notes.md. Summary here.)*

**The honest frame:** everything in this part is downstream of a working v1 and a pilot. It should never pull focus from the build.

### The path to market
1. Finish v1 (clinical core) · 2. Climb the evidence ladder · 3. Run a pilot · 4. Then grants, partnerships, integrations.

### The evidence ladder (gather proof without a formal pilot)
- **Rung 1** — show the prototype, get reactions (no approval needed; the CNM using the HTML checker monthly IS this).
- **Rung 2** — try it with dummy data, time it (no real data, no privacy issue).
- **Rung 3** — use it in your own physio practice (careful once real data is involved).
- **Rung 4** — formal pilot (needs full Roshana approval, governance, privacy sign-off).
- Safe right now: Rungs 1 & 2. The line never to cross without checking: real resident data = privacy territory, always.

### The Roshana pilot
Pilot conversation targeted for August 2026. Script: informal opening (your own workflow pain) → 10-minute demo (ticking not typing, the inconsistency checker catching a real contradiction, a note generated in 30 seconds, the CNM dashboard) → the ask (60-day free trial, no payment, no commitment). Zero financial risk removes the approval barrier. **Backup Validation Plan:** if Roshana declines, validate on realistic synthetic resident data across every feature — sufficient, with the CNM time-saving confirmation, for the ARIIA grant application.

### ARIIA Accelerator Grant
Up to $100,000 (ex GST), matched co-contribution, 12-month, competitive (10 in 2025). **Must include an aged care organisation AND a research organisation** — so the applicant is **Roshana + a university partner + you as innovator** (reduces the relevance of personal visa status, but confirm). Funds "expansion of approaches with evidence of success" — post-pilot scaling, not initial build, not feature count. Next round date not published — email ariia@ariia.org.au to confirm and register interest. Study the funded projects (Bolton Clarke decision-support, La Trobe PCAT, AMCS "AI minimising paperwork") as application templates.

### IP ownership & personal benefit — the urgent foundational gap
Building while employed at Roshana risks employer ownership claims. **Before going much further:** (1) read your employment contract on IP; (2) check visa conditions on founding a company/equity/partnership; (3) get one hour with an IP + employment lawyer — the highest-return hour available. Keep the discipline: build at home, own equipment, de-identified data only. The vision (lead a healthcare-tech company; partner with Roshana) is legitimate but must be structured from strength — after IP clarity and evidence — not by offering "free forever + a share" now, from the weakest position.

### Regulatory strategy — TGA positioning
PhysioCare is a clinical decision **support** system, not a decision **making** system. The AI always suggests, the clinician always decides, the system always documents. This keeps PhysioCare outside TGA Software-as-a-Medical-Device regulation for all current and planned features — a deliberate strategy enabling deployment at Roshana without regulatory approval. If a future feature makes autonomous decisions, TGA consultation is required first.

### Commercial estimate
Roshana ~20 facilities; current cross-system spend ~$70,000–120,000/month. PhysioCare replacing 3 systems at ~$3,000/facility/month across 20 = ~$60,000/month from one corporate client. Pricing: Australia $500–2,000/facility/month; Gulf/Saudi $400–3,000 USD/month. *Time-saving figures (e.g. 60–100 hours/week across staff) are unverified projections until the pilot measures them — must be labelled as projections in any pitch or grant.*

---

# PART 9 — EVIDENCE & PROOF OF CONCEPT

Real, dated, documented events — not hypotheticals.

1. **CNM inconsistency checker — a full shift saved.** The CNM requests the manual HTML checker monthly. In her own words: doing it manually would take the whole day (8-hour shift); with the HTML file it took 1–2 hours. ~6–7 hours saved per month. The most important validated data point — real clinical impact, confirmed by a senior clinician, in her own words.
2. **Real contradiction in official documents (17–18 June 2026).** A Telstra Health care plan: Summary Care Plan said "Last evaluation: -" (blank) while the Extended Care Plan said "Last evaluation: 28 Apr 2026." Two official documents, same resident, consecutive days, contradicting. Exactly what the inconsistency checker catches.
3. **18 months of history buried in one paragraph.** Seven wound/fall events (Jan 2025–May 2026) recorded as one free-text paragraph — no dates, no severity, no resolution. Unsearchable. Exactly what structured forms solve.
4. **Medication-falls pattern invisible without cross-analysis.** 12 of 13 falls (Jan–Jun 2026) occurred in the 30–60 minute end-of-dose trough of a Levodopa/Carbidopa regime. Invisible in either dataset alone. No current software surfaces this.
5. **Risk rating blank in 10 of 13 incident reports** despite being mandatory — a real data-quality failure in a live system. Structured validation prevents it.
6. **"Not using her wheeled walker at the time of the fall"** appears in ≥5 of 13 incident narratives — the single most actionable recurring finding — existing nowhere as a countable field.
7. **Two-day nurse overtime (18–19 June 2026).** A nurse stayed until 5pm and 5:30pm (shift ended 2:30pm) to write notes, call family about a medication change, coordinate with pharmacy, and cascade form updates after a resident removed a cast — all automated by this system.
8. **Pharmacist validation.** The facility pharmacist, unprompted, called the current iCare system "terrible." A third independent professional confirming the gap.
9. **Jillian Farmer, 25 June 2026** — fourth fall in 6 weeks; the RN's incident form carried an 11-item post-fall checklist all initiated manually. PhysioCare triggers every one from a single structured submission.
10. **Progress-notes analysis** — 1,597 real notes across sources; ~55% already machine-generated; night welfare notes ~95% tickable (fixed 6-slot structure). Confirms the ticking thesis on real facility data.

---

# PART 10 — GOVERNMENT ALIGNMENT

Verified figures, presented as facts:
- Allied health care minutes in Australian aged care have never exceeded 4.6 min/resident/day since 2022 — about half the level the Royal Commission criticised in 2019.
- ~25,000 additional allied health professionals estimated needed by 2033.
- The Aged Care Act 2024 (commenced Nov 2025) makes multidisciplinary team care mandatory where needed.
- The Aged Care Data and Digital Strategy 2024–2029 sets 8 government priorities; this system's design addresses all 8.
- $290M allocated for aged care ICT sustainment in the 2026–27 federal budget.
- Total healthcare/aged care investment up $1.4B between 2024 and 2026.
- TGA actively consulting on AI-enabled medical device regulation (2025–2026).

---

# PART 11 — COMPLIANCE ROADMAP

- **Stage 1 (2026, current):** data in Australia (Supabase Sydney), role-based access, basic audit trail. No formal certifications yet — correct decision to preserve build speed.
- **Stage 2 (2027, commercial readiness):** Government Care Minutes API, immutable audit logging, HL7 FHIR, Privacy Policy/ToS/DPA, ISO 27001 gap analysis.
- **Stage 3 (2028, government & clinical alignment):** ISO 27001 certification, My Health Record integration, full FHIR, AHNAT alignment, restrictive-practices documentation, TGA classification assessment, third-party penetration testing.
- **Stage 4 (2029, government tender eligibility):** hospital/state network interoperability, procurement panel registration, complete ACQS compliance, national-scale infrastructure.

---

# PART 12 — OPEN DECISIONS & HONEST RISKS

**Open technical decisions (resolve consciously, don't leave ambiguous):**
1. **Archived records:** the built system uses `is_active` (true/false); some earlier docs described a `deleted_at` timestamp. **Resolution: use `is_active`** — it's what's built — applied consistently to all models.
2. **AI timeline:** one earlier doc said "zero AI June/July"; another started AI infra in July. **Resolution: the deterministic rules engine comes first and delivers almost all the value; AI is a later layer (v2).** This matches every decision made since.

**Open build gaps (known, don't block sketching/design):**
- OT Assessment form (an ADL precondition, doesn't exist yet — build a minimal version).
- Weight Chart formalisation (MNA/BMI depend on it — small).
- Infection Report, Smoking Habits, Line Management, Behaviour Support Plan — placeholder forms triggered by other forms.
- Medication ATC lookup (needed by FRAT, Braden gate, Ballarat — curated table + fuzzy match, MVP-critical).
- "Ballert" → "Ballarat" rename across older workflow docs (canonical spelling per facility posters).

**The honest risks:**
- **Scope creep** is the number-one risk. The Ideas Vault discipline exists to contain it: new ideas are captured and deferred, not built, until the clinical core is proven end-to-end.
- **Ideas already exist commercially** — but every incumbent follows the filing-cabinet pattern; none implements cross-assessment validation with contributing-factor triggers. The race to be biggest is decided; the race to build something genuinely useful at Roshana is not.
- **Doing this alone** — a big vision, a full-time clinical job, a solo build, and money/ownership questions is a lot for one person. Real human support (GP, counsellor, trusted friend) matters more than any feature. This is recorded deliberately.

---

# THE ONE THING TO REMEMBER

The clinical core (v1), running on deterministic rules, delivers almost the entire value of PhysioCare — and it's mostly built. Everything else in this document — AI, operations, integration, hardware, grants, partnership — is expansion that waits patiently behind a working, evidenced pilot. The only thing that turns any of it from ambition into reality is the close-up, doable work: the next page, the next form, the backend. That work is yours, and it is the whole game.
