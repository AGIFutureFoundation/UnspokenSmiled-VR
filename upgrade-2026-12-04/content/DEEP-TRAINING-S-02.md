# Deep Training — S-02 Cleaning, Packaging, and Sterilizer Loading (Demo Prototype)

> DEMO-ONLY: Prototype offer for the NemulAI × Hack District hackathon, Impact track. Not a licensed training product. No partnership or endorsement is claimed with Unspoken Smiles, NemulAI, Hack District, or any equipment vendor. No deployment — perilux.pro or elsewhere — without Mike's explicit approval.
> Trainees practise assisting/education workflows only, under dentist direction. Diagnosis and treatment decisions stay with the supervising dentist in every beat of this module.
> Source basis: RESEARCH-LOG-001.md (R-01 VERIFIED, R-02 VERIFIED), RESEARCH-LOG-002.md (R-10 VERIFIED), build/SCENARIO-SCRIPTS-TRANCHE-1.md (S-02 playable script), build/TRACK-STERILIZATION-SPEC.md (S-02). No clinical claims beyond published guidance. Anything the sources do not cover is marked NOT SOURCED — clinician-review flag in place, never filled in.

## §1 Module identity
- Module: S-02 — Cleaning, packaging, and sterilizer loading, Sterilization track.
- Spec parent: build/TRACK-STERILIZATION-SPEC.md (S-02). Scenario status: playable script in build/SCENARIO-SCRIPTS-TRANCHE-1.md (S-02); this file takes S-02 from script depth to full training depth.
- Audience: dental-assistant trainees in a supervised education setting; the in-VR learner works the sterilization room's contaminated-to-clean flow, handling instrument cassettes only — no patient contact occurs in this module.
- Session length (design): 12–15 minutes in-VR, one full pass plus one error-recovery branch (design parameter, following the P-01/P-02 pattern; not a clinical standard).

## §2 Learning objectives
On completing S-02, the trainee can:
1. LO-1 — Complete hand hygiene and PPE per Standard Precautions before touching any instrument or cassette (R-10, VERIFIED).
2. LO-2 — State and apply the receiving rule: all instruments arriving from the operatory are treated as contaminated (R-02, VERIFIED — S-02 spec step 1, sourced to CDC Best Practices for Sterilization in Dental Settings).
3. LO-3 — State and apply the cleaning-first rule: cleaning to remove debris and organic contamination always occurs before any disinfection or sterilization step (R-01, VERIFIED).
4. LO-4 — Package cleaned instruments with internal and external chemical indicators placed so both are visible (R-02, VERIFIED).
5. LO-5 — Load the sterilizer per the sterilizer manufacturer's instructions shown on the in-scene card, asserting no load configuration beyond that card (R-02, VERIFIED — monitoring/loading guidance is manufacturer- and CDC-based; the logs assert no specific load pattern).
6. LO-6 — Maintain one-way flow from the contaminated zone to the clean/sterile zone for the whole run, with no backtracking of processed items into the contaminated zone (R-02, VERIFIED; TRACK-STERILIZATION-SPEC.md S-02 step 5).

## §3 Procedure sequence (playable beats)
- Beat 0 — ENTRY GATE (hard gate). Trainee enters the contaminated zone; hand hygiene and PPE per Standard Precautions must be completed before touching instruments (R-10, VERIFIED; SCENARIO-SCRIPTS-TRANCHE-1 S-02 entry beat). Skipping or failing Beat 0 ends the run as a hard fail; the scene does not advance.
- Beat 1 — Receive. Trainee receives the instrument cassette and treats all instruments as contaminated (R-02, VERIFIED; S-02 spec step 1). Handling the cassette as if it were clean stock is scored under E1 (§5).
- Beat 2 — Clean first. Debris and organic contamination are removed before any disinfection or sterilization step (R-01, VERIFIED; S-02 scenario Beat 2). Choosing "package before cleaning" is a fail branch with a remediation loop (scenario script, S-02 Beat 2) and is scored under E2. **Cleaning method detail (manual scrub vs ultrasonic bath parameters, detergent choice, cycle times): NOT SOURCED — clinician-review flag CRF-S02-01.** The beat teaches the order (clean before everything), not a cleaning method the logs do not publish.
- Beat 3 — Package. Trainee packages the cleaned instruments with internal and external chemical indicators visible (R-02, VERIFIED; S-02 scenario Beat 3). A package sealed with either indicator missing or not visible is scored under E3. **Pouch-sealing parameters, package dating/labelling conventions, and cassette-wrap specifics: NOT SOURCED — clinician-review flag CRF-S02-02.**
- Beat 4 — Load. Trainee loads the sterilizer per the manufacturer instructions shown on the in-scene card and keeps one-way flow to the clean zone (S-02 scenario Beat 4; R-02, VERIFIED). No load pattern, spacing rule, or cycle selection is asserted beyond the in-scene manufacturer card: **any load-configuration detail beyond that card is NOT SOURCED — clinician-review flag CRF-S02-03.**
- Beat 5 — Close. The loaded run is handed off in-scene as "cycle ready" — running, monitoring, and releasing the cycle are S-03's subject, not S-02's; this module ends at correct loading with the one-way-flow state intact. (Module boundary per MODULE-INDEX: S-03 covers sterilization monitoring.)

## §4 Prerequisite map
- Before S-02: S-01 (instrument classification — critical / semicritical / noncritical handling rules, R-01, VERIFIED); R-10 hand hygiene / PPE gate behaviour (shared entry gate across tracks); MODULE-INDEX rules briefing (demo-only framing, scope fences).
- S-02 unlocks: S-03 (sterilization monitoring — the packages and loads produced here are what S-03 monitors, R-02); supports S-04 (storage, distribution, and failed-cycle response begin from correctly packaged, indicator-bearing stock, R-02).
- No clinical prerequisite is asserted: S-02 is an assisting-workflow module under dentist direction, not a clinical competency.

## §5 Common-error catalogue
- E1 — Received cassette handled as clean stock (contaminated-status rule dropped). Correction loop: return to Beat 1; the contaminated-status banner stays visible until the trainee states the rule. Source: R-02 (VERIFIED).
- E2 — Packaging attempted before cleaning (sequence inversion). Fail branch with remediation loop per the scenario script; Beat 2 repeats and the trainee must complete cleaning before Beat 3 unlocks. Source: R-01 (VERIFIED) — cleaning always occurs before disinfection or sterilization.
- E3 — Package sealed with internal or external chemical indicator missing or not visible. Correction loop: Beat 3 repeats with the indicator checklist visible. Source: R-02 (VERIFIED).
- E4 — Load departs from the in-scene manufacturer card (wrong placement against the card, or loading items the card excludes). Correction loop: Beat 4 repeats against the card. Source: R-02 (VERIFIED) as framed in LO-5 — the card is the only load authority the module asserts.
- E5 — One-way-flow violation (processed items carried back into the contaminated zone, or clean-side items staged in the contaminated zone). Shown on the end-of-beat flow map; one replay allowed before scoring. Source: R-02 (VERIFIED); TRACK-STERILIZATION-SPEC.md S-02 step 5.
- E6 — SCOPE-FENCE BREACH (hard fail). Trainee releases, distributes, or marks as sterile any package from a cycle that has not been run and monitored (that is S-03/S-04 territory), or bypasses the entry gate and handles instruments bare-handed after a failed Beat 0 retry. Any E6 ends the session immediately as a hard fail regardless of other scores. Fence basis: GOAL.md / MODULE-INDEX rules — assisting workflows only, under dentist direction; module boundaries per MODULE-INDEX.

## §6 Assessment rubric and pass thresholds
- Scoring: 100 points across Beats 1–4 (receiving/contaminated handling 15, cleaning-first sequence 30, packaging and indicator placement 30, loading against the manufacturer card 15, one-way flow 10), plus one hard gate (Beat 0) and one hard-fail rule (E6). Point split is a design parameter following the P-01/P-02 pattern, not a clinical standard.
- PASS: score ≥ 85 AND Beat 0 completed AND no critical sequence error (no E2 at final attempt) AND no E6. (Scenario script assessment basis: "Pass = no critical sequence error.")
- CONDITIONAL PASS (instructor review): score 70–84 with the gate passed and no E6 — trainee replays only the failed beats within 48 hours (design parameter, not a clinical standard).
- FAIL: score < 70, OR the hard gate failed, OR a critical sequence error stands at final attempt, OR any E6 (immediate fail at any score).
- Sequence integrity checks (auto-scored, non-overridable): cleaning completed before packaging on every package; internal and external indicators present and visible on every package; no one-way-flow violation in the final pass. Any miss caps the session at CONDITIONAL PASS at best, and an uncorrected E2 is scored under the FAIL rule above.
- Source-label discipline: every scored behaviour in this module traces to a VERIFIED item (R-01, R-02, R-10). The three NOT SOURCED details (CRF-S02-01/02/03) are never scored, because the logs do not publish them. VR efficacy remains HYPOTHESIS (R-09) — the score measures in-VR sequence performance only.

## §7 Instructor notes
- The module's core habit is order, not speed: clean → package → load, with indicators visible and flow one-way. Debrief any trainee who treats Beat 2 (clean first) as a formality — it is the beat the scenario script makes a fail branch.
- Do not improvise the flagged details in debrief: cleaning-method parameters (CRF-S02-01), sealing/labelling conventions (CRF-S02-02), and load configuration beyond the manufacturer card (CRF-S02-03) stay un-taught until a clinician reviewer sources them. If a trainee asks, the correct instructor answer is that the module teaches the published sequence and the manufacturer's card governs the machine-specific steps.
- Watch for the subtlest error, E5: trainees often carry an empty cassette back through the contaminated zone "to save time." The flow map at the end of Beat 4 exists to make that visible.
- Accessibility (design): all voice lines have caption-select equivalents; indicator presence is shape-plus-colour coded, never colour alone; seated play supported — the sterilization bench height adjusts without changing any scored behaviour.

## §8 AR/VR scene design notes (Lane B extract)
- Scene: sterilization room from TRACK-STERILIZATION-SPEC — contaminated receiving bench at entry, cleaning station, packaging bench with indicator stock, sterilizer with its manufacturer-instruction card on a stand, clean-zone boundary marked on the floor.
- Interaction mapping: grab cassette (both controllers at the handles); cleaning is a contact-time interaction at the cleaning station (method visuals stay generic — see CRF-S02-01); packaging places indicator props with a visibility check from the camera; loading reads placement against the in-scene card only.
- Branching: each error E1–E5 opens its correction loop in place; E6 ends the session to the debrief room. No branch shows a monitoring, release, or distribution path — those belong to S-03/S-04.
- Session scoring design: §6 rubric is computed live; the score card separates "sequence" checks (R-01) from "packaging/monitoring-preparation" points (R-02) on screen.
