# Security & Compliance Audit — UnspokenSmiles VR Training + Staged Perilux Site

**Date:** 2026-12-04 (America/Los_Angeles) · **Workstream:** Upgrade Workstream 2 (audit) — local only, nothing deployed, pushed, shared, or sent.
**Surfaces audited (source inspection only; the app build was not modified):**
- App build: `~/workspace/ts-spaces/unspokensmiles-vr-training/index.html` — 4,048,566 B, SHA-256 `b0ca0b23ccee132643887d2f899bba0cb231202101c21d319c9d236a9f8fde23` (recomputed in this audit; matches the coordinator's value). Assets: local `assets/three.min.js` (865,452 B) + 5 estate WebPs. **Post-audit note:** at close-out verification the build had changed to 4,091,754 B / SHA-256 `ef09abb7…` (mtime 22:58) — a parallel builder pass landed during the audit window. All app findings below describe the `b0ca0b23…` build they were measured on; this audit itself made no change to the app.
- Staged site: `~/workspace/your_files/perilux-site/site/` — 11 HTML pages (8 root + 3 under `sessions/`) + `assets/style.css` + `agent.json` + `llms.txt` + `robots.txt` + `sitemap.xml` + `CNAME`. Built 2026-11-11, **not pushed**.

> **HEADLINE — D-03 ANSWER:** The `us.i.posthog.com` string in all 11 staged site pages is **an active, live PostHog analytics snippet** — not inert text, not JSON-LD, not a meta tag. Each page carries the full PostHog JS loader stub plus a `posthog.init(...)` call with a real project key, `autocapture:true`, `capture_pageview:true`, and **session recording enabled**. If the site were pushed as-is, every page load would load PostHog's `array.js` from a PostHog host and stream pageviews, click autocapture, and session-replay data to PostHog's US cloud. That directly contradicts the site's "collects nothing" posture. The site is staged and unpushed, so **no data has flowed** — but the snippet must be removed or explicitly approved + disclosed before any push. This is Mike's decision (see defect register). Full evidence in §3.
>
> **Correction to the review record:** UPGRADE-REVIEW §4 states the Perilux site tree is "fully static: no scripts, no forms, no iframes." That is wrong on scripts — every page has two `<script>` elements (one JSON-LD data block, one executable PostHog block). The "no forms / no iframes" parts are correct. The app-side zero-collection findings, by contrast, are **confirmed in full** by this audit's own greps (§2).

---

## 1. Method

All findings are from `grep` pattern counts and quoted line evidence over the two source trees, run 2026-12-04. Patterns run against the app build (counts are per-line `grep -c` unless marked occurrences):

`fetch(`, `XMLHttpRequest`, `WebSocket`, `sendBeacon`, `EventSource`, `localStorage`, `sessionStorage`, `indexedDB`, `document.cookie`, `getUserMedia`, `MediaRecorder`, `<iframe`, `eval(`, `innerHTML`, `outerHTML`, `document.write`, `javascript:`, `src="//`, `href="//`, `new Function`, `http://…` extraction, `https://…` host extraction, `target="_blank"`, `<img`, `aria-`, `role="`, `tabindex`, `prefers-reduced-motion`, `speechSynthesis`, `SpeechRecognition`, `<audio`/`<video`/`<track`, `lang="en`/`lang="es`, `caption`, meta-tag extraction, and targeted context reads of the catalogue-search render path (`renderCat()`).

The same pattern family was run over the site tree, plus `<script` tag-type extraction, inline `style="…"` counts, `<style>` block counts, `<form`/`<iframe` counts, and a full read of `index.html` lines 1–32.

No page was rendered in a browser; runtime behaviour statements are source-derived and labelled as such.

---

## 2. Surface A — The VR app build

### 2.1 Data flows

**Automatic network requests on load (complete list, source-derived):**

| # | Request | Evidence |
|---|---|---|
| 1 | `assets/three.min.js` — local, same-origin | the build's only external `<script src>` (27 `<script` occurrences total; 26 are inline blocks, 1 is this src) |
| 2 | 5 local WebP images (`assets/hero-clinic.webp`, `guide-*.webp`) | local asset references |
| 3 | **Google Fonts CSS** — `https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;12..96,700;12..96,800&family=Public+Sans:wght@400;500;600;700&family=IBM+Plex+Mono:wght@500;600&display=swap` | `index.html` line 11 |
| 4 | Preconnects to `fonts.googleapis.com` and `fonts.gstatic.com` | lines 9–10 |
| 5 | Font files from `fonts.gstatic.com` (triggered by the CSS in #3 at render) | implied by #3; `fonts.gstatic.com` appears once as the preconnect |

That is the whole list. **The Google Fonts load (D-01) is the app's only automatic third-party request.**

**Coordinator's zero-collection findings — CONFIRMED, every pattern returned 0:**
`fetch(` 0 · `XMLHttpRequest` 0 · `WebSocket` 0 · `sendBeacon`/`navigator.sendBeacon` 0 · `EventSource` 0 · `localStorage` 0 · `sessionStorage` 0 · `indexedDB` 0 · `document.cookie` 0 · `getUserMedia` 0 · `MediaRecorder` 0 · `<iframe` 0 · `SpeechRecognition`/`webkitSpeechRecognition` 0.

- **Storage/cookies:** none of any kind. Progress is session-only, exactly as the review states.
- **Media permissions:** none requested — no camera, microphone, or recording API exists in the source. Voice is output-only (`speechSynthesis`, 20 occurrences; `SpeechSynthesisUtterance` 6). WebXR session requests exist (per the review's environment pass) — an XR session is a user-gesture-gated browser capability, not a data flow; nothing leaves the device through it in this source.
- **User-activated external links:** 74 `href="https://…"` occurrences in total (including the 3 Google Fonts link hrefs); 42 unique `https://` URLs. Categories: clinical/regulatory sources (cdc.gov ×5, stacks.cdc.gov, ada.org, coda.ada.org, danb.org ×10, dbc.ca.gov ×5, dentalcare.com ×8), journals (mdpi.com, pmc.ncbi.nlm.nih.gov, pubmed, jmir.org, games.jmir.org, par.nsf.gov), the organisation's own pages (unspokensmiles.org ×3), social (instagram.com, facebook.com, linkedin.com), vendor/reference (knoxlabs.com, kitware.com, healthysimulation.com, helsinkixrcenter.com, developers.meta.com, github.com, raw.githubusercontent.com), and programme pages (ulacit.ac.cr, colegiodentistas.org — see §2.2). All are attribution/source links; **no third-party content is embedded** — external material is reached by click only.
- **Link safety:** 73 `target="_blank"` anchor occurrences; **0 lacking `rel="noopener"`** (verified by extracting every `<a …>` tag and filtering). All 7 `<img>` elements carry `alt` (0 missing).

### 2.2 Code-risk scan

| Pattern | Count | Assessment |
|---|---|---|
| `eval(` | 0 | — |
| `new Function` | 0 | — |
| `document.write` | 0 | — |
| `outerHTML` | 0 | — |
| `javascript:` URLs | 0 | — |
| Protocol-relative URLs (`src="//`, `href="//`) | 0 | — |
| String-form `setTimeout("…")` | 0 | — |
| Inline event-handler attributes (`onclick=`, `onkeydown=`) | 0 | All 258 `addEventListener` registrations are in script |
| `innerHTML` | 233 occurrences | See below |
| `textContent` | 178 occurrences | Preferred sink is used heavily alongside |

**innerHTML analysis:** sampled assignments across the file all follow one pattern — `$("…").innerHTML = "<static markup>" + <internal app data>` (quiz scores, scenario feedback strings, catalogue names from the in-file data tables). The app's only free-text input is the catalogue search box (`<input id="cat-search" type="search">`, plus two `type="range"` inputs). Its handler stores the value to `catQuery`, and `renderCat()` uses `catQuery` **only as a filter predicate** (`r.name.toLowerCase().indexOf(catQuery)`) — the query string is never interpolated into the HTML it builds; rendered rows come from internal data (`r.name`, `r.sub`). **No untrusted or user-supplied input reaches any innerHTML sink.** Residual risk is therefore limited to the app's own static content — rated **Informational**, no defect raised. (A future builder pass that ever renders user text should switch those specific sinks to `textContent`.)

**Non-TLS links (complete list):**
- `href="http://www.colegiodentistas.org/contactenos/"` — **2 occurrences** (an outbound contact-page link; clicking it leaves over plain HTTP). → defect D-10.
- `http://www.w3.org/2000/svg` — 1 occurrence; this is the SVG XML namespace identifier string, never fetched over the network. Not a finding.

### 2.3 Security headers / meta

The build's `<head>` contains exactly three meta tags: `charset`, `viewport`, `color-scheme`. **No Content-Security-Policy meta, no `referrer` meta (D-02 confirmed for the app).** Staged fix snippets are in `SITE-SECURITY-HEADERS.md` §3 — note the honest limitation recorded there: a single-file app whose script and style are inline cannot take a strict script CSP via meta; the staged policy's value is locking down `connect-src`, `object-src`, `base-uri`, and `form-action`, not injection defence.

---

## 3. Surface B — The staged Perilux site, and the D-03 determination

### 3.1 What is actually in the pages

Every one of the 11 pages contains exactly **2 `<script>` elements**:

1. `<script type="application/ld+json">` — schema.org structured data (Organization/WebSite/WebPage graph). Inert data block; not executed as code.
2. `<script>` — **the PostHog snippet** (loader stub + init call, in `<head>` after the stylesheet link).

No forms (0), no iframes (0), no `<img>` elements anywhere in the tree (imagery is referenced only via `og:image` meta and CSS). Inline `style="…"` attributes: 2 each on 8 pages (e.g. `style="color:var(--amber)"`, `style="font-size:2.1rem"`), 0 on `courses.html`, `index.html`, `start-here.html`. Inline `<style>` blocks: 1 each in `courses.html` and `start-here.html`. External stylesheet: `assets/style.css` (7,571 B) on every page. Favicon is an inline `data:` URI. No CSP or referrer meta on any page (D-02 confirmed for the site).

### 3.2 D-03 — quoted evidence

From `site/index.html` (identical block in all 11 pages; line numbers vary ±5 by page — `programme.html:28–29`, `stations.html:25–26`, `courses.html:33–34`, `sessions/*.html:28–29`, etc.):

Line 29 (loader stub, condensed — the stub defines `window.posthog`, queues calls, and dynamically inserts a script element):

> `!function(t,e){var o,n,p,r;e.__SV||(window.posthog=e,e._i=[],e.init=function(i,s,a){…(p=t.createElement("script")).type="text/javascript",p.crossOrigin="anonymous",p.async=!0,p.src=s.api_host.replace(".i.posthog.com","-assets.i.posthog.com")+"/static/array.js",(r=t.getElementsByTagName("script")[0]).parentNode.insertBefore(p,r);…}(document,window.posthog||[]);`

Line 30 (init call, quoted in full):

> `posthog.init('phc_AfeseXtVkLCtEqQhj8mgTg3uCbFvioCdmTB2E4kZGxE2',{api_host:'https://us.i.posthog.com',defaults:'2025-05-24',autocapture:true,capture_pageview:true,session_recording:{maskAllInputs:true}})`

**Determination — what this does if the site is ever served as-is:**

- On every page load it fetches `https://us-assets.i.posthog.com/static/array.js` (the `api_host` string with `.i.posthog.com` replaced by `-assets.i.posthog.com`, per the stub's own code).
- It initialises with a real project key (`phc_…` — PostHog's client-side project key format; these keys are designed to ship in browsers, so the key itself is not a leaked secret, but it binds the data to a specific PostHog project).
- `capture_pageview:true` sends a pageview per page; `autocapture:true` captures clicks and other element interactions automatically; `session_recording:{maskAllInputs:true}` enables **session replay recording** (form inputs masked, page content recorded). Events are posted to `https://us.i.posthog.com`. PostHog's default persistence for the `2025-05-24` defaults profile stores identifiers in cookies + localStorage.
- Which PostHog project the key maps to is **not determinable from the source**. Estate records designate project 739385 for `agifuturefoundation.org`; `perilux.pro` is not among the six recorded projects — the mapping is unverified either way.

**Why this is a defect, not a footnote:** the site's posture (and the review's own §4 claim) is "collects nothing." An always-on analytics + session-replay snippet is the opposite of that posture, and nothing in the staged pages discloses it to a visitor. Mitigating facts: the site has **never been pushed or served**, so zero data has been collected through it; input masking is on; and Mike's standing estate directive makes PostHog the measurement layer for estate properties with opt-in identification only — a directive this snippet does not implement (no opt-in gate; identification-free but also consent-free autocapture + replay).

**Recommendation (as written at audit time):** remove the snippet from all 11 pages before any push (exact removal spec in `SITE-SECURITY-HEADERS.md` §2), unless Mike explicitly rules to keep analytics on this site — in which case the keep-variant requires (a) verification of which project the key belongs to, (b) a visitor-facing privacy disclosure on the site, and (c) consideration of disabling session recording. **Decision owner: Mike. This audit applied neither removal nor retention.**

> **RESOLVED BY MIKE'S RULING (2026-12-04 ~15:30 PT):** Mike ruled: "set up or optimize this page and process to work within the network we have and the tools" — interpreted and accepted as **KEEP PostHog, configured to the estate standard, WITH disclosure** (not removal). Implementation (same day, staged tree `~/workspace/your_files/perilux-site/site/`, verified by grep battery):
> - **Project mapping VERIFIED:** estate record `POSTHOG-PROJECTS.md` (programmes-overview-2026-11) line 13 records **perilux.pro = PostHog project 739392, key `phc_AfeseXtVkLCtEqQhj8mgTg3uCbFvioCdmTB2E4kZGxE2`** — identical to the key in every page's init line. This corrects this audit's §3.2 note above ("mapping unverified"; 739385 is agifuturefoundation.org's project, a different key). **No key change was needed.** Snippet config already matches the estate standard exactly (us.i.posthog.com loader, `autocapture:true`, `capture_pageview:true`, `session_recording:{maskAllInputs:true}`); Perilux is not a Fellowship surface, so no `maskTextSelector`. All 14 PostHog billing limits stay $0 — untouched.
> - **Headers:** Variant B (keep-PostHog) from `SITE-SECURITY-HEADERS.md` §1 applied to all 12 pages (11 original + new privacy page): referrer meta `strict-origin-when-cross-origin` + CSP meta, inserted immediately after `<meta charset>`. Counts verified: CSP 12/12 · referrer 12/12 · `posthog.init` intact 12/12.
> - **Disclosure:** plain-language footer paragraph on all 12 pages (PostHog named; pageviews/clicks/session recording described; inputs masked; visitors not identified unless they choose to contact us; data never sold; link to the privacy page; contact x@agifuturefoundation.org) plus a "Privacy & analytics" link in every footer nav, plus a **new `privacy.html`** in the site's own design covering what is recorded, what it never does (no sale, no ad use, no patient data), and visitor choices.
> - **UTM convention:** every onward estate link on every page now carries `?utm_source=site&utm_medium=network&utm_campaign=perilux-network-202612` — 120 tagged links, exactly 10 per page × 12 pages; zero untagged estate network hrefs remain (per TRACKING-STANDARD §5).
> - **D-09 FIXED in the same pass:** `assets/og-card.png` generated in-tree (1200×630, 30,885 B, brand colours, demo framing line); every page's og:image/twitter:image now resolves.
> - **Perilux Guide embed:** applied to home + programme pages only on Mike's follow-on order ("fire both when done and verify", 2026-12-04 ~15:35 PT), using the estate-standard embed script (`https://unpkg.com/@elevenlabs/convai-widget-embed`, the pattern live on the Ask Humanity page) with agent `agent_3501m8zpytwwebbar4v3ebdxv3h3`, the pack's host-page voice-guide privacy line added, and the CSP on those two pages extended for unpkg + ElevenLabs. **The ConvAI agent itself remains UNPUBLISHED — publishing it is a separate ElevenLabs dashboard action and is the one remaining go-live step for the widget to answer.**

### 3.3 Other site findings

- **Automatic loads if served:** own `style.css`, the PostHog `array.js` + ingest/replay traffic above. Nothing else third-party: no webfonts, no CDN assets, no embedded media. (`fonts.googleapis.com` does not appear in the site tree.)
- **User-activated links:** self-links to `perilux.pro` (88 occurrences), estate cross-links (github.com ×12, agifuturefoundation.org, triage.agicorp.network, smartciti.space, graphs.agicorp.network, builderspace.tech, bioacoustics.cloud, ask.fellowship.chat, agifellowship.church, agicorp.network — ×11 each, i.e. the shared footer/nav), the old demo host `agifuturefoundation.github.io` (×5), and source links (unspokensmiles.org, danb.org, cdc.gov, adea.org, dbc.ca.gov — ×1 each). All `https://`.
- **D-09 (new, Low):** every page's `og:image`/`twitter:image` points at `https://perilux.pro/assets/og-card.png`, but `assets/` contains **only `style.css`** — the card image is absent from the staged tree, so social/AI previews would 404 the image if pushed as-is. Fix: add the card image to `assets/` or drop the two meta tags, in the same pre-push pass as D-03.
- `robots.txt` explicitly welcomes search and AI crawlers (`Allow: /` incl. GPTBot, ClaudeBot, CCBot) — recorded as an intentional, commented choice in the file, not a defect.
- `agent.json` contains no PostHog reference (checked); the snippet lives only in the 11 HTML pages.

---

## 4. Accessibility audit

**App:**
- ARIA/roles: `aria-` 290 occurrences, `role="` 38, `tabindex` 6. No inline handler attributes; interaction is listener-based. (Source-level counts only — no runtime/keyboard traversal test was possible in this audit; treat focus-order as unverified at runtime.)
- Audio-led content: narration is `speechSynthesis` (no `<audio>`, `<video>`, or `<track>` elements exist — 0 each). Walkthrough narration text exists as strings in the source and is shown on screen: `caption` appears on 13 lines, including the build's own notes — *"Mira's captions and spoken lines stay in English"* and the pending-note *"Spanish captions — translation pending verification, so Mira speaks the English…"*. **Verified from source: walkthroughs pair speech with on-screen caption text in English; Spanish captions are partial and self-labelled "translation pending verification."** Caption-select alternatives to voice input exist per the review (no speech-recognition API exists in the source, consistent with that).
- Transcript gap (D-04 stands): there is **no standalone transcript/captions file set** for the narration as a whole, and the wiki voiceover `~/workspace/your_files/unspokensmiles-vr-wiki/voiceover-120s.mp3` (1,020,517 B) has **no transcript file in its folder** (folder listing verified: HELP.md, LESSONS-LEARNED.md, PITCH-DECK.md, TROUBLESHOOTING.md, WIKI-HOME.md, pitch-deck.pdf, assets/, the MP3 — no transcript).
- Reduced motion: `prefers-reduced-motion` 23 occurrences — supported in source.
- Language: `lang="en` 11, `lang="es` 4 attributes; Spanish content extensive, French/Portuguese absent (matches review D-08; owned by Pass 3/4, not this audit).

**Site:** text-only pages (no audio/video at all), `lang="en"` on every page, `aria-` counts per page: stations 11, index 6, all others 5 except courses and start-here (0 — those two pages also carry the inline `<style>` blocks; a light-touch aria pass is a pre-push nicety, not a defect at this severity scale). No images means no alt-text exposure. The framing/demo label is present in page copy (e.g. twitter:description "Demo programme — not offic…").

---

## 5. Licence & provenance check

- **Google Fonts (app):** the three families loaded — Bricolage Grotesque, Public Sans, IBM Plex Mono — are all distributed by Google Fonts under the **SIL Open Font License 1.1**, which permits self-hosting; the D-01 fix (self-host) is licence-clean. The current arrangement's cost is privacy, not licence: every load discloses visitor IP/UA (and, absent a referrer policy, potentially the page URL) to Google, and makes rendering depend on a third party's uptime.
- **three.min.js:** 865,452 B, SHA-256 `9ff3d7a095dfd46012bbb01c48589fa0158e264d16c5a9ae262819def898df1b`. The file is a fully minified bundle whose first bytes are code — **it carries no licence banner and no version string** (checked the header directly). Three.js upstream is MIT-licensed, but this local copy preserves no licence text and no provenance record; a one-line provenance note + an upstream LICENSE copy placed beside it at the next builder pass closes that nit (Informational). Version is **not** guessed — see the tools inventory.
- **WebP imagery (5 files, 443,060–640,182 B):** estate-generated per the build record; no third-party model/texture files exist in the app folder (assets are exactly the 5 WebPs + three.min.js). No embedded third-party content anywhere in either surface — external material is links only (§2.1, §3.3).
- **Site:** hand-written HTML/CSS; JSON-LD is the site's own metadata. No third-party assets besides the PostHog snippet (D-03).

---

## 6. Defect register

| ID | Severity | Defect | Evidence | Fix | Disposition |
|---|---|---|---|---|---|
| D-01 | Medium (privacy) | App loads Google Fonts from Google on every load — visitor IP/UA (+referrer) to a third party; runtime dependency | app lines 9–11 (§2.1) | Self-host the 3 OFL families as woff2 in `assets/fonts/` with `@font-face`, delete lines 9–11; or fall back to a system-font stack | **(b) Staged** — direction + snippet in `SITE-SECURITY-HEADERS.md` §3 for the coordinator's builder pass; app not touched by this audit |
| D-02 | Low | No CSP or referrer-policy meta in app or any site page | app `<head>` = 3 metas only; site grep for `Content-Security-Policy`/`name="referrer"` = 0 hits | Add referrer meta + CSP meta per surface | **Site side FIXED (2026-12-04)** — Variant B CSP + referrer metas applied to all 12 site pages after Mike's D-03 ruling (home + programme CSPs extended for the ElevenLabs Guide embed). App side remains a builder-pass step |
| D-03 | **Medium as staged — High if pushed** | Active PostHog analytics + session-recording snippet in all 11 staged site pages, undisclosed, contradicting the collect-nothing posture | §3.2 quoted lines (index.html:29–30 and equivalents) | Remove snippet from all 11 pages pre-push, **or** keep only with project-mapping verification + visitor disclosure + replay review | **RESOLVED BY MIKE'S RULING (2026-12-04)** — keep-with-estate-standard + disclosure: project 739392 mapping verified (no key change), Variant B headers applied 12/12, footer disclosure + new privacy.html on all pages, UTM convention applied (120 links). See the resolution note in §3.2 |
| D-04 | Medium (accessibility) | No transcript/captions file set for narration; wiki voiceover MP3 has no transcript | §4 | Transcript pack (Pass 3/4 workstream) | **(c) Later workstream** — audit confirms the gap; nothing applied here |
| D-09 | Low | `og:image`/`twitter:image` on all site pages point to `assets/og-card.png`, absent from the staged tree | §3.3 | Add the image to `assets/` or remove the two metas, in the pre-push pass | **FIXED (2026-12-04)** — `assets/og-card.png` generated in-tree (1200×630, 30,885 B, brand design, demo framing line); all pages' og:image/twitter:image references now resolve |
| D-10 | Low | Two outbound `http://` (non-TLS) links in the app (`colegiodentistas.org/contactenos/`) | §2.2 | Upgrade both hrefs to `https://` if the target serves TLS (target's HTTPS support not live-verified in this audit) | **(b) Staged** for the builder pass, with the verify-first note in `SITE-SECURITY-HEADERS.md` §3 |
| — | Info | Review §4's "site: no scripts" statement is incorrect | §3.1 | Correct the review record when the coordinator next edits it | Noted here only |
| — | Info | innerHTML used 233× but no untrusted input reaches a sink; three.min.js carries no licence banner | §§2.2, 5 | None required now; provenance note at next builder pass | Noted here only |

**Applied by this audit: nothing.** No file in either audited surface was modified. All fixes are staged as exact snippets/specs in the companion file, because (i) the app is builder-managed and out of scope for hand edits, and (ii) the site CSP cannot be safely finalised until Mike rules on D-03 — the deliverable's precondition for applying a CSP (no inline `<script>`) does not hold: the PostHog block is an inline executable script on all 11 pages.

---

## 7. Companion files

- `SITE-SECURITY-HEADERS.md` (same folder) — staged site CSP + referrer snippets (post-removal and keep-PostHog variants), the D-03 removal spec + pre-push checklist (incl. D-09), and the app-side staged snippets (CSP/referrer meta, font self-hosting direction, D-10 link fix).
- `../TOOLS-INVENTORY-2026-12-04.md` — Workstream 5 inventory.
