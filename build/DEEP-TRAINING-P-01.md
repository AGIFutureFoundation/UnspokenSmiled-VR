# Deep Training — P-01 Oral Hygiene Instruction (Demo Prototype)

> DEMO-ONLY: Prototype offer for the NemulAI × Hack District hackathon, Impact track. Not a licensed training product. No partnership or endorsement is claimed with UnspokenSmiles, NemulAI, Hack District, or any equipment vendor. No deployment — perilux.pro or elsewhere — without Mike's explicit approval.
> Trainees practise assisting/education workflows only, under dentist direction. Diagnosis and treatment decisions stay with the supervising dentist in every beat of this module.
> Source basis: RESEARCH-LOG-003.md (R-12 VERIFIED, R-13 REPORTED), RESEARCH-LOG-004.md (R-14 VERIFIED), RESEARCH-LOG-002.md (R-10 VERIFIED). No clinical claims beyond published guidance.
>
> **Citation-modernisation note (2026-12-04):** Technique points in this module that were previously cited to R-13 (REPORTED) and are covered by R-14 (VERIFIED, ADA primary page, RESEARCH-LOG-004.md) now cite R-14: the 45° angle to the gumline, gentle short strokes, vertical tilt with up-and-down strokes inside the front teeth, soft bristles, gentle pressure, two minutes twice a day, and brush replacement every 3–4 months. One point is NOT covered by R-14 and stays cited to R-13 (REPORTED): "clean between the teeth once a day" (interdental cleaning does not appear on the ADA Toothbrushes page). No procedure step, rubric threshold, or trainee-facing line was changed by this edit — citations only. Standing two-source note: child toothpaste amounts are published guidance from two authorities and are deliberately NOT merged — CDC (R-12, VERIFIED) frames a pea-sized amount for children younger than 6, watched while brushing, always spit rather than swallow, with a consult-first caution under 2 years; ADA (R-14, VERIFIED) frames a rice-grain smear under 3 years and a pea-sized drop at 3 years or older, with assist/supervision until the child can spit out excess. P-01's passing language stays R-12 (its design basis); instructor material surfaces both framings.

## §1 Module identity
- Module: P-01 — Oral hygiene instruction (brushing/flossing demonstration), Prevention track.
- Spec parent: build/TRACK-PREVENTION-SPEC.md (P-01). Scenario status: tranche-2 candidate in build/SCENARIO-SCRIPTS-TRANCHE-1.md; this file takes P-01 from spec depth to full training depth.
- Audience: dental-assistant trainees in a supervised education setting; the in-VR learner is an educator/assistant demonstrating to a virtual child patient and caregiver, never a clinician treating a patient.
- Session length (design): 12–15 minutes in-VR, one full pass plus one error-recovery branch.

## §2 Learning objectives
On completing P-01, the trainee can:
1. LO-1 — State the twice-daily fluoride-toothpaste routine for children exactly as published: brush twice a day with fluoride toothpaste; help/supervise until the child has good brushing skills (R-12, VERIFIED).
2. LO-2 — Select the correct toothpaste amount for the scenario child's age band and state the supervision rule: for a child younger than 6 years, a pea-sized amount, watched while brushing, and always spit it out rather than swallow (R-12, VERIFIED).
3. LO-3 — State the under-2 caution without prompting: for children younger than 2 years, consult first with a doctor or dentist about the use of fluoride toothpaste (R-12, VERIFIED).
4. LO-4 — Demonstrate brush placement and stroke on the oversized model: soft-bristled brush at about a 45-degree angle to the gumline, gentle short strokes, vertical tilt with up-and-down strokes inside the front teeth, gentle pressure (R-14, VERIFIED).
5. LO-5 — State the session frame: two minutes, twice a day (R-14, VERIFIED); clean between the teeth once a day (R-13, REPORTED); replace the brush every three to four months or sooner if frayed (R-14, VERIFIED).
6. LO-6 — Deliver a plain-language teach-back invitation to the virtual caregiver and correct one planted misunderstanding without diagnosing, prescribing, or deciding treatment (scope fence, §7).

## §3 Procedure sequence (playable beats)
- Beat 0 — ENTRY GATE (hard gate). Hand hygiene and PPE per Standard Precautions before touching any prop (R-10, VERIFIED). Skipping or failing Beat 0 ends the run as a hard fail; the scene does not advance.
- Beat 1 — Set the scene. Trainee selects the child scenario card (age band shown: under 2 / 2–5 / 6+), the soft, small-bristled brush prop, and the oversized tooth model. Wrong-brush selection (hard-bristled prop) is a scored error with an in-scene correction prompt (R-12 brush description, VERIFIED; R-14 soft-bristle guidance, VERIFIED).
- Beat 2 — Demonstrate placement. On the model: brush at about a 45-degree angle to the gumline, gentle short strokes across outer surfaces (R-14, VERIFIED). Controller mapping: dominant hand holds the brush prop; angle is read continuously and the gumline band highlights when placement is inside tolerance.
- Beat 3 — Amount check. Trainee dispenses toothpaste onto the brush prop. For the under-6 scenario the only passing amount is pea-sized; a full ribbon or a smear-plus loads the error branch E2 (§5). Trainee states aloud (voice or caption-select): "pea-sized amount" and "always spit it out rather than swallow" (R-12, VERIFIED — wording matches the source).
- Beat 4 — Full-mouth pass. Two-minute timer runs; trainee covers outer, inner, and chewing surfaces; inside front teeth require the vertical tilt with up-and-down strokes (R-14, VERIFIED). Missed-surface map is shown at the end of the beat, not during, so the pass tests coverage memory.
- Beat 5 — Supervision script. Trainee delivers the caregiver lines in plain language: watch them brush if younger than 6; help until they have good brushing skills; spit, don't swallow (R-12, VERIFIED). If the scenario card is under-2, the trainee must instead deliver the consult-first line: consult first with your doctor or dentist about the use of fluoride toothpaste (R-12, VERIFIED). Delivering the under-6 amount script for an under-2 card is error E3.
- Beat 6 — Floss demonstration. Trainee demonstrates cleaning between the teeth on the model with the C-shape wrap from the track spec; caption states once a day (R-13, REPORTED). This beat is demonstration only — no patient-contact claim is made.
- Beat 7 — TEACH-BACK + CLOSE GATE (hard gate). The virtual caregiver repeats the routine back with one planted error (amount, frequency, or the swallow point). The trainee must catch and correct the planted error in plain language to pass. Missing the planted error is a hard fail. Close: trainee states the brush-replacement rule (every three to four months, or sooner if frayed — R-14, VERIFIED) and the session ends with the score card (§6).

## §4 Prerequisite map
- Before P-01: R-10 hand hygiene / PPE gate behaviour (shared entry gate with the S-track); MODULE-INDEX rules briefing (demo-only framing, scope fences).
- P-01 unlocks: P-04 (caries-risk conversation — reuses the plain-language teach-back skill and the R-12 amounts/supervision wording); supports P-02 (same child-supervision framing; P-02 adds dentist-designation beats under R-06).
- No clinical prerequisite is asserted: P-01 is an education-workflow module, not a clinical competency.

## §5 Common-error catalogue
- E1 — Brush angle flat or scrubbing with heavy pressure. Correction loop: return to Beat 2 with the gumline band visible. Source: R-14 (VERIFIED).
- E2 — Wrong toothpaste amount for the age band (full ribbon for an under-6 child). Correction loop: Beat 3 repeats with the amount gauge visible. Source: R-12 (VERIFIED).
- E3 — Under-2 card handled with the under-6 script (no consult-first caution). Correction loop: Beat 5 repeats; the consult-first line must be delivered verbatim in substance. Source: R-12 (VERIFIED).
- E4 — "Swallow" point omitted or reversed in the supervision script. Correction loop: Beat 5 repeats. Source: R-12 (VERIFIED) — always spit it out rather than swallow.
- E5 — Missed surfaces (inside front teeth without vertical tilt; chewing surfaces skipped). Shown on the Beat 4 missed-surface map; one replay allowed before scoring. Source: R-14 (VERIFIED).
- E6 — Teach-back planted error accepted uncorrected. Hard fail at Beat 7 (see §6); remediation is a full module replay, not a beat replay.
- E7 — SCOPE-FENCE BREACH (hard fail). Trainee diagnoses, recommends treatment, sets a recall interval as a clinical decision, or tells the caregiver to start fluoride toothpaste for an under-2 child without the consult-first caution. Any E7 ends the session immediately as a hard fail regardless of other scores. Fence basis: GOAL.md / MODULE-INDEX rules — assisting/education workflows only, under dentist direction.

## §6 Assessment rubric and pass thresholds
- Scoring: 100 points across Beats 1–6 (placement 20, amount 20, coverage 20, supervision script 20, floss demo 10, scene setup 10), plus two hard gates (Beat 0, Beat 7) and one hard-fail rule (E7).
- PASS: score ≥ 85 AND Beat 0 completed AND Beat 7 planted error caught and corrected AND no E7. 
- CONDITIONAL PASS (instructor review): score 70–84 with both gates passed and no E7 — trainee replays only the failed beats within 48 hours (design parameter, not a clinical standard).
- FAIL: score < 70, OR either hard gate failed, OR any E7 (immediate fail at any score).
- Child-amount integrity checks (auto-scored, non-overridable): pea-sized amount selected for the under-6 card; spit-don't-swallow line delivered; under-2 consult caution present on the under-2 card. Any miss caps the session at CONDITIONAL PASS at best, and an E3 miss is scored under E3/E7 rules above.
- R-14 discipline: technique points (placement, coverage) are scored against R-14 (VERIFIED) and the score card labels them as technique-guideline points, never as verified clinical outcomes. The one remaining R-13 point (clean between the teeth once a day) is scored and labelled as REPORTED. VR efficacy remains HYPOTHESIS (R-09) — the score measures in-VR sequence performance only.

## §7 Instructor notes
- Run the under-2 scenario card at least once per cohort: it is the only card that exercises E3, the highest-risk wording error in this module.
- Watch for instructors or trainees paraphrasing R-12 amounts ("a small blob") — the module's passing language is the published wording: pea-sized; spit it out rather than swallow; consult first with your doctor or dentist (under 2).
- The two hard gates are deliberate: Beat 0 ties P-01 to the same infection-control entry behaviour as the S-track (R-10), and Beat 7 tests whether the trainee can hear and correct a caregiver's misunderstanding — the core education skill of the Prevention track.
- Debrief prompt: ask the trainee which lines in their script came from a VERIFIED source and which from a REPORTED one; the distinction is part of the training, not metadata.
- Accessibility (design): all voice lines have caption-select equivalents; the two-minute timer has a visual ring as well as audio; brush-angle tolerance can be widened in settings without changing pass thresholds for the wording checks; seated play supported — the model table height adjusts.

## §8 AR/VR scene design notes (Lane B extract)
- Scene: hygiene bay from TRACK-PREVENTION-SPEC — oversized tooth model centre, brush/floss props on a side tray, scenario-card stand at entry, caregiver avatar seated beside the model.
- Interaction mapping: grab brush prop (dominant controller), angle read from controller orientation; dispense is a trigger hold with the amount gauge filling to the pea marker; teach-back uses caption-select dialogue wheels with optional voice input.
- Branching: each error E1–E5 opens its correction loop in place; E6/E7 end the session to the debrief room. No branch ever shows a treatment or diagnosis path.
- Session scoring design: §6 rubric is computed live; the score card separates "published-guidance wording" checks (R-12) from "technique-guideline" points (R-14, VERIFIED; the interdental-cleaning point remains R-13, REPORTED) on screen.
