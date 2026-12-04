# Voice Training Pack — UnspokenSmiles VR (Pass 4, Workstream 4)

Date: 2026-12-04 · Status: **LOCAL STAGING ONLY** — nothing deployed, pushed, shared, sent, published, or generated. Credits spent by this workstream: **0**.
Project fence: demo-only VR dental-training prototype (NemulAI × Hack District hackathon, Impact track). No partnership or endorsement is claimed. Narration voices only what the source modules already state, with scope fences intact (the dentist designates, checks, and approves; no diagnosis).

Base path for script files below: `~/workspace/goals/unspokensmiles-vr-training-app/files/upgrade-2026-12-04/voice/scripts/`

---

## (a) Perilux Guide — go-live pack

### What is ready
- **Agent:** Perilux Guide, ElevenLabs ConvAI agent ID `agent_3501m8zpytwwebbar4v3ebdxv3h3`, Sarah voice, model eleven_multilingual_v2.
- **Tests:** 8/8 test questions passed (per `~/workspace/your_files/elevenlabs-track-2026-12/TRACK-STATUS.md`).
- **State: UNPUBLISHED.** The agent exists and is test-clean; it is not published and is not embedded anywhere.
- **Spec:** `~/workspace/your_files/site-voice-agents-2026-12/perilux-pro-AGENT-SPEC.md` (creation brief = Brief 6 in `CREATION-BRIEFS.md` in the same folder).

### KB reconciliation summary (defect D-06 — FIXED in draft)
- **Was (v1 KB + spec, from a 2026-11-05 repo review):** perilux.pro described as "a placeholder with TODO copy blocks," no real project content; embed held because "the site has no real content yet."
- **Truth (verified):** a complete site build was completed locally on 2026-11-11 (`~/workspace/your_files/perilux-site/BUILD-REPORT.md`; staged tree `~/workspace/your_files/perilux-site/site/`, 11 pages: home, programme, 3 sessions, stations, vr-training, resources, offer, courses, start-here).
- **Exact current state, and the only wording the KB may use:** complete site build staged locally, **NOT pushed, and perilux.pro does not yet serve it.** The site is never described as live or finished-and-published.
- **Reconciled draft:** `upgrade-2026-12-04/voice/perilux-guide-KB-v2-DRAFT.md` (in this goal's files) — full replacement KB text carrying the three sessions, the six stations A–F, the playable prototype and its stated limits, and the TradePath centre context, with every v1 guardrail kept. **Marked DRAFT — not applied to the live agent.**

### Embed placement spec
- Pages: **home page and programme page only** (per the agent spec: home + training overview/programme).
- Position: **floating, bottom-right.**
- Staged snippet (UNAPPLIED, not inserted into any site page): `upgrade-2026-12-04/voice/EMBED-SNIPPET-DRAFT.html` — uses the `<elevenlabs-convai>` element pattern with agent ID `agent_3501m8zpytwwebbar4v3ebdxv3h3`, following the estate's Ask Humanity page pattern (TRACK-STATUS §3).

### Staged privacy line for the host pages — DRAFT, for Mike's approval
> "This page offers a voice guide powered by ElevenLabs. The widget loads ElevenLabs' script, and voice conversations with the guide are processed by ElevenLabs."
This is a plain factual statement only. It is not a privacy policy, and no privacy policy is invented or implied beyond it.

### Exact remaining go-live gates (all three required, in this order of dependency)
1. **Mike's word** — explicit approval to publish the agent and embed it (including approval of the KB v2 draft and the privacy line above).
2. **Site push** — the staged perilux site build must be pushed so perilux.pro actually serves the home and programme pages the widget will sit on.
3. **Dashboard embed code copied at go-live** — the exact script URL / embed code must be copied from the ElevenLabs dashboard at go-live and placed into the staged snippet; no script URL is guessed or pre-filled.
Until all three are met: agent stays unpublished, snippet stays unapplied, KB v2 stays a draft.

---

## (b) Narration manifest

Voice for all generation: **Sarah, voice ID `EXAVITQu4vr4xnSDxMaL`**, model eleven_multilingual_v2.
**Open check (UNVERIFIED):** the dashboard picker showed Sarah with ID `gJU2icYQsdEmbGJ65Z8W`; whether that is the same voice as `EXAVITQu4vr4xnSDxMaL` is UNVERIFIED — Mike's ~30-second listen settles it. All manifests specify `EXAVITQu4vr4xnSDxMaL` and carry this open check. Do not generate until Mike settles it, or explicitly waives it.
Character-count method: python sum of the lengths of all non-header lines in each file (header comment line excluded). 1 credit ≈ 1 character, so projected credits = narration characters. **Generation status for every row: STAGED (not generated).**

| # | Module | Lang | File | Narration chars | Cumulative (lang) |
|---|---|---|---|---|---|
| 1 | P-01 Oral hygiene instruction | EN | scripts/en/P-01-en.txt | 952 | 952 |
| 2 | P-02 Fluoride varnish workflow | EN | scripts/en/P-02-en.txt | 1,002 | 1,954 |
| 3 | C-02 Four-handed dentistry | EN | scripts/en/C-02-en.txt | 779 | 2,733 |
| 4 | S-02 Cleaning, packaging, loading | EN | scripts/en/S-02-en.txt | 826 | 3,559 |
| 5 | S-03 Sterilization monitoring | EN | scripts/en/S-03-en.txt | 905 | **EN total 4,464** |
| 6 | P-01 | ES | scripts/es/P-01-es.txt | 1,095 | 1,095 |
| 7 | P-02 | ES | scripts/es/P-02-es.txt | 1,172 | 2,267 |
| 8 | C-02 | ES | scripts/es/C-02-es.txt | 883 | 3,150 |
| 9 | S-02 | ES | scripts/es/S-02-es.txt | 895 | 4,045 |
| 10 | S-03 | ES | scripts/es/S-03-es.txt | 1,017 | **ES total 5,062** |
| 11 | P-01 | FR | scripts/fr/P-01-fr.txt | 1,172 | 1,172 |
| 12 | P-02 | FR | scripts/fr/P-02-fr.txt | 1,230 | 2,402 |
| 13 | C-02 | FR | scripts/fr/C-02-fr.txt | 877 | 3,279 |
| 14 | S-02 | FR | scripts/fr/S-02-fr.txt | 898 | 4,177 |
| 15 | S-03 | FR | scripts/fr/S-03-fr.txt | 1,066 | **FR total 5,243** |
| 16 | P-01 | PT | scripts/pt/P-01-pt.txt | 1,096 | 1,096 |
| 17 | P-02 | PT | scripts/pt/P-02-pt.txt | 1,145 | 2,241 |
| 18 | C-02 | PT | scripts/pt/C-02-pt.txt | 839 | 3,080 |
| 19 | S-02 | PT | scripts/pt/S-02-pt.txt | 849 | 3,929 |
| 20 | S-03 | PT | scripts/pt/S-03-pt.txt | 992 | **PT total 4,921** |

### Totals and ceiling check
- EN: 4,464 · ES: 5,062 · FR: 5,243 · PT: 4,921
- **Overall: 19,690 narration characters → projected 19,690 ElevenLabs credits**
- **Project ceiling: 20,000 credits total. 19,690 ≤ 20,000 — PASS, with 310 credits of headroom.**
- Credits actually spent: **0** (no audio generated; no signed-in Creator dashboard session was available to this workstream, and generation was out of scope for this pass).
- Sources: P-01 ← `DEEP-TRAINING-P-01.md`; P-02 ← `DEEP-TRAINING-P-02.md`; C-02, S-02, S-03 ← `SCENARIO-SCRIPTS-TRANCHE-1.md`. Core module set: P-01, P-02, C-02, S-02, S-03 (per `MODULE-INDEX.md`).
- Script format: one header comment line (module, language, source file, draft status for non-EN), then only narration lines — instructor intro, one line per beat/step in source order, and a close line carrying the scope fence.

---

## (c) Translation status
- **English is the source of truth.** EN scripts are the approved-wording basis for any generation.
- **ES / FR / PT scripts are DRAFT translations pending human review** (estate rule). No non-English narration may be generated for real use until a human reviews that language's scripts.
- **FR and PT are first drafts:** no FR or PT narration existed anywhere in this project before this pack. They are labelled as first drafts in each file header and must stay labelled until human review clears them.
- ES scripts are likewise draft translations pending human review (header-labelled in every file).

---

## Blockers / open items
1. Sarah voice-ID sameness check (see §b) — Mike's ~30-second listen; generation should not proceed on an unverified voice ID.
2. Human review of ES, FR, and PT drafts before any non-English generation.
3. Go-live gates in §(a) — Mike's word, site push, dashboard embed code at go-live. None has been met in this pass, by design.
