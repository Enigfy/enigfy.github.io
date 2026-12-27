# Enigfy.com

Static website for Enigfy, a Tech Lab — playing where people meet technology. This folder (`~/Projects/enigfy.com/`) is the Git repo `Enigfy/enigfy.github.io`, published by GitHub Pages at the custom domain www.enigfy.com.

Archetype: **Static website**. Platform-wide rules live in `~/Projects/_platform/CLAUDE.md`; where this file and that one disagree, the platform file wins and this file is the bug.

## Structure

- `index.html` — Home page: what Enigfy is, then the list of apps (name, status, one line, devices), each row linking to the app's page.
- `montecarlo.html` — the Monte Carlo app: one short statement (name of the app, its two games, links to the game pages, its privacy policy and the terms). No features, modes, purchases or prices (owner's rule, 10 Dec 2026: the site describes the games, it is not a marketing site for the app).
- `marienbad.html`, `mentiroso.html` — the two games of Monte Carlo: tagline, short intro, "The Game Rules", "History". `marienbad.html` is the model for the structure and voice of game pages.
- `moebius.html` — placeholder for Moebius, a separate Enigfy app in preparation.
- `voynich.html` — the Voynich app (iPad and iPhone, reads the Voynich Manuscript in Yale's scans), on the App Store: launch text, App Store button, the Yale and ZL transcription credit lines, links to its privacy policy and the terms. Launch text: `~/Projects/voynich/docs/Voynich-App-Store-Text.md`.
- `midway.html` — the Midway app (iPhone and iPad, a museum of historical ciphers you can use): teaser only until launch, links to its privacy policy and the terms. Launch text: `~/Projects/midway/docs/prompts/2026-12-18-website-midway-page-code.md`.
- `contact.html` — Contact page
- `privacy.html` — General privacy notice
- `privacy-montecarlo.html`, `privacy-moebius.html`, `privacy-voynich.html`, `privacy-midway.html` — Per-app privacy policies (Moebius is a placeholder). App Store records and in-app Help screens are likely to link to these URLs, so don't rename or move them without checking those first.
- `terms.html` — Terms of Use
- `assets/css/style.css` — The only stylesheet
- `assets/fonts/` — Cormorant Garamond and DM Sans (`.woff2`, Latin and Latin Extended) with their SIL Open Font Licenses. The fonts are served from the site; nothing is loaded from Google Fonts.
- `favicon.*`, `apple-touch-icon.png`, `web-app-manifest-*.png`, `site.webmanifest` — Icons and web-app manifest
- `CNAME` — Custom domain (`www.enigfy.com`). Do not edit or delete; GitHub Pages drops the domain without it.

## Page anatomy

There is no templating and no build step. Every page is a standalone HTML file that repeats the same `<head>` icon links, header, `<nav>` and `<footer>`, so a change to any of these must be made in **every** `.html` file.

- **Nav order:** Home · Monte Carlo · Marienbad · Mentiroso · Moebius · Voynich · Midway (Voynich added 14 Dec 2026, Midway 18 Dec 2026, same on every page; the links sit centred on one line at desktop width and wrap to two lines on a phone). The current page's link carries `class="active"`.
- **Footer:** `© 2026 Enigfy`, then Contact · Terms · Privacy.
- **Body:** page title in `h1.page-title`, subtitle in `p.page-meta`, content inside `div.prose`.
- **Eyebrow:** app and game pages carry a `p.eyebrow` line above the title that says what the page is: `App · devices · status` on app pages (status is `On the App Store`, `In preparation` or `No longer on the App Store`), `Game · Part of Monte Carlo` on game pages. An app in preparation, or one that has left the App Store, shows the same status in its row on the Home page. A released app shows the "View on the App Store" button there instead (`li.app-card.has-button` with `a.button`), the same button as on its app page; change both pages together when an app is released.
- **Helper classes inside `.prose`:** `p.lead` (the opening paragraph), `p.credit` (source and credit lines), `p.action` with `a.button` (the App Store link), `p.page-links` (privacy and terms links at the end of an app page), `div.board` (the Marienbad starting position drawn as dots).
- **Look:** sober and understated, dark, one serif and one sans, hairline rules, no pictures or decoration; gold only for text links and the App Store button (its text matches the size of the "In preparation" status), red only for the dot of the wordmark. Leica's website is the reference when in doubt (owner, 24 Dec 2026).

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

## Current state (27 December 2026)

Update this section with every change that alters it (platform CLAUDE.md, rule 3).

- **Aligned with Monte Carlo 2.0 (10 Dec 2026)**, per the "Website Alignment Spec 2.0". Monte Carlo 2.0 is iPhone only, has two games (Marienbad and Mentiroso), plays with a friend through Game Center, has no Enigfy server, and sells two one-time in-app purchases. The site must not mention chess, any future game, or the retired 1.x words (Casino, Versus, Pro, cheat pack, Alex/Bob, QR or invite codes, browser play).
- **Former placeholder app removed (10 Dec 2026):** its app page, its privacy page and its nav item were deleted; Moebius took its place in the privacy hub. Deleted URLs return 404; no redirects.
- **Design refresh (24 Dec 2026):** new stylesheet (larger type, better contrast, centred nav between hairlines, eyebrow lines, quiet App Store button), self-hosted fonts, and a Home page that lists the four apps with their status. Voynich, Midway and Moebius are marked "In preparation". No policy or Terms text was changed.
- **Home** says what Enigfy is and lists Monte Carlo (with its two games), Voynich, Midway and Moebius. **Monte Carlo** page is a short statement, without an App Store link since 27 Dec 2026.
- **Home intro (25 Dec 2026):** the motto "Mistakes improve with repetition" is the headline, with no subtitle under it (owner's choice; it replaced "Playing where people meet technology"). The text below it is the owner's: accepted knowledge put to the test, with one line each for Monte Carlo (naming its two games), Voynich and Midway. Tone of the intro: witty, simple, tongue in cheek.
- **Monte Carlo off the App Store (27 Dec 2026):** the app was removed from sale, so both App Store buttons are gone and its status reads "No longer on the App Store" on the Home page and `montecarlo.html`. The privacy policy and the Terms stay at their addresses: the installed app still links to its policy.
- **Marienbad** keeps its rules and History; the 1.x feature sections (two computers, stars, Versus) were removed. **Mentiroso** has its rules (from `Mentiroso-Specification.md` §3) and a History section.
- **Voynich added (14 Dec 2026):** nav tab on every page, `voynich.html` (no App Store link yet; the app is not released), and `privacy-voynich.html`, effective 14 Dec 2026, from the app's own privacy statement (Data Not Collected; one connection, to Yale's image server). Listed on the privacy hub.
- **Voynich transcription credit (17 Dec 2026):** `voynich.html` credits the ZL transcription by René Zandbergen and Gabriel Landini, linked to voynich.nu, used with permission (Voynich decision D39). The privacy page is unchanged; the app makes no connection to voynich.nu.
- **Midway added (18 Dec 2026):** nav tab on every page, `midway.html` (no App Store link yet; the app is not released), and `privacy-midway.html`, effective 18 Dec 2026, checked against the app's code (Data Not Collected; no server and no connection; Photos add-only and picker; clipboard only on tap; ages 13+). Listed on the privacy hub.
- **Midway update (25 Dec 2026):** `midway.html` states no account, ads, tracking, connection or camera. `privacy-midway.html`, effective 25 Dec 2026, adds favorites and the Basic/Advanced view as stored on device, and drops the clipboard line (the paste button was removed from the app). The paragraph on 101 planned ciphers was removed the same day (owner's request); the page names no ciphers or count.
- **Voynich and Midway teasers (25 Dec 2026):** both pages and their Home rows are cut to one or two dry sentences: no features, image counts or age ratings before launch (owner's request). The Yale and ZL transcription credits stay on `voynich.html`. This supersedes the page text described in the Voynich and Midway entries above. The privacy pages are unchanged.
- **Voynich on the App Store (27 Dec 2026):** version 1.0 was released on 18 Dec 2026 as "Voynich by Enigfy" (id6846188082). `voynich.html` carries the launch text of 1.0, taken from its App Store description, and the App Store button is on that page and in the Home row. This supersedes the Voynich teaser above. `Voynich-App-Store-Text.md` now describes version 1.1 (three layouts, EVA; on hold): do not use that text, or the 1.1 privacy wording in `_platform/site-requests/voynich/`, before 1.1 is out.
- **Privacy:** hub lists Monte Carlo, Moebius, Voynich and Midway, and says the site sets no cookies and uses no analytics (true of the fonts too since 24 Dec 2026: they are served from the site). It does not mention the hosting provider or its logs (owner's decision, 10 Dec 2026; applied 27 Dec 2026). `privacy-montecarlo.html` is the 2.0 policy, effective 27 Dec 2026 (same URL as in App Store Connect); §13 says the app was on the App Store until that day. `privacy-moebius.html` is a placeholder.
- **Terms:** effective 10 Dec 2026; §1 defers to Apple's standard EULA where it applies; §5 generic in-app purchases; §12 names StoreKit and Game Center; §13 points to the per-app policies.
- The `.md` policy drafts were deleted from the repo.
