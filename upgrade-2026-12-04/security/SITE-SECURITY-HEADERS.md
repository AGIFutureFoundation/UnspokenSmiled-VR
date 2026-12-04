# Staged Security Headers & Fix Snippets — Perilux Site + VR App

**Date:** 2026-12-04 · **Status update (2026-12-04, after Mike's D-03 ruling): SITE SIDE APPLIED.** Mike ruled to keep PostHog configured to the estate standard with disclosure ("set up or optimize this page and process to work within the network we have and the tools", ~15:30 PT; follow-on "fire both when done and verify", ~15:35 PT). **Variant B (§1) was applied to all 12 site pages** (11 original + the new `privacy.html`): CSP meta count 12/12, referrer meta count 12/12, `posthog.init` intact 12/12 — verified by grep battery. The home and programme pages carry an extended Variant B (script-src adds `https://unpkg.com`; connect-src adds `https://api.elevenlabs.io wss://api.elevenlabs.io https://unpkg.com`) to carry the Perilux Guide embed, which was applied to those two pages only in the same pass. The app-side snippets in §3 remain staged for the builder pass. The historical "staged only" text below is preserved as the record of the pre-ruling state.
Companion to `SECURITY-COMPLIANCE-AUDIT-2026-12-04.md` (same folder).

## Why staged, not applied

The task precondition for applying a CSP meta to the staged site was "pages contain no inline `<script>` and no inline event handlers." The second half holds (0 inline handlers), but the first does not: **all 11 pages carry an inline executable PostHog script** (audit §3.2, defect D-03). A restrictive CSP applied now would silently break that snippet — which would be a de-facto D-03 removal decision made by the audit instead of by Mike. So the snippets below are staged in two variants, keyed to Mike's D-03 ruling. The app snippets are staged for the coordinator's artifact builder pass (the app build is builder-managed; this audit does not touch it).

Verification of the un-applied state (grep, 2026-12-04, after staging): site pages containing `Content-Security-Policy` = **0/11**; site pages containing `name="referrer"` = **0/11**; site pages still containing the PostHog init = **11/11** (untouched, as intended). **App-build note:** this audit did not modify the app. The build's hash changed during the audit window — from `b0ca0b23…` (4,048,566 B, the version all audit evidence was collected against, verified at audit start) to `ef09abb70f728039e0d1ae177bd11008328d7682a88bf89564b0557b7a8366ba` (4,091,754 B, mtime 2026-12-04 22:58) — consistent with a parallel builder pass (Pass 1) landing mid-audit. The app snippets in §3 should be re-checked against the new build's head/line numbers when the builder pass applies them.

---

## 1. Site snippets (apply to all 11 HTML pages, inside `<head>`, immediately after the `<meta charset …>` line)

### Variant A — after PostHog removal (recommended; matches the collect-nothing posture)

```html
<meta name="referrer" content="strict-origin-when-cross-origin" />
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self'; base-uri 'self'; form-action 'none'" />
```

Policy notes:
- `style-src 'unsafe-inline'` is required: `courses.html` and `start-here.html` each contain an inline `<style>` block, and 8 pages use inline `style="…"` attributes (2 each). Removing `'unsafe-inline'` later requires moving those styles into `assets/style.css` first.
- No `script-src` is declared, so scripts fall back to `default-src 'none'` — after PostHog removal the only remaining `<script>` is the JSON-LD data block, which is not executable and is not blocked by CSP in current browsers.
- `frame-ancestors` is deliberately omitted: browsers ignore it in a `<meta>` CSP (it only works as an HTTP header), and GitHub Pages — the site's recorded hosting pattern — offers no custom-header mechanism. Clickjacking exposure for a static, formless, scriptless brochure site is minimal; noted for completeness.
- Outbound `https:` links are unaffected (CSP does not govern link navigation).

### Variant B — only if Mike rules to KEEP PostHog (requires the disclosure step in §2)

```html
<meta name="referrer" content="strict-origin-when-cross-origin" />
<meta http-equiv="Content-Security-Policy" content="default-src 'none'; script-src 'unsafe-inline' https://us-assets.i.posthog.com; connect-src https://us.i.posthog.com https://us-assets.i.posthog.com; style-src 'self' 'unsafe-inline'; img-src 'self' data:; font-src 'self'; base-uri 'self'; form-action 'none'" />
```

Note the cost plainly: `script-src 'unsafe-inline'` removes most of the CSP's script-injection value. Variant B is a compatibility floor, not a hardening win.

---

## 2. D-03 removal spec + pre-push checklist (site)

**Removal (per page, all 11):** delete the entire second `<script> … </script>` block in `<head>` — the block whose content begins `!function(t,e){var o,n,p,r;e.__SV||(window.posthog=e,…` and ends with the `posthog.init('phc_AfeseXtVkLCtEqQhj8mgTg3uCbFvioCdmTB2E4kZGxE2',…)` line + closing `</script>`. Locations: `index.html` lines 29–31ish (loader line 29, init line 30); `programme.html` 28–29; `stations.html` 25–26; `resources.html` 25–26; `offer.html` 25–26; `vr-training.html` 28–29; `courses.html` 33–34; `start-here.html` 30–31; `sessions/chairside-assisting.html` 28–29; `sessions/prevention-school-screening.html` 28–29; `sessions/sterilization-operatory-setup.html` 28–29 (line numbers = the loader/init lines; delete the enclosing script element).
**Post-removal verification:** `grep -ri posthog site/ --include='*.html'` must return 0; `grep -c '<script' ` per page must return 1 (JSON-LD only). Then apply Variant A (§1) to all 11 pages and re-grep: CSP meta count = 11, referrer meta count = 11.

**If kept instead:** (1) verify which PostHog project key `phc_AfeseXtVkLCtEqQhj8mgTg3uCbFvioCdmTB2E4kZGxE2` belongs to; (2) add a visitor-facing privacy line disclosing analytics + session recording; (3) decide on session recording specifically (`session_recording:{maskAllInputs:true}` is on); (4) apply Variant B.

> **Keep-path executed (2026-12-04):** (1) **Project mapping verified** — `POSTHOG-PROJECTS.md` line 13 records perilux.pro = **project 739392** with exactly this key. This corrects the earlier note in this file suggesting the key might belong to 739385: 739385 is agifuturefoundation.org's project and carries a different key (`phc_mJszPUniqbxbzaiQYNUCaMhswPX2Y5V3jBfuN67PyZsy`). No key change was needed. (2) Disclosure added: footer analytics paragraph + "Privacy & analytics" footer link on all 12 pages, plus a new `privacy.html`. (3) Session recording kept ON with `maskAllInputs:true`, per the estate standard, and disclosed in plain language. (4) Variant B applied 12/12 (extended on home + programme for the Guide embed).

**Pre-push checklist (either way):** ☑ D-03 resolved per above (Mike's ruling, 2026-12-04 — keep-with-estate-standard + disclosure) · ☑ CSP + referrer metas applied (count 12/12 incl. the new privacy page) · ☑ D-09: `assets/og-card.png` added to the tree (1200×630, 30,885 B, generated 2026-12-04) · ☐ push itself — authorised by Mike's "fire both when done and verify" (2026-12-04 ~15:35 PT), but **BLOCKED on divergence found during the push checks (2026-12-04): the live perilux-pro repo head `be8709b3…` (2026-11-23, Sentry loader + partners band + later copy) is ahead of this staged tree; a direct push would revert live content, and Variant B as written would break the remote pages' Sentry loader (script-src lacks `https://js.sentry-cdn.com`, connect-src lacks the Sentry ingest hosts). Next step: merge the D-03 changes onto the current remote files with a Sentry-extended CSP variant, then push + live-verify.**

---

## 3. App-side staged snippets (for the coordinator's artifact builder pass — do NOT hand-edit the build)

### 3.1 Head metas (insert in `<head>`; apply together with §3.2 so `font-src`/`style-src` hold)

```html
<meta name="referrer" content="strict-origin-when-cross-origin" />
<meta http-equiv="Content-Security-Policy" content="default-src 'self'; script-src 'self' 'unsafe-inline'; style-src 'self' 'unsafe-inline'; img-src 'self' data: blob:; media-src 'self' data: blob:; font-src 'self' data:; connect-src 'self'; object-src 'none'; base-uri 'self'; form-action 'none'" />
```

Honest limitation: the app is a single-file build whose script and style are inline, so `'unsafe-inline'` is unavoidable for script/style and the meta CSP cannot provide injection defence. Its real value here: `connect-src 'self'` + `object-src 'none'` + `base-uri 'self'` + `form-action 'none'` hard-close exfiltration/plugin surfaces, and the referrer meta stops full-URL referrer leakage on the 70+ outbound source links. If Google Fonts has not yet been removed when this is applied, add `https://fonts.googleapis.com` to `style-src` and `https://fonts.gstatic.com` to `font-src` as a transitional exception, and remove both once §3.2 lands.

### 3.2 D-01 fix direction — self-host the fonts

1. Download woff2 files for the three families at the weights the current CSS request uses — Bricolage Grotesque 500/700/800, Public Sans 400/500/600/700, IBM Plex Mono 500/600 — from Google Fonts. All three are SIL Open Font License 1.1; self-hosting is licence-permitted. Keep the OFL licence text beside the files.
2. Place them under `assets/fonts/` in the artifact's asset set.
3. Add `@font-face` rules (family, weight, `src: url('assets/fonts/…') format('woff2')`, `font-display: swap`) to the build's existing `<style>` block.
4. Delete the three Google Fonts lines (current build lines 9–11: two `preconnect` links + the `css2` stylesheet link).
5. Verify post-build: `grep -c 'fonts.g' index.html` = 0, and no new network patterns (`fetch(`, etc. still 0).

Fallback if self-hosting proves awkward in the artifact pipeline: a system-font stack (`font-family: system-ui, …` for Public Sans roles; `ui-monospace, …` for Plex Mono roles) — zero downloads, small visual change. Builder's call within the pass; either closes D-01.

### 3.3 D-10 fix — non-TLS outbound links

Replace both occurrences of `href="http://www.colegiodentistas.org/contactenos/"` with the `https://` form **after** confirming the target serves the page over TLS (not live-verified during this audit — no browser check was run). If the host has no TLS, leave the link and note it, rather than pointing at a dead URL.
