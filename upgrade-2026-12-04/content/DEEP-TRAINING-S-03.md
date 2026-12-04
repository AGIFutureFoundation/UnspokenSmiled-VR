# Deep Training — S-03 Sterilization Monitoring: Mechanical, Chemical, Biological (Demo Prototype)

> DEMO-ONLY: Prototype offer for the NemulAI × Hack District hackathon, Impact track. Not a licensed training product. No partnership or endorsement is claimed with Unspoken Smiles, NemulAI, Hack District, or any equipment vendor. No deployment — perilux.pro or elsewhere — without Mike's explicit approval.
> Trainees practise assisting/education workflows only, under dentist direction. Diagnosis and treatment decisions stay with the supervising dentist in every beat of this module.
> Source basis: RESEARCH-LOG-001.md (R-01 VERIFIED, R-02 VERIFIED), RESEARCH-LOG-002.md (R-10 VERIFIED), build/SCENARIO-SCRIPTS-TRANCHE-1.md (S-03 playable script), build/TRACK-STERILIZATION-SPEC.md (S-03). No clinical claims beyond published guidance. Anything the sources do not cover is marked NOT SOURCED — clinician-review flag in place, never filled in.

## §1 Module identity
- Module: S-03 — Sterilization monitoring: mechanical, chemical, biological (spore test), Sterilization track.
- Spec parent: build/TRACK-STERILIZATION-SPEC.md (S-03). Scenario status: playable script in build/SCENARIO-SCRIPTS-TRANCHE-1.md (S-03); this file takes S-03 from script depth to full training depth.
- Audience: dental-assistant trainees in a supervised education setting; the in-VR learner monitors sterilizer cycles and package indicators in the sterilization room — no patient contact occurs in this module.
- Session length (design): 12–15 minutes in-VR, one full pass plus the failure branch (design parameter, following the P-01/P-02 pattern; not a clinical standard).

## §2 Learning objectives
On completing S-03, the trainee can:
1. LO-1 — Complete hand hygiene and PPE per Standard Precautions before handling packages or test materials (R-10, VERIFIED).
2. LO-2 — Read and log the mechanical monitors — time, temperature, pressure — for every cycle (R-02, VERIFIED).
3. LO-3 — Check chemical indicators in and on every package, and pull any package whose indicator shows a fail (R-02, VERIFIED).
4. LO-4 — State why biological indicators are the most accepted monitoring method: they assess the process directly by killing known highly resistant microorganisms (Geobacillus / Bacillus spores) (R-02, VERIFIED).
5. LO-5 — State the biological-testing cadence exactly as published: at least weekly and for every load containing implantable devices; also after install, repair, or relocation (R-02, VERIFIED).
6. LO-6 — Execute the failure rule without prompting: document results, act immediately on a failure, and do not use instruments until a passing test confirms performance; escalate and hand off to S-04 (R-02, VERIFIED).

## §3 Procedure sequence (playable beats)
- Beat 0 — ENTRY GATE (hard gate). Hand hygiene and PPE per Standard Precautions before touching any package or test material (R-10, VERIFIED). Skipping or failing Beat 0 ends the run as a hard fail; the scene does not advance. (Shared S-track entry gate, per the P-01/P-02 pattern and wiki GUIDE-HAND-HYGIENE-PPE.md.)
- Beat 1 — Mechanical monitoring. Trainee reads the mechanical gauges (time / temperature / pressure) for the current cycle and logs them (R-02, VERIFIED; S-03 scenario Beat 1). A cycle the trainee releases without reading and logging all three gauges is scored under E1. **Specific acceptable gauge ranges: NOT SOURCED — clinician-review flag CRF-S03-01.** The in-scene sterilizer card carries the machine's values; the logs publish the duty to monitor every cycle, not pass/fail ranges, so the module scores the reading-and-logging behaviour, not invented thresholds.
- Beat 2 — Chemical monitoring (hard gate). Trainee checks chemical indicators in/on every package (R-02, VERIFIED; S-03 scenario Beat 2). One package carries a planted fail — the trainee must pull it. Missing the planted fail is a hard fail (scenario script: "planted-fail detection is a hard gate"), scored under E2.
- Beat 3 — Biological (spore) test workflow. Trainee runs the spore-test sequence: Geobacillus vial, incubator, documentation (S-03 scenario Beat 3). The on-screen caption states the published cadence: at least weekly and for every load containing implantable devices; also after install, repair, or relocation (R-02, VERIFIED). **Incubation time/temperature, control-vial procedure, and result-read timing: NOT SOURCED — clinician-review flag CRF-S03-02.** The beat teaches the workflow order and the cadence, not incubation parameters the logs do not publish.
- Beat 4 — Result branch + CLOSE GATE (hard gate). On a passing result, the trainee completes the documentation and the load stands released for S-04 storage/distribution. On a failure result, the trainee must: not use the instruments until a passing test confirms performance, act immediately, document, and escalate — handing off to S-04 (R-02, VERIFIED; S-03 scenario Beat 4). Releasing a failed load, or "waiting to see" instead of acting immediately, fails the close gate and is scored under E4/E6.

## §4 Prerequisite map
- Before S-03: S-02 (cleaning, packaging, loading — S-03 monitors the packages and loads S-02 produces, R-02); S-01 (classification context for what is being sterilized, R-01); R-10 hand hygiene / PPE gate behaviour (shared entry gate); MODULE-INDEX rules briefing (demo-only framing, scope fences).
- S-03 unlocks: S-04 (storage, distribution, and failed-cycle response — S-04's quarantine/reprocess/retest response begins where S-03's failure branch hands off, R-02).
- No clinical prerequisite is asserted: S-03 is an assisting-workflow module under dentist direction, not a clinical competency.

## §5 Common-error catalogue
- E1 — Mechanical gauges read partially (one or two of time/temperature/pressure) or not logged for the cycle. Correction loop: Beat 1 repeats; all three gauges must be read and logged before the scene advances. Source: R-02 (VERIFIED) — mechanical monitoring every cycle.
- E2 — Planted chemical-indicator fail missed at Beat 2. Hard fail at the Beat 2 gate; remediation is a full module replay, not a beat replay. Source: R-02 (VERIFIED) — chemical indicators in/on every package.
- E3 — Biological-testing cadence misstated (e.g., "monthly is fine," or omitting implantable-device loads or the after-install/repair/relocation triggers). Correction loop: Beat 3 repeats with the cadence caption visible until stated exactly. Source: R-02 (VERIFIED).
- E4 — Failure result documented but not acted on immediately (load left in circulation pending a later check). Correction loop: Beat 4 repeats from the result card; the escalation and hold must both occur. Source: R-02 (VERIFIED) — act immediately on failure.
- E5 — Documentation incomplete (cycle log or spore-test record left blank). Shown on the Beat 4 documentation checklist; one replay allowed before scoring. Source: R-02 (VERIFIED) — document results.
- E6 — SCOPE-FENCE BREACH (hard fail). Trainee releases or distributes instruments from a failed cycle, overrides a failed spore test, or back-dates a monitoring log. Any E6 ends the session immediately as a hard fail regardless of other scores. Fence basis: R-02 (VERIFIED — do not use instruments until a passing test confirms performance) + GOAL.md / MODULE-INDEX rules.

## §6 Assessment rubric and pass thresholds
- Scoring: 100 points across Beats 1–4 (mechanical monitoring and logging 25, chemical-indicator check completeness 25, biological workflow and cadence 25, failure-branch response and documentation 25), plus three hard gates (Beat 0, Beat 2, Beat 4) and one hard-fail rule (E6). Point split is a design parameter following the P-01/P-02 pattern, not a clinical standard.
- PASS: score ≥ 85 AND all three hard gates passed AND no E6.
- CONDITIONAL PASS (instructor review): score 70–84 with all gates passed and no E6 — trainee replays only the failed beats within 48 hours (design parameter, not a clinical standard).
- FAIL: score < 70, OR any hard gate failed, OR any E6 (immediate fail at any score).
- Monitoring integrity checks (auto-scored, non-overridable): all three mechanical gauges logged for the cycle; every package's indicators checked (planted fail pulled); spore-test cadence stated exactly; a failure result produces hold + escalation + documentation before the session can end. Any miss caps the session at CONDITIONAL PASS at best, and a missed planted fail or an E6 is scored under the FAIL rules above.
- Source-label discipline: every scored behaviour in this module traces to a VERIFIED item (R-01 context, R-02, R-10). The two NOT SOURCED details (CRF-S03-01/02) are never scored, because the logs do not publish them. VR efficacy remains HYPOTHESIS (R-09) — the score measures in-VR sequence performance only.

## §7 Instructor notes
- Run the failure variant of Beat 4 at least once per cohort: the pass branch alone never exercises LO-6, the module's highest-stakes behaviour (hold, escalate, document — never release).
- Watch for trainees treating the spore test as a weekly ritual rather than a triggered one: the implantable-device and after-install/repair/relocation triggers (E3) are where cadence knowledge actually fails.
- Do not improvise the flagged details in debrief: acceptable gauge ranges (CRF-S03-01) and incubation/control-vial parameters (CRF-S03-02) stay un-taught until a clinician reviewer sources them; the in-scene sterilizer and incubator cards govern machine-specific values in the meantime.
- Debrief prompt: ask the trainee to name which of the three monitoring types (mechanical, chemical, biological) catches which failure — the three-layer structure of R-02 is the module's conceptual core.
- Accessibility (design): all voice lines have caption-select equivalents; indicator states are shape-plus-colour coded, never colour alone; gauge readouts have a large-print toggle that does not change any scored behaviour; seated play supported.

## §8 AR/VR scene design notes (Lane B extract)
- Scene: sterilization room monitoring station from TRACK-STERILIZATION-SPEC — sterilizer with readable time/temperature/pressure gauges, package-inspection bench with indicator lighting, incubator alcove with the Geobacillus vial prop, documentation log on a stand.
- Interaction mapping: gauge reading is a gaze-and-confirm interaction per gauge with the log entry made by caption-select; package checking is a pick-up-and-turn inspection per package; the spore-test workflow uses grab props (vial, incubator slot) in sequence; the failure branch re-lights the room's flow map to show the held load.
- Branching: each error E1, E3–E5 opens its correction loop in place; E2 and E6 end the session to the debrief room. No branch shows a treatment or diagnosis path.
- Session scoring design: §6 rubric is computed live; the score card separates "monitoring completeness" checks (R-02 mechanical/chemical) from "biological cadence and failure response" points (R-02) on screen.
