# Tools Inventory — UnspokenSmiles VR Training Project

**Date:** 2026-12-04 · **Workstream 5.** Every version below was read from the file named; nothing is guessed. Where a version could not be determined from the artifact itself, that is stated rather than filled in.

## 1. Build & runtime

| Item | Version / state (evidence) | Recommendation |
|---|---|---|
| Artifact build system (`unspokensmiles-vr-training`) | **v66**, live in Library, **unshared** (artifact status verified by coordinator 2026-12-04; review §1.1). Source: `~/workspace/ts-spaces/unspokensmiles-vr-training/index.html`, 4,048,566 B, SHA-256 `b0ca0b23ccee132643887d2f899bba0cb231202101c21d319c9d236a9f8fde23` (recomputed in the Workstream 2 audit — matches). Builder-managed via artifact tools only; the folder's AGENTS.md forbids hand-editing `.space-build/` and `bun run build`. Versions kept: newest 10 (v57–v66 at review time). | **Keep.** All upgrade passes go through `artifact.edit`; never hand-edit. |
| three.min.js (app-local) | 865,452 B, SHA-256 `9ff3d7a095dfd46012bbb01c48589fa0158e264d16c5a9ae262819def898df1b`. **Version: not determinable from the file** — the bundle is fully minified with no version string and no licence banner in its header (read directly, Workstream 2 audit §5). Export names present (e.g. `AgXToneMapping`, `BatchedMesh`) indicate a recent three.js generation, but no release number is recorded here because none is evidenced. | **Keep local** (no CDN substitution — that is a security strength). At the next builder pass, record provenance (upstream release + MIT LICENSE copy) beside the file. |
| App WebP imagery (5) | `hero-clinic.webp` 443,060 B · `guide-operatory.webp` 618,222 B · `guide-prevention.webp` 398,076 B · `guide-sterilization.webp` 373,460 B · `guide-virtual-patient.webp` 640,182 B — estate-generated per the build record; no third-party models/textures in the folder. | **Keep.** |

## 2. TradePath IWSDK source (read-only data origin — NOT edited in this upgrade)

Read directly from `~/workspace/your_files/tradepath-iwsdk/package.json` (project name `tradepath-iwsdk`, version `0.1.0`, private, `"type": "module"`):

| Dependency | Pin (verbatim) |
|---|---|
| `@iwsdk/core` | `1.1.0-rc.2` (exact) |
| `three` | `npm:super-three@0.185.0` (npm alias; also forced via `overrides`) |
| `@pmndrs/uikit`, `@pmndrs/uikit-horizon`, `@pmndrs/uikit-lucide` | `^1.0.74` each |
| `vite` | `^7.1.4` (devDep) |
| `typescript` | `^5.5.0` (devDep) |
| `@types/three` | `^0.185.0` (devDep) |
| `@iwsdk/reference`, `@iwsdk/cli`, `@iwsdk/vite-plugin-dev` | `1.1.0-rc.2` each (devDeps) |
| `@meta-quest/metavr` | `^1.8.1` (devDep) |
| `sharp` | `0.35.4` (override) |
| `engines.node` | `>=20.19.0 <21.0.0-0 \|\| >=22.12.0 <23.0.0-0 \|\| >=24.0.0` |

Data files the Perilux site was built from: `src/tradepath-stations-data.ts` (28,413 B) and `src/data/tradepath-training-centre.json` (9,747 B) per the review §1.5. The folder's own `AGENTS.md` governs any work inside it (`iwsdk.config.json` is the project authority; import Three from `@iwsdk/core`, never from `three`; run `npm run typecheck` before testing). **Recommendation: Keep, read-only.** The `@iwsdk/*` pins are release candidates (1.1.0-rc.2) — revisit only if a future pass scopes real IWSDK work; not part of this upgrade.

## 3. Perilux site stack (staged)

| Item | State | Recommendation |
|---|---|---|
| Static site tree | Hand-written HTML/CSS, **no build step, no framework**: 11 HTML pages + `assets/style.css` (7,571 B) + `agent.json` + `llms.txt` + `robots.txt` + `sitemap.xml` + `CNAME` (`perilux.pro`). GitHub Pages hosting pattern. Built 2026-11-11; agent-layer merge 2026-11-13 and design pass 2026-11-15 recorded in `agent.json`. **Not pushed**; DNS untouched. | **Keep** as the staged source. Pre-push gates: D-03 ruling, CSP/referrer application, D-09 og-card — see `security/SITE-SECURITY-HEADERS.md` §2. |
| PostHog snippet (in all 11 pages) | Active analytics + session-recording loader, project key `phc_AfeseXtVkLCtEqQhj8mgTg3uCbFvioCdmTB2E4kZGxE2`, `api_host: https://us.i.posthog.com` (audit §3.2). | **Retire from this site** unless Mike rules otherwise — see audit defect D-03. |
| `assets/og-card.png` | **Missing** — referenced by every page's `og:image`/`twitter:image`; `assets/` holds only `style.css`. | **Fix pre-push** (add file or drop metas) — defect D-09. |

## 4. Curriculum & voice tooling

| Item | State (evidence) | Recommendation |
|---|---|---|
| Curriculum source files | `~/workspace/your_files/unspokensmiles-2026-11/` — 21 files: MODULE-INDEX (3 tracks × 4 modules), DEEP-TRAINING-P-01/P-02, scenario scripts, research logs R-01–R-15, 4 wiki guides, walkthrough script (review §1.2). | **Keep** — the single source all content passes draw from. |
| App narration (in-app) | Browser `speechSynthesis` (20 occurrences in the build) + on-screen captions; no ElevenLabs dependency inside the app. | **Keep.** |
| ElevenLabs ConvAI — Perilux Guide | Agent `agent_3501m8zpytwwebbar4v3ebdxv3h3`, Sarah voice, tested 8/8, **UNPUBLISHED** (per UPGRADE-REVIEW §1.4, citing `~/workspace/your_files/elevenlabs-track-2026-12/TRACK-STATUS.md` 2026-12-04; this audit re-confirmed the Guide's row in TRACK-STATUS — "Perilux Guide … perilux.pro (held — site has no real content yet)" — but did not re-locate the agent-ID string itself in that file, so the ID is carried on the review's verification). Spec/KB: `~/workspace/your_files/site-voice-agents-2026-12/perilux-pro-AGENT-SPEC.md` / `perilux-pro-KNOWLEDGE-BASE.md`. | **Keep, unpublished.** Go-live gates in review §7 (KB reconciliation D-06, staged embed, Mike's word). |
| Sarah voice IDs (estate-wide open check) | TRACK-STATUS records the track host voice as Sarah `EXAVITQu4vr4xnSDxMaL`, model `eleven_multilingual_v2`; the dashboard voice picker showed "Sarah — Mature, Reassuring, Confident" as `gJU2icYQsdEmbGJ65Z8W`. **Sameness UNVERIFIED** — a ~30-second preview listen by Mike settles it (TRACK-STATUS §"Open check"). New narration generation uses the recordings' ID (`EXAVITQu4vr4xnSDxMaL`) and flags the check. | **Keep both IDs recorded; do not merge or "fix" either** until Mike's listen. |
| Wiki voiceover MP3 | `~/workspace/your_files/unspokensmiles-vr-wiki/voiceover-120s.mp3`, 1,020,517 B — no transcript in its folder (audit §4, defect D-04). | **Keep**; transcript owed by Pass 3/4. |

## 5. Stale / duplicated items

| Item | State | Recommendation |
|---|---|---|
| Standalone HTML snapshot | `~/workspace/your_files/unspokensmiles-vr-training/unspokensmiles-vr-training.html` — **10,178,055 B**, SHA-256 `47cc0283c503944a221baecbb3f6fac45464527f9cb68770adae24a1e1c22603`, dated 2026-11-21; still contains Google Fonts references (2 hits). It is ~2.5× the current build's size and predates v66 by many passes. | **Retire or refresh** — it no longer represents the app. Refresh only as part of Mike's demo-push decision (review D-07); otherwise archive it out of the active folder so it stops being mistaken for the current build. |
| Push-repo copy | `~/workspace/your_files/unspokensmiles-vr-push/` — contains only `README.md`, `docs/`, and a 495 B-class redirect `index.html` (meta-refresh + `location.replace` to `unspokensmiles-vr-training.html`). **The redirect's target file is not inside this folder** — the snapshot it points at lives in the sibling folder above — so the local push copy is incomplete/stale relative to whatever was actually pushed for the 2026-11-11 GitHub Pages demo. | **Retire as a working copy.** Treat as a historical record only; any future push should be regenerated from the current artifact build under Mike's D-07 decision, not by reviving this folder. |
| Live GitHub Pages demo | Nov 11 build state, not v66 (review D-07). | **Mike's decision** — no action in this upgrade. |

## 6. Summary of recommendations

- **Keep:** artifact build system (v66 pipeline), local three.min.js (add provenance note), WebP set, TradePath IWSDK project (read-only, pins as recorded), Perilux site tree (staged), curriculum source files, speechSynthesis narration, Perilux Guide agent (unpublished).
- **Update (staged, pending owners):** site CSP/referrer + D-03 resolution + og-card (Mike/pre-push pass); app CSP/referrer + font self-hosting + D-10 link fix (builder pass).
- **Retire:** the 10,178,055 B standalone snapshot as a representation of the current app; the `unspokensmiles-vr-push` folder as a working copy; the PostHog snippet from the staged site (unless Mike rules to keep it with disclosure).
- **Unresolved by evidence, not by oversight:** three.min.js release version (not present in the file); PostHog key→project mapping (not determinable from source); Sarah voice-ID sameness (Mike's listen).
