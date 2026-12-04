# UnspokenSmiles VR Training — Full Upgrade Review

**Date:** 2026-12-04 (America/Los_Angeles)
**Order:** Mike's full-upgrade order, 2026-12-04 ~14:03 PT — sustained multi-pass loop, local staging only.
**Status of this file:** Review written before the upgrade passes. Pass results are appended in §9 as each pass is verified; nothing in §9 is claimed until the pass lands and is read back.

> **Framing (unchanged, absolute):** Demo-only prototype offer for the NemulAI × Hack District hackathon, Impact track. Not a licensed training product. No partnership, pilot, endorsement, or contact is claimed with Unspoken Smiles, NemulAI, Hack District, or any equipment vendor. Trainees practise assisting/education workflows only, under dentist direction. Diagnosis and treatment decisions stay with the supervising dentist. VR practice ≠ clinical hours. Simulation ≠ certification.

---

## 1. Estate inventory (verified on disk, 2026-12-04)

### 1.1 The playable build (primary upgrade target)
- **Artifact:** `unspokensmiles-vr-training` ("UnspokenSmiles VR Training"), Library-only, **not shared** (verified via artifact status 2026-12-04). Live version **v66** — the kids-loop final verification sweep (K9) on top of passes K1–K8 and 55+ content passes.
- **Source on disk:** `~/workspace/ts-spaces/unspokensmiles-vr-training/index.html` — **4,048,566 B**, SHA-256 `b0ca0b23ccee132643887d2f899bba0cb231202101c21d319c9d236a9f8fde23`, 14,545 lines. Identical hash in `.space-build/index.html` (the built bundle; never hand-edited — all changes go through the artifact tools per the folder's AGENTS.md).
- **Assets:** `assets/three.min.js` (865,452 B, local — no CDN), 5 WebP images (hero-clinic 443,060 B; guide-operatory 618,222 B; guide-prevention 398,076 B; guide-sterilization 373,460 B; guide-virtual-patient 640,182 B).
- **Content scale in the build (from the build record):** quiz bank 460 questions (23 sets), 106 scenarios, 284 glossary terms, six playable "Follow Mira" walkthroughs, kids layer (games, storybook, printable picture checklists), Teeth & Calculus Lab (EN/ES), graded runs, Simulation Studio.
- **Pushed repo copy (older, separate):** `~/workspace/your_files/unspokensmiles-vr-push/` (README + 495 B redirect index + docs) and a 10,178,055 B standalone HTML snapshot at `~/workspace/your_files/unspokensmiles-vr-training/unspokensmiles-vr-training.html`. The GitHub Pages demo recorded live 2026-11-11 is **not** the current v66 build — version drift between the artifact and the public repo copy is a known gap (see §6, D-07).

### 1.2 Curriculum source (the verified material all content work must draw from)
`~/workspace/your_files/unspokensmiles-2026-11/` — 21 files:
- **Module index:** 3 tracks × 4 modules — Prevention P-01–P-04, Chairside C-01–C-04, Sterilization S-01–S-04 (`build/MODULE-INDEX.md` + three track specs).
- **Full-depth modules (2 of 12):** `build/DEEP-TRAINING-P-01.md` (10,629 B — oral hygiene instruction; objectives, 8 playable beats, error catalogue E1–E7, 100-point rubric, two hard gates) and `build/DEEP-TRAINING-P-02.md` (12,262 B — fluoride varnish workflow; 7 beats, three hard gates, designation-gate pattern).
- **Scenario scripts:** `build/SCENARIO-SCRIPTS-TRANCHE-1.md` (S-02, S-03, P-02, C-02 playable scripts).
- **Research logs R-01–R-15** (`research/RESEARCH-LOG-001..004.md`): every clinical step in the curriculum traces to a labelled item — VERIFIED (CDC, ADA, Community Guide CPSTF, NC DHHS, state rules), REPORTED (R-07 chairside duties; R-13 historical), or HYPOTHESIS (R-09 VR efficacy — never an outcome claim). R-14 (ADA primary page, VERIFIED) supersedes R-13's technique points; P-01 still cites R-13 in places — a known citation-modernisation item (§6, D-05).
- **Wiki guides (4):** hand hygiene & PPE, prevention/fluoride/sealant, sterilization workflow, waterline maintenance (`wiki/`).
- **Walkthrough script:** `video/WALKTHROUGH-SCRIPT-v1.md` — full shot list; **the video itself is not recorded** (production is Mike's step).
- **Fleet packets:** `~/workspace/your_files/reach-hackathon-2026-11/fleet-loop/unspokensmiles/` — P4 QA checklist for P-01 and P5 citation check for P-02, both PREPARED/GATED (desk-side only; never executed on a device; fleet Muse accounts 0/5). Their checklists are adopted as this upgrade's content-QA gates (§8).

### 1.3 The Perilux site (project home — staged, not the live site)
- `~/workspace/your_files/perilux-site/site/` — 11 HTML pages + `assets/style.css` + `agent.json` + `llms.txt` + `robots.txt` + `sitemap.xml` + `CNAME`, built 2026-11-11 (`BUILD-REPORT.md`): home, programme, 3 session pages, stations (six-station blueprint A–F), VR training, resources, offer, courses, start-here. Framing label verified on every page at build time; internal links verified; **not pushed, DNS untouched** — perilux.pro still points at a dead Vercel deployment per the build record.
- A later agent-layer merge (2026-11-13) and design pass (2026-11-15) are recorded inside `agent.json`; the local tree is the staged source for both.
- **Stale-record conflict (flagged, not smoothed):** the Perilux Guide spec/KB (2026-12-03, §1.4) still describes perilux.pro as "a placeholder with TODO copy blocks" from a 2026-11-05 repo review. That was true of the GitHub repo on Nov 5; the full local site build landed Nov 11. The Guide's knowledge base must be reconciled to the Nov 11 build before any go-live (see §7).

### 1.4 Voice assets
- **Perilux Guide** — ElevenLabs ConvAI agent `agent_3501m8zpytwwebbar4v3ebdxv3h3`, Sarah voice, tested 8/8, **UNPUBLISHED** (per `~/workspace/your_files/elevenlabs-track-2026-12/TRACK-STATUS.md`, 2026-12-04). Spec + KB: `~/workspace/your_files/site-voice-agents-2026-12/perilux-pro-AGENT-SPEC.md` / `perilux-pro-KNOWLEDGE-BASE.md`; creation brief in `CREATION-BRIEFS.md` (Brief 6). Embed held: the Dec 3 spec gates it on the site carrying real content — the Nov 11 local build satisfies the content condition locally, but the site is not live, so the embed ships only inside a Mike-approved site push.
- **Voice-ID open check (estate-wide):** dashboard Sarah ID `gJU2icYQsdEmbGJ65Z8W` vs recordings' `EXAVITQu4vr4xnSDxMaL` — sameness UNVERIFIED; a ~30-second preview listen by Mike settles it. Any new narration generation in this upgrade uses the recordings' ID and flags the check in the manifest.
- **No instructor-narration pack exists yet** for the training modules — the walkthroughs use browser `speechSynthesis` (26 references in the build). Workstream 4 creates the scripted pack.

### 1.5 Tooling
- **Artifact build:** web-artifact tools only (folder AGENTS.md: no hand-editing `.space-build/`, no `bun run build`). Versions kept: newest 10 (v57–v66 at review time).
- **TradePath IWSDK source** (`~/workspace/your_files/tradepath-iwsdk/`): the dental programme's data origin — `package.json` pins `@iwsdk/core` 1.1.0-rc.2, three via `super-three` 0.185.0, vite ^7.1.4, typescript ^5.5.0; `src/tradepath-stations-data.ts` (28,413 B) and `src/data/tradepath-training-centre.json` (9,747 B) hold the station/session data the Perilux site was built from. Its AGENTS.md rules (iwsdk.config.json is the project authority; import Three from `@iwsdk/core`; typecheck before testing) govern any work inside that folder — this upgrade treats it as **read-only data source** unless a pass explicitly scopes otherwise.
- **Three.js in the artifact:** local minified build (865,452 B); revision string is minified beyond direct reading — version is recorded as "local three.min.js, 865,452 B, hash-verified as part of the bundle" rather than a guessed release number.

---

## 2. Environments — current state

From a full source pass over the 4.05 MB build (2026-12-04):

- **Scenes/rooms present:** Reception, Operatory, Sterilization Room, Radiography Room, School-Screening / Outreach Hall, plus the six-station blueprint (A Operatory Orientation/PPE · B Chairside Four-Handed · C Sterilisation · D School Screening · E Virtual Patient · F Emergency Drill), the Teeth & Calculus Lab, a capstone "full clinic day," and 100+ scenario cards (fictional demo patients only — Mina, Theo, Ada, Luis, Sana, Noah).
- **WebXR:** real session support present (137 WebXR references; `immersive-vr` session requests) plus magic-window desktop/mobile mode.
- **Rendering today:** WebGL with `antialias`, ACES filmic tone mapping, device-pixel-ratio scaling; lights = hemisphere + ambient + 3 directional + 1 point; materials = 31 `MeshStandardMaterial` uses; geometry is primitive-based (box/cylinder/sphere/plane/torus counts in single digits per type at the top level, procedurally instanced by the build functions); **no shadow maps enabled** (`shadowMap` count 0), **no `outputColorSpace`/`SRGBColorSpace` configuration found**, no `MeshPhysicalMaterial`, no instanced-mesh usage at source level, no environment/IBL lighting.
- **Interaction:** extensive — hotspots, graded runs with live scoring, step sequences, timers, teach-back dialogue wheels, caption-select alternatives to voice input, reduced-motion support (23 `prefers-reduced-motion` references), tab-visibility auto-pause.
- **Assessment of the gap:** the scenes are functionally deep but visually flat — unshadowed primitive geometry, no colour-space management, no PBR material variety, no environment lighting. This is exactly what Mike's no-limits graphics directive (2026-11-28) targets. Upgrade direction in §8, Pass 1.

## 3. Training content — current state

- **In-app content is far ahead of the source curriculum files:** the app carries 460 quiz questions, 106 scenarios, 284 glossary terms and six walkthroughs, while the documented curriculum (MODULE-INDEX) specifies 12 modules of which only P-01 and P-02 exist at full training depth; the other 10 exist as specs + scenario scripts + in-app implementations without a standalone deep-training document.
- **Source discipline is strong:** every documented step traces to R-01–R-15 with VERIFIED/REPORTED/HYPOTHESIS labels; scope fences (dentist designates/checks/approves; no diagnosis; state scope varies) are structural, not decorative — they are scored hard-fails (P-01 E7, P-02 E6).
- **Known content defects/gaps at review:**
  - P-01 cites R-13 (REPORTED) for technique points that R-14 has since VERIFIED against the ADA primary page — citation modernisation owed (the fleet P4 checklist predates R-14 and must be updated with it).
  - Two-source tension on child toothpaste amounts (CDC R-12 vs ADA R-14) is documented in R-14's note and deliberately **not** merged — instructor material must surface both framings.
  - No downloadable/printable curriculum guides exist for the 12 modules as a set (the kids layer has printable picture checklists; the wiki has 4 guides; the Fellow-depth curriculum has none).
  - French and Portuguese are absent from the build (0 references each); Spanish is extensive (193 references) but the kids-layer walkthroughs carry partial ES with "translation pending verification" notes. The estate's audience languages are EN/ES/FR/PT.
  - Station F (Emergency Drill) is labelled a stretch goal in the blueprint and has the thinnest source base — anything clinical there stays behind the clinician-review flag (§8, Pass 3 rules).

## 4. Security + compliance posture — current state

Verified by source inspection of the app build and the staged Perilux site (2026-12-04):

**Strengths**
- The app collects and transmits **nothing by design**: zero `fetch`/`XMLHttpRequest`/`WebSocket`, zero `localStorage`/`sessionStorage`/`IndexedDB`, zero media-device APIs (`getUserMedia`/`MediaRecorder`) in the 4.05 MB source. Progress is session-only. All patients are fictional; no personal data exists in the content.
- Three.js is a **local asset** — no CDN script dependency. The only external script-style load is the local `assets/three.min.js`.
- All 74 `target="_blank"` links in the app carry `rel="noopener"`. All 7 `<img>` elements carry `alt`. No iframes.
- The Perilux site tree is fully static: no scripts, no forms, no iframes, no storage/network APIs in any page.

**Defects / exposures (register in §6)**
- **D-01 — Google Fonts is the app's one automatic third-party request** (fonts.googleapis.com CSS + fonts.gstatic.com files): leaks visitor IP/UA/referrer to Google on every load and is a runtime dependency on a third party. Fix: self-host or system-font stack (Pass 2).
- **D-02 — No Content-Security-Policy or referrer-policy meta** in the app or the site pages. Fix: add restrictive meta CSP + `referrer` policy suited to a static single-file build (Pass 2).
- **D-03 — PostHog endpoint present in the staged site's pages** (`us.i.posthog.com` appears in all 11 pages' markup): needs a determination — if it is an active analytics ingest reference, it contradicts the site's "no data collection" posture and must be removed or disclosed before any push; if it is inert metadata, it still gets documented. (Pass 2 audit item.)
- **D-04 — Audio-led training has no caption track layer:** the app has **no `<audio>`/`<video>`/`<track>` elements**; narration is `speechSynthesis` with on-screen caption text for walkthroughs, but there is no transcript/captions file set for narration as a whole, and the 120-second wiki voiceover MP3 (`unspokensmiles-vr-wiki/voiceover-120s.mp3`, 1,020,517 B) has no transcript in its folder. Fix: transcript pack (Pass 3/4).
- **D-05 — Citation staleness** (P-01/R-13 → R-14) — §3.
- **D-06 — Perilux Guide KB staleness** (placeholder-site claim vs Nov 11 build) — §1.3/§7.
- **D-07 — Version drift:** live GitHub Pages demo (Nov 11 state) vs artifact v66; the site links the old demo. Not fixable without a push decision — Mike's call, recorded here.
- **Licences:** estate-generated WebP imagery + procedural geometry — no third-party models/textures found in the build; source links are attribution links to CDC/ADA/DANB/state pages, not embedded third-party content. Font licence exposure disappears with D-01's fix.

## 5. Tools — current state

| Tool / asset | State at review | Action in this upgrade |
|---|---|---|
| Artifact `unspokensmiles-vr-training` | v66 live in Library, unshared | Passes 1–2 via `artifact.edit` only |
| `index.html` source (ts-spaces) | 4,048,566 B, hash above | Never hand-edited; builder-managed |
| `three.min.js` | Local, 865,452 B | Keep local; no CDN substitution |
| TradePath IWSDK project | Data source; deps pinned (see §1.5) | Read-only inventory; no edits this loop |
| Perilux site tree | 11 pages staged, unpushed | Guide embed pack staged into the tree as a **separate, unapplied** snippet file only |
| Curriculum files | 21 files, 2/12 modules at full depth | Pass 3 expansion + guides |
| Voice | ConvAI agent exists; no narration pack | Pass 4 scripts + manifest; generation only if a signed-in Creator dashboard session is available to the acting agent |

## 6. Defect register

| ID | Severity | Defect | Owner pass | Status at review |
|---|---|---|---|---|
| D-01 | Medium (privacy) | Google Fonts automatic third-party load in the app | Pass 2 | Open |
| D-02 | Low | No CSP / referrer-policy meta (app + site) | Pass 2 | Open |
| D-03 | Medium (privacy/compliance) | `us.i.posthog.com` reference in all 11 staged site pages — purpose unverified | Pass 2 | Open — audit first |
| D-04 | Medium (accessibility) | No transcript/caption set for narration; wiki voiceover MP3 lacks a transcript | Pass 3/4 | Open |
| D-05 | Low (accuracy) | P-01 technique citations still point at R-13 (REPORTED) after R-14 VERIFIED them | Pass 3 | Open |
| D-06 | Medium (accuracy) | Perilux Guide KB describes the site as a placeholder (Nov 5 state) | Pass 4 | Open |
| D-07 | Info | Public GitHub Pages demo is the Nov 11 build, not v66 | — | Mike's decision (push) |
| D-08 | Low (accessibility) | FR/PT absent from the app; kids-layer ES partial with pending-verification notes | Pass 3/4 | Open — scripts staged; in-app integration is a later build pass |

## 7. Voice go-live readiness (Perilux Guide)

- Agent: created, 8/8 test-clean, unpublished — **do not publish in this loop.**
- The Dec 3 embed gate ("real site content first") is satisfied by the Nov 11 local site build; the remaining gates are (a) KB reconciliation (D-06), (b) a staged embed snippet + placement spec (home + programme/training-overview pages only, per the spec's placement rule), (c) a host-page privacy line for Mike's approval, and (d) Mike's go-live word plus the site push itself. All four are staged in Pass 4; none is fired.

## 8. Upgrade plan by pass

- **Pass 1 — Environments (artifact edit):** renderer colour management (sRGB output), soft shadow mapping with grounded focal objects, environment/room lighting richness, PBR material variety (physical materials where the stack supports them), higher-detail procedural props for the operatory (dental chair, delivery unit, instrument trays with laid-out instruments), sterilization room (autoclave, ultrasonic bath, pouch sealer, one-way flow floor marking), screening hall and patient-interaction dressing — all inside the existing scenes and interaction contracts; no content, scoring, or framing changes. Verify: builder report + version increment; no share state change.
- **Pass 2 — Security + accessibility hardening (artifact edit):** remove the Google Fonts runtime dependency (self-contained font stack), add restrictive CSP + referrer-policy meta, confirm every narration-led flow shows its text equivalent on screen, keep zero-collection posture (no new network calls, no storage). In parallel, the site-tree audit resolves D-03 and stages CSP guidance for the site's eventual push (no push in this loop).
- **Pass 3 — Training content:** (a) modernise P-01 citations R-13 → R-14 where R-14 covers them, keeping the interdental-cleaning point labelled REPORTED and the R-12/R-14 two-source note visible; (b) write the remaining deep-training documents to the P-01/P-02 pattern **only where the research logs already source every step** — and flag, never fill, any step the logs do not source (clinician-review list); (c) produce the printable/downloadable curriculum guide set (12 modules, sourced, demo-labelled) in the goal files; (d) run the fleet P4/P5 checklists (updated for R-14) over P-01/P-02 and record pass/fail per check.
- **Pass 4 — Voice + multilingual:** (a) Perilux Guide go-live pack (KB reconciliation draft, embed snippet staged unapplied, placement + privacy line) — agent stays unpublished; (b) instructor narration scripts for the core modules in EN + ES + FR + PT with a generation manifest and a hard **20,000-credit ceiling** for this project (character counts logged per script; generation only via a signed-in Creator dashboard session if one is available to the acting agent — otherwise scripts + manifest staged ready to generate; WAVE assets and its separate 5,000 cap untouched).
- **Pass 5 — Tools + close-out:** tooling/version inventory finalised in §5, defect register closed out in §6/§9, final report to the main chat with paths, sizes, verification, credits spent, and the decisions staged for Mike (site push + Guide publish, demo-repo refresh, walkthrough video recording, clinician-review items).

**Fences for every pass:** no deploy/push/share; no sends or outreach; no purchases; no invented clinical guidance, partners, or numbers; demo labelling intact; personal data never collected or published; file tools for writes, read-back verification for every landing.

## 9. Pass results

_(Appended as each pass verifies. Empty at review time.)_
