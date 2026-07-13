# PhysioCare — The Complete Workflow Cascade
## Every workflow, every trigger, every dependency. No dates.
### Ready to sketch pages from.

**Sources:** every workflow doc built during architecture (Bed Safety, FRAT, PT, Mobility, ADL, Skin Cluster, Nutrition Cluster, MMSE/Cognition, Sensation & UL, Sensory Pain Modalities, Pain, Seating, Electric Mobility, Respiratory, Referrals/Incidents/Charts) · the sourced story (all 20 parts) · the Roshana pathway posters (Post Fall, Skin Integrity Compromise Event, Deteriorating Resident, SIRS) · the real DoR form.

**The design principle in one line:**
> Forms open when their sources exist. Forms trigger other forms when specific things are ticked. Nothing waits for a calendar day. Nothing waits for a person to remember. The system's own logic decides what appears next.

---

## THE FOUR ENTRY POINTS

Everything in PhysioCare starts from one of these four events. Nothing else opens the system on its own.

| Entry point | Fired by | What wakes |
|---|---|---|
| **Admission** | New resident arrives (perm or respite — same set) | The full assessment cascade below |
| **Fall** | Anyone flags a fall / near-miss | Post Fall Pathway (Section D) |
| **Skin event** | Anyone flags a skin issue | Skin Integrity Compromise Event (Section E) |
| **Deterioration** | AIN or RN flags "not himself" | Deteriorating Resident Pathway (Section F) |

Everything after these four entry points is *consequence* — dependency-driven, trigger-driven, never date-driven.

---

# SECTION Z — THE ALLOCATION FOUNDATION (v1)
## Who sees what. The layer everything else routes through.

*This runs underneath the four entry points. It's why the admission RN/AIN lists (A.1) appear on the right person's screen and not everyone's. Placed first because task-routing across the whole system depends on it.*

## Z.0 — The firm boundary (what this is NOT)

**This is NOT a rostering system.** It does not handle sick leave, shift swaps, availability requests, award rules, overtime, or fatigue rules. Those are the hard rostering problems — deliberately out of scope for v1, planned for later. The system **produces a weekly allocation and runs each day by it.** Roster disruptions are handled by humans outside the system for now.

## Z.1 — The staff database

Every staff member is a record:
- Name
- Role — one of: **RN · AIN · CNM · Physio · Admin** (the clinical-field roles for v1)
- Facility / site
- **`is_active` flag = availability** (reuses the existing field). Active = in the allocation pool. Inactive = excluded (extended leave, departed). This is how availability works in v1 — when proper leave/availability handling is built later, it hangs off this same field.

## Z.2 — The hierarchy everything routes through

```
Wing
 └── Rooms
      └── Resident (one per bed)
           └── Tasks (generated from that resident's assessment forms)
```

Staff are allocated to **wings**. Residents inherit their wing's allocated staff. Tasks route to whoever is allocated to that resident's wing **for the current shift.**

**Current scale (v1):** 3 wings · each wing 10 beds/residents · each wing per shift needs **3 AINs + 1 RN**.

## Z.3 — The shift structure

3 shifts per day (AM / PM / Nocte) × 7 days = **21 shifts per week**, per wing.

## Z.4 — The weekly allocation flow (AI generates → human approves → publish)

1. **AI generates** the weekly allocation from the active-staff pool (`is_active = true`), meeting each wing's per-shift requirement (3 AINs + 1 RN), distributing fairly across the 3 wings × 21 shifts. *(For v1 this is a constraint-distribution task — a scheduling algorithm — not open-ended judgment. All active staff are assumed available; availability logic comes later.)*
2. **Human approves** — CNM or Admin reviews the generated roster, adjusts if needed, and approves. **Nothing publishes without this tick.** This is the same golden rule as every AI feature in the system: AI drafts, human approves, then it's saved/published. Allocation affects people's real working days, so the human tick is non-negotiable.
3. **Publish** — the approved allocation goes to the noticeboard (Z.6, Allocation section) and out by email.
4. **The system runs each day by the approved list** — each resident's tasks route to the staff allocated to their wing for that shift.

## Z.5 — What each staff member sees (the routing payoff)

- **AIN** logs in → sees their allocated wing's residents for their shift, and those residents' task lists (admission AIN list, welfare checks, ADL charts, etc.) — **only for their wing.** A staff member on another wing never sees these.
- **RN** logs in → sees their allocated wing's residents and RN-level tasks (admission RN list, incident RN duties) — **only for their wing.**
- **This is exactly why the A.1 admission lists appear where they do:** when a resident arrives, their AIN list appears to the AINs allocated to that resident's wing for the current shift, and the RN list to the allocated RN. Not to all 12 staff — only to the ones responsible.

## Z.6 — The staff noticeboard / platform

A staff-facing home platform, published by **Admin** (allocation content AI-generated then approved), email-connected. Two sections:

- **Allocation** — the approved weekly roster: who's on which wing, which shift, which day.
- **Announcements** — facility news, welcome-new-resident, welcome-new-staff.

*Future:* these become in-app notifications rather than a static board. For v1, the board + email is enough.

## Z.7 — Dependency

```
Staff database (Z.1) + is_active availability
        │
        ▼
AI generates weekly allocation (Z.4.1)
        │
        ▼
CNM/Admin approves (Z.4.2)
        │
        ▼
Published to noticeboard + email (Z.6)
        │
        ▼
Task routing active — A.1 admission lists, welfare checks,
ADL charts, incident duties all appear on the right wing's staff only
```

---

# SECTION A — THE ADMISSION CASCADE

*The assessment order the system enforces on every new admission. Not a schedule — an unlock chain.*

## A.0 — Pre-admission (if family form returned)

Family gets an email with a background form (v1 feature). Comes back holding: history, preferences, allergies, prior diet, smoking status, cultural needs, usual routines — **plus (added from the iCare data audit): usual bowel pattern, funeral arrangements, marital status and partner name, and previous residence details.** **Fills the [BACKGROUND] slot on every downstream form.** Nurse confirms at intake; never silently trusted. No family form? System works with zero pre-admission data — nurse fills as she goes.

- **Usual bowel pattern** (family-sourced) → becomes the baseline the Ballarat Bowel assessment (A.14) reads.
- **Funeral arrangements, marital status, partner name, previous residence** → prefill the Background Form; nurse confirms.

## A.1 — The instant admission is confirmed

**Two lists appear simultaneously — one on the RN's screen, one on the AIN's screen. Neither depends on the other. Both run in parallel.**

*Routing note: these lists appear only to the staff allocated to this resident's wing for the current shift (see Section Z) — not to all staff on site.*

### RN's initial list (unlocked immediately)
1. **Background Diagnosis** — types in from hospital referral / ACAT
2. **Medications entered** — includes any anticoagulant/antiplatelet flag *(this flag will change the post-fall pathway later)*
3. **Baseline Pain score** — Abbey scale auto-suggested if Cognition already exists and shows impairment; otherwise numeric
4. **Skin check** — if any issue ticked → **Wound Chart auto-opens for that location**
5. **Sensation & UL Function — Section A (nurse part)** — vision, hearing, smell, taste
6. **GP notified + Observation Parameter form sent to GP** (see A.1.5) · **Pharmacy notified · Photo uploaded · Consents uploaded**

### AIN's initial list (unlocked immediately, independent of RN)
1. Orientate resident to room and neighbourhood
2. Take observations
3. Weigh + measure — **height is the AIN's measurement here** (both entered → BMI auto-computed → sits waiting for MNA; height also fills the Background Form, read-only)
4. Assist to unpack; unlabelled clothes to laundry
5. Urinalysis on admission
6. Offer menu for next 24h
7. Report back to RN when done

## A.1.5 — Observation Parameters & Alerts (GP-sourced)

**Part of the Background Form, but the GP is the source of truth — not the nurse.**

The admission GP referral (A.1 step 6) **carries an Observation Parameter form**. The GP sets each resident's baseline min/max and decides which trigger alerts:
- Pulse (min/max) · Systolic BP · Diastolic BP · Blood glucose · Oxygen saturation · Respiratory rate · Weight · Temperature
- Per-parameter alert toggle (on/off) for each
- **Medication review date** (also GP-set, travels with this form)

**Flow:** form goes out with the GP referral → GP completes and returns → values prefill the Background Form's Observation Parameters section marked **"from GP — confirm"** → nurse confirms, never invents the numbers.

**Why it matters (this closes a real gap):** an observation is only "abnormal" relative to *this resident's* baseline. These ranges are the source the **alert system and the Deteriorating Resident pathway (Section F) measure against.** Until the GP returns the ranges, the alert system stays **partially inactive** for this resident — same pattern as the family email: the form waits for its source. This is the reason the deterioration/alert engine has something to fire against.

**Dependency:** GP referral sent (A.1) → GP returns → alert engine + Section F baselines active.

## A.1.6 — Administrative & Financial block (admin-filled)

**A separate Background Form section, filled by admin/CNM — NOT the nurse. Locked out of the nurse's clinical flow.**

- Pensioner status · Centrelink/pension number + card expiry
- DVA number · card colour · card expiry
- Private health insurance provider + membership number
- Ambulance membership number · Transport access scheme participation · Diabetic association number · Specialised care number
- **Admission source** (from documents — home / hospital / other facility)
- **My Health Record consent toggles ×4** (advance care directive upload · event summary upload · hospital transfer report upload · shared health summary upload) — legal permissions, signed at admission with the consent forms
- **DOB approximation flags** (day/month/year accuracy) — tucked into the DOB field

**Why it matters:** captures every real iCare administrative field a facility needs, without cluttering the clinical flow or burdening the nurse. None of it gates clinical work; it's billing/compliance/legal data.

## A.2 — Cognition Assessment unlocks next

**Unlocks when:** the RN starts it (no dependencies).

Runs MMSE as evidence → 7-domain Cognition Assessment → **Cognitive Summary paragraph is produced (derived, never typed).**

**The Cognitive Summary is the sole read point for cognition everywhere else.** No other form ever reads MMSE directly. Change here → notification to every form that depends on it.

## A.3 — Sensation & UL Function completes

**Section A** (nurse) already done at admission.
**Sections B + C** (physio) unlock **when the physio opens the app**. B is the somatosensory matrix (region × modality × status). C is fine motor / grasp / dexterity / dyspraxia / dominance.

**Feeds established (canonical sources for):**
- PT Section 16 sensation
- Sensory Assessment for Pain Modalities (region prefill)
- FRAT vision gate
- Braden sensory sub-score

## A.4 — PT Assessment unlocks

**Locked until:** Background Diagnosis exists + Cognitive Summary exists + Sensation & UL Function complete.
*Lock message:* *"PT Assessment locked — awaiting [whichever isn't yet done]."*

Physio walks the 23 sections. What matters for the cascade:
- **Pain ticked** → flows to Pain Assessment & Management Plan · flows to Sensory Modality safety
- **Tone = yes (UL/LL/hand)** → **MAS required** → its paragraphs append back to UL/LL
- **Swelling = yes** → **opens Oedema Management form** · circumferences captured → tubigrip/stocking size auto-suggested
- **Auscultation abnormal** → **notifies nurse to open Respiratory Plan** (accept required)
- **UL findings** → **notification to update Sensation & UL Section C** (ask-to-update loop)
- **Any "affected" tick** → **cascades into Goals** section auto-drafted at the bottom

## A.5 — Berg + DEMMI + PMS (scored functional outcomes)

**Unlock alongside PT.** Three separate scored forms.
- Totals feed PT's functional outcomes section
- Individual items feed drafts of the sitting balance, standing balance, transfers, and ambulation paragraphs in **Mobility Assessment**
- BBS SLS/STS items must equal PT Section 7 fields (EQ)
- BBS total < 45 → sets a threshold read by FRAT

## A.6 — Mobility Assessment unlocks

**Locked until:** PT Assessment complete + Cognitive Summary + Background Dx.
Reads PT LL/gait paragraphs, DEMMI/PMS transfer items, PT transfer paragraphs — everything pre-fills as suggestions.

**§1 Background/cognition ticks** — options pulled from Background Dx and Cognitive Summary
**§2 Transfers** — assistance level ticks + machine (none / Sara Stedy / standing lifter / full hoist); lifter/hoist → **opens sling type + size** from equipment inventory
**§3 Ambulation** — ambulant Y/N; if Y: assistance count + aid from equipment; if ambulation = electric device → **opens Electric Mobility Assessment**
**§4 Bed mobility** — equipment (slide sheets) + assistance level
**§5 Preferences → risk → mitigation** — any risk ticked → **opens DoR (context = mobility)** prefilled

**Cascades on save:**
- Assistance levels → available to ADL Fields 2 & 3
- FRAT gate item "recent functional change"
- Braden activity/mobility/friction sub-scores
- Any machine/sling/aid ticked → **fires Equipment Needed Event**

## A.7 — ADL Assessment unlocks

**Locked until:** Mobility complete + Sensation & UL + Cognitive Summary + Background Dx + PT + OT *(OT form pending — see gaps at end)*.

For each section (Toileting, Bathing, Dressing, Grooming):
- Assistance level suggested from Mobility — mismatch → INCONSISTENCY FLAG (not blocked)
- Equipment from cupboard list — available → "bring to Room X"; gap → **procurement task + interim plan prompt**
- Bathing schedule pulled from preferences
- End-of-form single DoR question → routes to context-specific DoR

**ADL Chart per shift** — carer ticks each item as done / not done. Not-done reasons each fire something (refusal → DoR prompt, missing item → cupboard flag, wrong level → assessment review).

## A.8 — FRAT unlocks

**Locked until:** Cognitive Summary + Background Dx + Sensation & UL A (vision) + Mobility.

**Automatic High-Risk Gate — 9 items — checked first:**
1. Existing pressure injury (from Skin Integrity)
2. Postural hypotension (from Background Dx)
3. Parkinson's / CVA / MS / seizure / peripheral neuropathy (from Background Dx)
4. Significant visual impairment (from Sensation & UL Section A)
5. Recent functional change (from Mobility physio section)
6. Sedating medications (from med chart — ATC lookup)
7. Anticoagulant / antiplatelet (from med chart)
8. Cognitive impairment (from Cognitive Summary)
9. Clinical judgment override

**Any gate item = HIGH RISK. Part 1 scoring SKIPPED entirely.** Part 2 checklist always runs regardless. Part 3 action plan auto-drafts from what fired.

**Action plan cascades:**
- "Sensor mat" ticked → **fires bed-equipment event → Bed Safety opens with it inside**
- Any equipment tick → same rule
- "Medication review required" → **fires GP referral** with reason pre-drafted
- "Physio review required" → **fires Allied Health referral**

## A.9 — Bed Safety Assessment

**Opens the moment ANY bed-equipment tick fires anywhere in the system.** Not scheduled — triggered.
Sources of the trigger: FRAT action plan · Braden interventions (mattress/heel protectors) · Seating (surface) · Respiratory (elevation) · admission itself if the resident arrives with equipment.

Opens **pre-filled with the triggering item and its source label** ("from FRAT, [date]"). Nurse completes the free-text sections (Section 2), the degree-of-risk section (independent of FRAT — separate clinical judgment), and preference/risk questions → DoR (context = bed_safety) if risk documented.

**HARD RULE: full bed rails BLOCKED system-wide.** Not warned. Blocked. This is Roshana policy encoded once, everywhere.

## A.10 — Seating & Positioning unlocks

**Locked until:** PT (posture) + Braden (band) + Pain + Skin Integrity + Oedema (if triggered) + Respiratory (if triggered).

Section A auto-prefills from all above sources with labels shown. Cushioning options SUGGESTED from Braden band + PT posture — never auto-applied. Measurements always fresh. Repositioning wording driven by ability level. Alternating air mattress = suggestion + "requires nurse/physio review" (never automatic).

Equipment ticks → equipment events → potentially into Bed Safety if bed-category.

## A.11 — Weight → BMI → MNA unlocks

**Locked until:** Weight Chart has at least a baseline entry + Cognitive Summary + Mobility (for the mobility item).

**Part 1 Screening (6 items /14)** — 5 of 6 items are read-through:
- Food intake decline → [BACKGROUND]
- Weight loss → Weight Chart
- Mobility → Mobility Assessment
- Psychological stress → [BACKGROUND] + Background Dx
- Neuropsychological → Cognitive Summary
- BMI → Weight Chart (computed)

**Gate: score ≤ 11 → Part 2 unlocks (12 more items).**
Part 2 fresh entry: MAC + Calf Circumference only. Everything else read-through.

**Outcome cascade:**
- "At risk" or "malnourished" → **fires dietitian referral · fires GP referral**
- Feeds Braden nutrition sub-score
- Justifies actions in Dietary Assessment

## A.12 — Dietary Assessment unlocks

**Locked until:** MNA complete + [BACKGROUND] preferences captured.
Preferences prefilled from family form. Contributing conditions read-through from Background Dx + PT + Cognitive.

**Diet Order block writes to shared canonical Diet Order object** — read by kitchen, ADL feeding, care plan, Ballarat Bladder fluid goal (CON check).

**Enteral Nutrition block CONDITIONAL** — opens only if texture/fluids = "no oral intake". Then → fires **Line Management** *(form pending — see gaps)*.

## A.13 — Bowel + Bladder charts start immediately at admission

7-day bowel chart and 3-day urinary chart run in parallel from admission. **Assessments unlock only when charts complete** — this is the chart-before-assessment gate.

## A.14 — Ballarat Bowel unlocks

**Locked until:** 7-day bowel chart complete + Cognitive Summary + Background Dx + Diet Order.
**Reads the usual bowel pattern from the family email (A.0) as the baseline** — the nurse compares the 7-day chart against what family reported as normal for this resident.
Feeds Braden moisture sub-score + Skin Integrity MASD risk factor + ADL toileting.
Diet modifications must not contradict Diet Order (CON check).
Referral engine: GP or continence referral if suggested.

## A.15 — Ballarat Bladder unlocks

**Locked until:** 3-day urinary chart complete + Cognitive Summary + Background Dx + Mobility.
Same feeds as Bowel plus FRAT continence item.
Urinalysis always [FRESH] at point of care.
Fluids goal must not contradict any fluid restriction on Diet Order (CON check).

## A.16 — Cognition + MMSE cascade (already fired)

Detailed above at A.2. Included here as a completeness check: yes, this is done long before Mobility, ADL, FRAT, MNA — it's an early unlock because so many other forms depend on Cognitive Summary.

## A.17 — Sensory Assessment for Pain Modalities (CONDITIONAL)

**Opens the moment ANY of these are ticked anywhere:** heat pack · cold pack · TENS · ultrasound · wax bath.
Sources of the trigger: Pain Assessment & Management Plan · PT Section 17.

Prefills body area from the requesting form. Three sensation checks prefilled from Sensation & UL Function matrix (region-matched) — **stored separately from retested value** (retest is the actual clinical result, not the prefill).

**Capillary return NEVER prefilled.** Always fresh. Changes day-to-day.

**Outcome is the actual gate PT S17 and Pain Plan read.** Modality cannot be selected downstream unless this form's outcome clears it — HARD block, reason displayed.

## A.18 — Pain Assessment & Management Plan

**Unlocks:** Baseline pain score exists (from admission) + Cognitive Summary (for scale selection: numeric vs PainAD).
Adaptive sections based on Gate A (red flags → ESCALATE, bypass) and Gate B (routing).

**Cascades on save:**
- Modality tick → Sensory Modality Assessment (see A.17)
- Behaviour + non-verbal cues → analgesic trial suggestion (flag: clinical sign-off)
- Transfers/walking/bed pain → single batched Mobility review task
- Wound-related pain → notification to Wound workflow
- Pain Chart continues; Day-5-pattern evaluation prefills trend

## A.19 — Braden Risk Assessment

**Unlocks:** Sensation & UL + Ballarat continence + Mobility + MNA. (Also on Wound Incident — reopened.)

**Automatic High Risk Gate — 6 items:**
1. Existing pressure injury
2. Scarring from previous PI
3. Medical device in prolonged skin contact
4. Current IAD
5. Malnutrition / significant weight loss
6. Clinical judgment

**Any gate item = HIGH RISK. Sub-score scoring skipped.**

**If gate didn't fire — 6 sub-scores, all read-through:**
- Sensory (from Sensation & UL matrix + Cognitive)
- Moisture (from Ballarat continence)
- Activity (from Mobility)
- Mobility (from Mobility bed mobility)
- Nutrition (from MNA outcome)
- Friction & shear (from Mobility transfer)

**Interventions cascade:**
- Mattress/cushion/heel protector ticks → **Equipment Needed Event → into Bed Safety**
- 2-hourly repositioning → **Repositioning Chart commences** on the two-hourly clock
- Any refusal-of-skin-protection risk → DoR (context = skin_protection_refusal)

## A.20 — Skin Integrity Assessment

**Unlocks alongside Braden.** History from [BACKGROUND]. Risk factors from many sources (Background Dx, Meds, Mobility, MNA, Braden, Oedema, Cognitive, Weight).

**Top-to-toe examination is the [FRESH] core** — nothing prefills this.

**Cascades:**
- Wound found → **opens Wound Assessment (one per wound) + Wound Chart**
- Toenail findings abnormal → **fires Podiatry referral**
- Oedema Q = Yes → **opens Oedema Management**
- Mattress/cushion equipment ticks → into Bed Safety

## A.21 — Respiratory Assessment (CONDITIONAL)

**Opens:** PT auscultation abnormal (accept required) OR admission condition (respiratory diagnosis).

Smoker = Yes → fires Smoking Habits Assessment *(form pending)*. O2/CPAP/head-elevation ticks → EQ into Bed Safety equipment section (one record, both places).

## A.22 — Oedema & Chronic Skin Management (CONDITIONAL)

**Opens:** PT Swelling = Yes OR Skin Integrity oedema question = Yes OR relevant diagnosis at admission.

Location + circumferences EQ with PT Swelling section — one record, both places. Tubigrip/stocking size auto-suggested from circumference. Bidirectional sync loop: PT update → notify nurse to update Oedema; Oedema update → notify physio to update PT.

**Safety HARD check:** compression on a limb with impaired sensation (reads Sensation & UL) — blocked until senior sign-off.

## A.23 — Electric Mobility (CONDITIONAL)

**Opens:** Mobility ambulation = electric device OR trial documented OR post-incident review OR cognitive/visual decline flagged.

9 domains, every item Able / Unable / Not tested. Recommendation logic → facility vs community classification. Feeds Mobility ambulation section, FRAT, ADL positioning, care plan.

## A.24 — Wound Assessment & Management Plan (CONDITIONAL)

**Opens:** any wound found — admission with existing wound · Skin Integrity top-to-toe finding · new during shift · return from hospital > 24h · plan change.

**One instance per wound.** Healing factors read-through from MNA, Weight, Background Dx, Meds, Mobility. Exam block always [FRESH].

**Cascades:**
- New wound pain → Pain workflow triggered
- Signs of infection → **Infection Report** *(form pending — see gaps)*
- Specialist referral if needed
- **Stage/category bidirectionally synced with Wound Chart** — one canonical value, changed from either side updates the other (logged, confirmed)

## A.25 — Dignity of Risk (CONDITIONAL)

**Opens:** any preference-vs-recommendation conflict ticked in any form, plus recurring refusal patterns from charts.

Uses the real Roshana DoR form. **Single signatory:** consumer signs if capacity (checked from Cognitive Summary), otherwise substitute decision maker signs.

Professionals-aware tick list matches system knowledge (GP, SP, Physio, OT, Dietitian, CNM). "The consumer..." sentence sections auto-drafted from the triggering context. Context label per instance (bed_safety / mobility / nutrition / etc.).

**Cascades to CNM DoR Register** — single view of every risk-choice across every resident.

## A.26 — Referral Engine

Not a form the RN opens. It's a triggered task that appears whenever a form suggests referral.

**~20 auto-suggest points** across the system pre-draft the reason field. Two skins (Allied Health + GP) over one lifecycle: create → save-and-exit → assignee completes outcome → close. Urgency band creates follow-up task (ASAP = phone by RN/CNM now; 1 week = task).

NQIP flag (RN/CNM only) on Allied Health referrals — for the compliance module reporting.

## A.27 — Care Plan

**Not opened — assembled.** Every confirmed decision from every form above lands in a domain-mapped care plan entry: Personal Hygiene, Mobility, Skin Integrity, Pain, Nutrition, Continence, Risk Identification, Communication, Behavioural, Sleep.

**RN/CNM open it, review the assembled entries, tidy the wording, finalise.** Version-controlled. Family conference booked from the same screen.

## A.28 — Admission Progress Tracker

Runs alongside everything — the checklist that ticks itself off. Not a form; it's a status view. When every mandatory form has produced a confirmed output → tracker complete → care plan finalisation available.

---

# SECTION B — THE PROGRESS NOTES SYSTEM

*Not a form anyone opens on a schedule. Written by the day itself.*

## B.1 — The Physio note (SOAP, tick-driven)

Only the physio actively "writes" a progress note. His intervention plan from his assessment sits as a tick-list. Per item:
- **Done** → tick + one short outcome line ("Completed 10 sit-to-stands — tired but steady")
- **Not done** → tick why (Resident unwell / Time / Environment / Other)
- **Declined** → tick why declined (Pain / Fatigue / Other)

System assembles the SOAP paragraph. Note can never drift from the plan. Every note answers, item by item: did we do what we planned, and if not, why.

## B.2 — Everyone else's notes write themselves

**Sources that become note lines automatically:**
- Carer chart ticks (ADL, repositioning, food, sleep) → "Toileting completed as per plan. Lunch taken with full assist, tolerated well."
- Nurse task completions (medications, wound dressings, obs) → "Scheduled medications given as charted."
- Assessment changes → "Mobility reassessed — now requires standing lifter."
- Equipment additions → "Sensor mat placed beside bed."

## B.3 — The Quiet Day rule (your decision)

Nothing changed today? Note is NOT blank and does NOT say "no change."

**Every active assessment writes its current state as a proper sentence, with the resident's actual data.** Full picture, every day:

> *"Continues on minced-moist diet, mildly thick fluids, full assistance at meals — tolerating well. Mobility unchanged: standing lifter for transfers, two-person assist. Skin integrity maintained, heel wound dressing intact, repositioned two-hourly per schedule. Continence managed with scheduled toileting. Pain stable at 2/10, prescribed analgesia. No falls, no incidents."*

Nobody wrote that. Each assessment contributed its sentence.

## B.4 — Handover and huddle feed from the same notes

ISBAR shape: Identify (resident) / Situation (today's changes and incidents) / Background (diagnoses, usual condition, family) / Assessment (updated forms, charts, observations) / Recommendation (obs due, reviews, referrals, repositioning).

**The full-picture daily note is already ISBAR-shaped.** Handover sheet assembles from it. Ten-minute huddle prompts (incidents, transfers, new admissions, condition changes, urgent referrals, bowels not open, wounds, GP updates) answered from the same data.

---

# SECTION C — THE TRIGGER TABLE

*Every "if this is ticked, that happens" rule in the system, in one place.*

| If this happens | This is triggered | On whose screen |
|---|---|---|
| Skin issue ticked at admission or later | Wound Chart auto-opens for that location | RN's list |
| Any bed-equipment tick (mattress, sensor mat, hoist etc.) | Bed Safety opens prefilled | Nurse's list |
| Any wound found | Wound Assessment + Wound Chart | RN's list |
| Signs of infection ticked on wound | Infection Report *(pending)* | RN's list |
| PT auscultation abnormal | Respiratory Plan notification | Nurse's inbox — accept |
| PT swelling = yes | Oedema Management opens, notifies nurse | Nurse's list + Physio's list (loop) |
| PT tone = yes | MAS section required within PT | Same screen |
| PT pain change | Pain Plan update task | Nurse's inbox — accept |
| PT UL findings | Sensation & UL Section C update task | Physio's inbox — ask-to-update |
| Any modality tick (heat/cold/TENS/US/wax) | Sensory Pain Modality Assessment | Person requesting the modality |
| Mobility ambulation = electric | Electric Mobility Assessment | Physio's list |
| Any equipment tick | Equipment Needed Event → cupboard check | Staff task (bring) or CNM (procurement) |
| Full bed rail ticked anywhere | **BLOCKED** system-wide | (never fires — hard rule) |
| FRAT gate item present | High Risk auto — Part 1 scoring skipped | Same form |
| Braden gate item present | High Risk auto — sub-scoring skipped | Same form |
| MNA ≤ 11 screen | Part 2 unlocks (12 assessment items) | Same form |
| MNA outcome = at risk / malnourished | Dietitian referral + GP referral | Referral engine |
| Skin oedema Q = yes | Oedema Management opens | RN's list |
| Skin toenail findings | Podiatry referral | Referral engine |
| Dietary texture/fluids = no oral | Enteral Nutrition section opens → Line Mgmt *(pending)* | Nurse's list |
| Ballarat bowel chart complete (7 days) | Bowel Assessment unlocks | Nurse's list |
| Ballarat urinary chart complete (3 days) | Bladder Assessment unlocks | Nurse's list |
| Any preference-vs-recommendation risk | DoR opens (context = form context) | Nurse's list — signature required |
| Wound stage changed in Assessment OR Chart | Both records sync bidirectionally | Notification + confirm |
| Background Dx updated | Notification to every form that mirrors it | All open forms with primary Dx |
| Cognitive Summary changed | Notification cascade — Mobility, PT, ADL, FRAT, DoR routing | All dependent forms |
| Weight + Height entered | BMI computed → MNA prefill ready | System (silent) |
| Any incident (fall / skin / deterioration) | See Sections D / E / F | Multiple lists |
| Cognition impaired + DoR triggered | Routes signature to substitute decision maker | DoR form |

---

# SECTION D — THE FALL PATHWAY (POST FALL MANAGEMENT)

*Real Roshana pathway. Not a form — a chain that fires.*

## D.1 — The trigger

Anyone taps "flag fall / near miss." No calendar, no gate. The moment it's tapped, the pathway begins.

## D.2 — Pathway selection (automatic)

System reads the resident's medication chart. **If anticoagulant or antiplatelet flagged → Pathway 3 forced, regardless of head-strike status.**

Otherwise:
- Witnessed + no head strike → **Pathway 1**
- Unwitnessed → **Pathway 2** (may switch to 3 if facial/scalp bruising found)
- Head strike → **Pathway 3**

Clinical judgment override allowed (documented — cognitively intact resident, not anticoagulated, states no head impact) — pathway can be stepped down with RN sign-off.

## D.3 — First responder actions (any staff)

Check for danger, remove hazards if safe. **DO NOT move resident unless immediate danger. Call for help.** First aid. Any head/neck pain → immobilise spine. Unconscious → ambulance + CPR if appropriate. Reassure.

## D.4 — RN takes over — Red Flag Screen FIRST

Any of: obvious bleeding · deformity · bone protrusion · shortened + rotated leg · inability to weight bear
→ **First aid + immediate hospital transfer.** Everything else waits.

## D.5 — No red flags — Pathway runs its schedule

**Pathway 1 (witnessed, no head strike):**
Vitals: 15-min ×1 hr → 2-hourly ×4 hr → 4-hourly ×24 hr. Pain score. BGL. Consider U/A.

**Pathway 2 (unwitnessed):**
Ask resident what they recall. Assess for facial/scalp bruising. If found → **switch to Pathway 3.**
Vitals + neuro obs: 15-min ×1 hr → hourly ×4 hr → 4-hourly ×24 hr.

**Pathway 3 (head strike or anticoagulated):**
Assess for spinal/neck injury. Call ambulance if indicated. Neuro obs: 15-min first hour → 4-hourly ×24 hr → **BD ×3 days** (extension per duty poster).

**System pre-loads the observation schedule as timed tasks.** Missed observation = visible.

## D.6 — Duty split (automatic)

**RN duty list appears (system deals it out):**
- Assess, call 000 if concerns
- Run neuro obs schedule
- Notify doctor
- Notify family
- Complete Incident Form
- Update FRAT
- Update Mobility Assessment
- Update Skin Integrity
- Wound assessment if necessary

**AIN duty list appears simultaneously on AIN screen:**
- Ensure resident comfortable
- Observations hourly for 4 hours
- Observations 4-hourly for 24 hours
- Attend U/A when possible (keep for MSU)
- Close monitoring for 24 hours
- Inform RN of any behavioural change

## D.7 — Incident Form cascade

Every follow-up tick fires a form or event:
- FRAT reopens (this fall now counts as recent fall)
- Mobility Assessment review task
- Skin Integrity review task
- Observation Chart running (pre-loaded schedule)
- Pain Chart running
- Sighting Chart if ticked
- Medication review → GP referral
- Fracture / head injury ticked → **Facility Manager auto-notified (HARD)**
- Open Disclosure section → mandatory rationale if representative not notified

## D.8 — CNM investigation

Pathway followed? System can answer honestly — it has schedule + timestamps.
Risk rating per classification matrix.
Investigation summary written.
Risk rating = "mandatory reporting" → **SIRS clock starts (Section G).**

## D.9 — All the above lands in progress notes automatically

No separate write-up. Everything logged during the pathway flows into the daily note.

---

# SECTION E — THE SKIN EVENT PATHWAY (SKIN INTEGRITY COMPROMISE EVENT)

*Real Roshana pathway. Same shape as falls.*

## E.1 — The trigger

Anyone taps "flag skin issue" → picks type from 5 options:
1. Pressure injury (own flow chart)
2. Skin tear (own flow chart)
3. Incontinence-Associated Dermatitis (clinical care guide)
4. Bruise / Haematoma
5. Other

## E.2 — The 5-step chain fires (all types)

1. Assess skin and document findings
2. Complete Incident Form
3. Update Skin Integrity Assessment
4. Complete Wound Assessment form — **NOT REQUIRED for bruise** (system automatically skips step 4 when type = bruise)
5. Complete Wound Chart with photograph

## E.3 — Consider-other-assessments prompt (batched suggestion)

Pain Assessment · Braden Risk Assessment · Nutrition Assessment · Falls Risk Assessment · Infection Report · Continence Management · Risk Assessment — presented as batched prompt: nurse ticks those relevant, each opens.

## E.4 — Pressure Injury adds its own layer

If type = pressure injury:
- **OT/PT referral fires** (offloading, seating, positioning)
- Weight reviewed → 3-day food intake chart considered
- **MNA update task** (the reverse link: skin event reaches back into nutrition)
- Repositioning Chart commences (2-hourly clock)
- Braden reviews and gate flips to auto-high-risk
- Pain Chart if painful
- Signs of infection → **Infection Report** *(pending)*

## E.5 — Psychological impact question

Withdrawn / angry / tearful / anxious ticks. If any present → **CNM auto-notified.** New injury on own body is frightening — the form captures the human side, not just the tissue.

## E.6 — The two endings

**Healed:**
1. RN completes final Wound Chart entry with photograph of healed area
2. Provide reference in progress note
3. **Archive Wound Assessment form**
4. **Review care plan to ensure references to the wound/skin issue no longer exist** — system surfaces every care plan line that mentioned it, ready to retire

**Not healing / chronic:**
1. Inform GP
2. Refer to specialist service
3. Check for infection, swab if appropriate
4. **Refer to PT/OT** for additional review (physio's domain — offloading, seating)
5. Assess and manage any pain
6. Consider referral to Dietitian
7. Update relevant assessments

---

# SECTION F — THE DETERIORATION PATHWAY

*Real Roshana pathway. The fourth entry point.*

## F.1 — The trigger

Not a fall. Not a wound. AIN or RN taps "deterioration concern — resident not himself." One tap.

**What "not himself" is measured against:** the GP-set Observation Parameters (A.1.5). A deterioration is detected when observations fall outside this resident's GP-defined baseline ranges — which is exactly why those ranges exist. If the GP hasn't returned the ranges yet, the automated alert can't fire, but a staff member can still raise the concern manually.

## F.2 — RN duty list appears

- Assess, attend set of observations
- Attend BGL
- Consult with AINs about behaviour
- Consult with other RN on duty
- Consult with senior clinical team
- **Notify Dr and Family**
- Arrange plan of care
- **Call ambulance ONLY if advised by GP or Family** (this is aged care — hospital not automatically the right answer)

## F.3 — AIN duty list appears

- Ensure resident comfortable
- **Observations hourly for 4 hours**
- Observations 4-hourly for 24 hours
- Observations BD for 3 days
- Attend U/A when possible (keep for MSU)
- Close monitoring for next 24 hours
- Inform RN of any behavioural change

## F.4 — Same-shape as fall (progress notes, referrals, care plan updates)

Everything lands in daily notes automatically. GP notification drafted. Family contact logged. Behavioural changes ticked → CNM notified.

---

# SECTION G — THE SIRS REPORTING LAYER

*Sits on top of every incident. Triggered by the CNM's risk rating.*

## G.1 — The 8 reportable categories

1. Unreasonable use of force
2. Unlawful sexual contact or inappropriate sexual conduct
3. Psychological or emotional abuse
4. Unexpected death
5. Stealing or financial coercion
6. Neglect
7. Inappropriate use of restrictive practices
8. Unexplained absence from care

## G.2 — Priority + timeframe

**Priority 1 — report within 24 hours:**
- Injury or psychological harm needing treatment
- Unexpected death
- Unexplained absence
- Grounds to involve police
- Some categories ALWAYS P1 (unlawful sexual contact, unexplained absence, unexpected death)

**Priority 2 — report as soon as possible within 30 days:**
- All other reportable incidents

## G.3 — The clock

CNM sets risk rating on any incident → system asks: reportable? which priority?
If yes → **countdown clock visible on CNM dashboard:**
> *"Priority 1 — report to Commission within 24 hours — due tomorrow 14:30"*

Reporting goes via My Aged Care Provider Portal (external — not built here).

---

# SECTION H — CROSS-CUTTING DEPENDENCY MAP

*Every "A must exist before B can start" relationship, in one view.*

```
GP Observation Parameters   ──►  Alert engine (all vital-sign alerts)
    (GP-sourced, A.1.5)     ──►  Deteriorating Resident pathway (Section F baselines)
                            ──►  Medication review date tracking

Family usual bowel pattern  ──►  Ballarat Bowel baseline (A.14)
    (A.0)

Background Diagnosis        ──►  Every form (as read-only mirror)
                            ──►  FRAT gate items (postural HT, PD, CVA, etc.)
                            ──►  PT primary diagnosis field
                            ──►  Braden device gate

MMSE                        ──►  Cognition Assessment (as evidence, never read directly)

Cognition Assessment        ──►  Cognitive Summary produced
    (Cognitive Summary)     ──►  PT · ADL · FRAT · Mobility · Pain scale gate
                            ──►  DoR capacity routing · Electric Mobility
                            ──►  Braden sensory · Ballarat continence

Sensation & UL Function     ──►  PT sensation section
                            ──►  Sensory Pain Modality Assessment (region prefill)
                            ──►  FRAT vision gate
                            ──►  Braden sensory
                            ──►  Oedema safety check (impaired sensation limb)

Weight + Height             ──►  BMI computed → MNA

PT Assessment               ──►  Mobility (transfer + gait paragraphs)
                            ──►  Seating (posture)
                            ──►  Oedema (swelling location + circumference)
                            ──►  Respiratory Plan (auscultation notification)
                            ──►  Sensation & UL C (UL findings update)
                            ──►  Progress notes (via goals + interventions ticked)

DEMMI + Berg + PMS          ──►  PT functional outcomes
                            ──►  Mobility item paragraph drafts

Mobility Assessment         ──►  ADL (assistance levels)
                            ──►  FRAT (functional-change gate)
                            ──►  Bed Safety (equipment sync)
                            ──►  Braden (activity + mobility + friction)
                            ──►  Electric Mobility (if triggered)

MNA outcome                 ──►  Braden nutrition sub-score
                            ──►  Wound healing factors
                            ──►  Dietary Assessment context
                            ──►  Referrals (dietitian + GP if at risk)

Braden                      ──►  Skin Integrity prevention plan
                            ──►  Seating cushion suggestion
                            ──►  Bed Safety (mattress trigger)
                            ──►  Repositioning Chart start

Skin Integrity              ──►  Wound Assessment (if wound)
                            ──►  Oedema Management (if oedema)
                            ──►  Podiatry referral (if toenails)

Sensory Pain Modality Ax    ──►  PT Section 17 modality gate (HARD)
                            ──►  Pain Plan modality gate (HARD)

Pain Assessment             ──►  Sensory Modality Ax (if modality ticked)
                            ──►  Mobility review (if functional pain)
                            ──►  Wound workflow (if wound pain)

FRAT                        ──►  Bed Safety (via equipment events)
                            ──►  Referrals (medication review / AH)

7-day Bowel Chart           ──►  Ballarat Bowel Assessment (gate)
3-day Urinary Chart         ──►  Ballarat Bladder Assessment (gate)

Dietary Assessment          ──►  Diet Order (shared object)
                            ──►  Kitchen · ADL feeding · Care plan
                            ──►  Ballarat Bladder fluid goal (CON check)

Every confirmed decision    ──►  Care Plan (assembled, then RN/CNM finalise)
```

---

# SECTION I — GAPS AND PENDING DECISIONS

Not resolved yet. Won't block sketching if noted.

| # | Gap | Impact |
|---|---|---|
| 1 | **OT Assessment form** — ADL preconditions include OT but form doesn't exist | ADL lock references it; either build minimal OT form or drop from lock |
| 2 | **Weight Chart formalisation** — MNA and BMI depend on it | Simple chart object; not a big build |
| 3 | **Infection Report form** — triggered by wound signs of infection | Placeholder form; can log as task in interim |
| 4 | **Smoking Habits Assessment** — triggered by Respiratory current smoker | Small form; can free-text interim |
| 5 | **Line Management form** — triggered by O2 / CPAP / trach / enteral | Downstream care plan item; placeholder acceptable |
| 6 | **Behaviour Support Plan** — referenced by ADL variance + FRAT | Link-only placeholder for v1 |
| 7 | **Medication ATC lookup** — needed by FRAT, Braden gate, Ballarat forms | Curated table + fuzzy name match; MVP-critical |
| 8 | **Ballert → Ballarat rename** — canonical name from Roshana wall | Cleanup pass across older workflow docs |
| 9 | **Pain DoR context** — implied but not defined | Add "pain" as DoR context if it fires meaningfully |
| 10 | **Trach → Braden device gate auto-fire?** | Clinical decision: auto or suggest |

## Resolved this pass (iCare data-field homes — 13 July 2026)

Every field from the iCare data audit now has a home in the workflow:
- **Observation baselines + alert toggles + medication review date** → A.1.5, GP-sourced (GP referral carries the form; prefills "from GP — confirm"). This is the source the alert engine and Section F deterioration pathway measure against — closes the "no baseline to fire against" gap.
- **Administrative/financial block + My Health Record consent toggles + admission source + DOB approximation flags** → A.1.6, admin-filled, separate from the nurse's clinical flow.
- **Usual bowel pattern, funeral arrangements, marital status, partner name, previous residence** → A.0, family email.
- **Height** → AIN measurement (A.1), feeds Weight Chart + Background Form.
- **Diet texture/fluids, infections, palliative status, progress notes, care plan, charts, tasks, alerts** → already covered in existing sections.

No iCare field is now uncaptured.
