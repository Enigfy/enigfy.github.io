# Enigfy.com

Static website for Enigfy, a Tech Lab — playing where people meet technology. This folder (`~/Projects/enigfy.com/`) is the Git repo `Enigfy/enigfy.github.io`, published by GitHub Pages at the custom domain www.enigfy.com.

Archetype: **Static website**. Platform-wide rules live in `~/Projects/_platform/CLAUDE.md`; where this file and that one disagree, the platform file wins and this file is the bug.

## Structure

- `index.html` — Home page
- `montecarlo.html` — the Monte Carlo app: one short statement (name of the app, its two games, links to the game pages, its privacy policy and the terms). No features, modes, purchases or prices (owner's rule, 10 Dec 2026: the site describes the games, it is not a marketing site for the app).
- `marienbad.html`, `mentiroso.html` — the two games of Monte Carlo: tagline, short intro, "The Game Rules", "History". `marienbad.html` is the model for the structure and voice of game pages.
- `moebius.html` — placeholder for Moebius, a separate Enigfy app in preparation.
- `voynich.html` — the Voynich app (iPad and iPhone, reads the Voynich Manuscript in Yale's scans): one short statement, Yale's credit line, links to its privacy policy and the terms. Text from `~/Projects/voynich/docs/Voynich-App-Store-Text.md`.
- `midway.html` — the Midway app (iPhone and iPad, a museum of historical ciphers you can use): one short statement, links to its privacy policy and the terms. Text from `~/Projects/midway/docs/prompts/2026-12-18-website-midway-page-code.md`.
- `contact.html` — Contact page
- `privacy.html` — General privacy notice
- `privacy-montecarlo.html`, `privacy-moebius.html`, `privacy-voynich.html`, `privacy-midway.html` — Per-app privacy policies (Moebius is a placeholder). App Store records and in-app Help screens are likely to link to these URLs, so don't rename or move them without checking those first.
- `terms.html` — Terms of Use
- `assets/css/style.css` — The only stylesheet
- `favicon.*`, `apple-touch-icon.png`, `web-app-manifest-*.png`, `site.webmanifest` — Icons and web-app manifest
- `CNAME` — Custom domain (`www.enigfy.com`). Do not edit or delete; GitHub Pages drops the domain without it.

## Page anatomy

There is no templating and no build step. Every page is a standalone HTML file that repeats the same `<head>` icon links, header, `<nav>` and `<footer>`, so a change to any of these must be made in **every** `.html` file.

- **Nav order:** Home · Monte Carlo · Marienbad · Mentiroso · Moebius · Voynich · Midway (Voynich added 14 Dec 2026, Midway 18 Dec 2026, same on every page; with seven links Midway may wrap to a second line at desktop width, which is accepted). The current page's link carries `class="active"`.
- **Footer:** `© 2026 Enigfy`, then Contact · Terms · Privacy.
- **Body:** page title in `h1.page-title`, subtitle in `p.page-meta`, content inside `div.prose`.

## Naming conventions

- **Monte Carlo** (two words) — user-facing copy: page titles, nav labels, body text, app name in privacy/terms.
- **montecarlo** (one word, lowercase) — technical only: filenames, URLs, anchors, `href` attributes.
- The same pattern holds for the other games and apps: **Marienbad**/`marienbad`, **Mentiroso**/`mentiroso`, **Moebius**/`moebius`, **Voynich**/`voynich`, **Midway**/`midway`.
- On the site, the misère-Nim cat game is called **Marienbad** (renamed from Monte Carlo on 26 Nov 2026).

## Privacy policies

- The published `.html` page is authoritative: it is what Apple reviewers and users read. Edit the `.html`.
- There are no Markdown sources in the repo any more (the old `.md` drafts were deleted on 10 Dec 2026). Policy drafts live in the app's own docs, e.g. `~/Projects/montecarlo/docs/release/Privacy-Policy-2.0.md`.
- What a policy says about an app (data stored, servers, third parties) must come from that app's own specification, not from this repo or from memory. For Monte Carlo, that is `~/Projects/montecarlo/docs/` (release documents under `docs/release/`). For Voynich, `~/Projects/voynich/docs/Voynich-App-Store-Text.md` (privacy statement) and `Voynich-Specification.md`. For Midway, the app's own code (`~/Projects/midway/ios/`) and `~/Projects/midway/docs/`.
- When a policy changes materially, update its "Effective Date" line.

## Deployment

- Push to `main` to publish. There is no CI, no Jekyll config and no build. GitHub Pages usually has the change live within a couple of minutes.
- Remote: `https://github.com/Enigfy/enigfy.github.io.git`. Capital E is canonical.
- Commit messages: imperative mood, one logical change per commit, as in the existing history.

## Current state (18 December 2026)

Update this section with every change that alters it (platform CLAUDE.md, rule 3).

- **Aligned with Monte Carlo 2.0 (10 Dec 2026)**, per the "Website Alignment Spec 2.0". Monte Carlo 2.0 is iPhone only, has two games (Marienbad and Mentiroso), plays with a friend through Game Center, has no Enigfy server, and sells two one-time in-app purchases. The site must not mention chess, any future game, or the retired 1.x words (Casino, Versus, Pro, cheat pack, Alex/Bob, QR or invite codes, browser play).
- **Former placeholder app removed (10 Dec 2026):** its app page, its privacy page and its nav item were deleted; Moebius took its place in the privacy hub. Deleted URLs return 404; no redirects.
- **Home** names the app and its two games. **Monte Carlo** page is a short statement with a plain App Store link (id6763022479).
- **Marienbad** keeps its rules and History; the 1.x feature sections (two computers, stars, Versus) were removed. **Mentiroso** has its rules (from `Mentiroso-Specification.md` §3) and a History section.
- **Voynich added (14 Dec 2026):** nav tab on every page, `voynich.html` (no App Store link yet; the app is not released), and `privacy-voynich.html`, effective 14 Dec 2026, from the app's own privacy statement (Data Not Collected; one connection, to Yale's image server). Listed on the privacy hub.
- **Voynich transcription credit (17 Dec 2026):** `voynich.html` credits the ZL transcription by René Zandbergen and Gabriel Landini, linked to voynich.nu, used with permission (Voynich decision D39). The privacy page is unchanged; the app makes no connection to voynich.nu.
- **Midway added (18 Dec 2026):** nav tab on every page, `midway.html` (no App Store link yet; the app is not released), and `privacy-midway.html`, effective 18 Dec 2026, checked against the app's code (Data Not Collected; no server and no connection; Photos add-only and picker; clipboard only on tap; ages 13+). Listed on the privacy hub.
- **Privacy:** hub lists Monte Carlo, Moebius, Voynich and Midway, and says the site sets no cookies and uses no analytics (the stylesheet still loads Google Fonts). `privacy-montecarlo.html` is the 2.0 policy, effective 10 Dec 2026 (same URL as in App Store Connect). `privacy-moebius.html` is a placeholder.
- **Terms:** effective 10 Dec 2026; §1 defers to Apple's standard EULA where it applies; §5 generic in-app purchases; §12 names StoreKit and Game Center; §13 points to the per-app policies.
- The `.md` policy drafts were deleted from the repo.
