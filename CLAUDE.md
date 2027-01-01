# Enigfy.com

Static website for Enigfy, a Tech Lab — playing where people meet technology. This folder (`~/Projects/enigfy.com/`) is the Git repo `Enigfy/enigfy.github.io`, published by GitHub Pages at the custom domain www.enigfy.com.

Archetype: **Static website**. Platform-wide rules live in `~/Projects/_platform/CLAUDE.md`; where this file and that one disagree, the platform file wins and this file is the bug.

## Structure

- `index.html` — Home page: what Enigfy is, then the list of apps (name, status, one line, devices), each row linking to the app's page.
- `marienbad.html` — the Marienbad app (iPhone and iPad, on the App Store; misère Nim): tagline, short intro, "The app" with the App Store button, "The Game Rules", "History", links to its privacy policy and the terms.
- `museum.html` — the Museum app, in preparation (a pocket gallery of the great paintings, with a guide): one-sentence teaser until launch (not Midway, which is itself described as a museum of ciphers).
- `voynich.html` — the Voynich app (iPad and iPhone, reads the Voynich Manuscript in Yale's scans), on the App Store: launch text, App Store button, the Yale and ZL transcription credit lines, links to its privacy policy and the terms. Launch text: `~/Projects/voynich/docs/Voynich-App-Store-Text.md`.
- `enigfy-app.html` — "Enigfy, the app" (formerly Midway; iPhone and iPad, a museum of historical ciphers you can use): the app's icon beside the title (`assets/images/enigfy-app-icon.png`, owner's exception to "no pictures", 1 Jan 2027), the full launch text from `~/Projects/_platform/site-requests/midway/2027-01-01-rename-to-enigfy.md`, ending with "Coming soon to the App Store." (the App Store button replaces that line on release day: `2026-12-30-app-store-button.md`), then links to its privacy policy and the terms.
- `midway.html` — old address of the app's page: a small page that forwards to `enigfy-app.html` (meta refresh, canonical, plain link). Keep it.
- `contact.html` — Contact page
- `privacy.html` — General privacy notice
- `privacy-marienbad.html`, `privacy-enigfy-product.html`, `privacy-voynich.html` — Per-app privacy policies (Museum has none yet). `privacy-enigfy-product.html` is Midway's policy, under the app's new name, the Enigfy app (owner's exception to the naming rule, 1 Jan 2027); its translations are `privacy-enigfy-product-fr.html`, `-de.html` (with "du"), `-it.html` and `-es.html` (each with its `lang`, not listed on the hub). All five link to each other in a `p.page-links` line at the top of the prose, and a change to one means a change to all of them.
- `privacy-midway.html` — Midway's old policy address: a small page that forwards to `privacy-enigfy-product.html` (meta refresh, canonical, plain links). Keep it: App Store Connect and earlier builds link to it. App Store records and in-app Help screens are likely to link to these URLs, so don't rename or move them without checking those first.
- `privacy-montecarlo.html` — policy of the retired Monte Carlo app. No page links to it; it stays reachable because installed copies of the app link to it.
- `terms.html` — Terms of Use
- `assets/css/style.css` — The only stylesheet
- `assets/fonts/` — Cormorant Garamond and DM Sans (`.woff2`, Latin and Latin Extended) with their SIL Open Font Licenses. The fonts are served from the site; nothing is loaded from Google Fonts.
- `favicon.*`, `apple-touch-icon.png`, `web-app-manifest-*.png`, `site.webmanifest` — Icons and web-app manifest
- `CNAME` — Custom domain (`www.enigfy.com`). Do not edit or delete; GitHub Pages drops the domain without it.

## Page anatomy

There is no templating and no build step. Every page is a standalone HTML file that repeats the same `<head>` icon links, header, `<nav>` and `<footer>`, so a change to any of these must be made in **every** `.html` file.

- **Nav order:** Home · Marienbad · Enigfy, the app · Museum · Voynich (same on every page; the links sit centred on one line at desktop width). The current page's link carries `class="active"`. Every list of apps (Home intro, Home rows, privacy hub) follows the same order.
- **Footer:** `© 2026 Enigfy`, then Contact · Terms · Privacy.
- **Body:** page title in `h1.page-title`, subtitle in `p.page-meta`, content inside `div.prose`.
- **Eyebrow:** app pages carry a `p.eyebrow` line above the title that says what the page is: `App · devices · status` (status is `On the App Store` or `In preparation`). An app in preparation shows the same status in its row on the Home page. A released app shows the "View on the App Store" button there instead (`li.app-card.has-button` with `a.button`), the same button as on its app page; change both pages together when an app is released.
- **Helper classes inside `.prose`:** `p.lead` (the opening paragraph), `p.credit` (source and credit lines), `p.action` with `a.button` (the App Store link), `p.page-links` (privacy and terms links at the end of an app page), `div.board` (the Marienbad starting position drawn as dots).
- **Look:** sober and understated, dark, one serif and one sans, hairline rules, no pictures or decoration; gold only for text links and the App Store button (its text matches the size of the "In preparation" status), red only for the dot of the wordmark. Leica's website is the reference when in doubt (owner, 24 Dec 2026).

## Naming conventions

- Normal spelling in user-facing copy (page titles, nav labels, body text, app name in privacy/terms); one lowercase word in filenames, URLs, anchors and `href` attributes: **Marienbad**/`marienbad`, **Enigfy, the app**/`enigfy-app` (the app shares the company's name, so visible text always says "Enigfy, the app" or "the Enigfy app" for it; it was Midway until 1 Jan 2027), **Museum**/`museum`, **Voynich**/`voynich`.
- The misère-Nim cat game is called **Marienbad**.

## Privacy policies

- The published `.html` page is authoritative: it is what Apple reviewers and users read. Edit the `.html`.
- There are no Markdown sources in the repo any more (the old `.md` drafts were deleted on 10 Dec 2026). Policy drafts live in the app's own docs, e.g. `~/Projects/marienbad/docs/Privacy-Policy-2.0.md`.
- What a policy says about an app (data stored, servers, third parties) must come from that app's own specification, not from this repo or from memory. For Marienbad, that is `~/Projects/marienbad/docs/`. For Voynich, `~/Projects/voynich/docs/Voynich-App-Store-Text.md` (privacy statement) and `Voynich-Specification.md`. For Midway, the app's own code (`~/Projects/midway/ios/`) and `~/Projects/midway/docs/`.
- When a policy changes materially, update its "Effective Date" line.

## Deployment

- Push to `main` to publish. There is no CI, no Jekyll config and no build. GitHub Pages usually has the change live within a couple of minutes.
- Remote: `https://github.com/Enigfy/enigfy.github.io.git`. Capital E is canonical.
- Commit messages: imperative mood, one logical change per commit, as in the existing history.

## Current state (1 January 2027)

Update this section with every change that alters it (platform CLAUDE.md, rule 3).

- **Museum added, Moebius retired (27 Dec 2026):** `museum.html` has a nav item and a Home row, "In preparation". Its one sentence is the owner's own (28 Dec 2026), and the Home teaser and tagline are fitted from it. It has no privacy page until its policy is written and approved. `moebius.html` and `privacy-moebius.html` are deleted (they return 404, no redirects) and every mention is gone from the site. This supersedes the mentions of Moebius in the entries below.
- **Monte Carlo and Mentiroso retired (27 Dec 2026):** both are off the App Store and were removed from the site at the owner's request: `montecarlo.html` and `mentiroso.html` deleted (they return 404, no redirects), nav items, Home row and every mention gone. Do not mention them again. Only `privacy-montecarlo.html` still exists, unlinked.
- **Marienbad (27 Dec 2026):** an app of its own again, for iPhone and iPad. Version 2.0 was released on 29 Dec 2026 as "Marienbad by Enigfy" (id6761998025): App Store button on `marienbad.html` and in the Home row, and a section "The app" with the text the owner approved. Mention no other app in connection with it, and no price. The page keeps its rules and History. Its policy, `privacy-marienbad.html`, is effective 28 Dec 2026 (shorter time limits for games with a friend), from `~/Projects/marienbad/docs/Privacy-Policy-2.0.md`: unlike the other apps it has a small server (`play.enigfy.com`, at Cloudflare) for games with a friend.
- **Former placeholder app removed (10 Dec 2026):** its app page, its privacy page and its nav item were deleted; Moebius took its place in the privacy hub. Deleted URLs return 404; no redirects.
- **Design refresh (24 Dec 2026):** new stylesheet (larger type, better contrast, centred nav between hairlines, eyebrow lines, quiet App Store button), self-hosted fonts, and a Home page that lists the four apps with their status. Voynich, Midway and Moebius are marked "In preparation". No policy or Terms text was changed.
- **Home** says what Enigfy is and lists Marienbad, Midway, Museum and Voynich, in that order.
- **Home intro (25 Dec 2026):** the motto "Mistakes improve with repetition" is the headline, with no subtitle under it (owner's choice; it replaced "Playing where people meet technology"). The text below it is the owner's: accepted knowledge put to the test, with one line each for Marienbad, Midway, Museum and Voynich. Tone of the intro: witty, simple, tongue in cheek.
- **Voynich added (14 Dec 2026):** nav tab on every page, `voynich.html` (no App Store link yet; the app is not released), and `privacy-voynich.html`, effective 14 Dec 2026, from the app's own privacy statement (Data Not Collected; one connection, to Yale's image server). Listed on the privacy hub.
- **Voynich transcription credit (17 Dec 2026):** `voynich.html` credits the ZL transcription by René Zandbergen and Gabriel Landini, linked to voynich.nu, used with permission (Voynich decision D39). The privacy page is unchanged; the app makes no connection to voynich.nu.
- **Midway added (18 Dec 2026):** nav tab on every page, `midway.html` (no App Store link yet; the app is not released), and `privacy-midway.html`, effective 18 Dec 2026, checked against the app's code (Data Not Collected; no server and no connection; Photos add-only and picker; clipboard only on tap; ages 13+). Listed on the privacy hub.
- **Midway update (25 Dec 2026):** `midway.html` states no account, ads, tracking, connection or camera. `privacy-midway.html`, effective 25 Dec 2026, adds favorites and the Basic/Advanced view as stored on device, and drops the clipboard line (the paste button was removed from the app). The paragraph on 101 planned ciphers was removed the same day (owner's request); the page names no ciphers or count.
- **Midway clipboard (28 Dec 2026):** the Paste button is back in the app, so `privacy-midway.html`, effective 28 Dec 2026, says when the app looks for a picture on the clipboard and that it gets it only on Paste. This supersedes the clipboard remark in the entry above.
- **Voynich and Midway teasers (25 Dec 2026):** both pages and their Home rows are cut to one or two dry sentences: no features, image counts or age ratings before launch (owner's request). The Yale and ZL transcription credits stay on `voynich.html`. This supersedes the page text described in the Voynich and Midway entries above. The privacy pages are unchanged.
- **Midway launch text (30 Dec 2026):** `midway.html` carries the full launch text before release, at the owner's request ("you can already publish all the texts, do not wait for release day"). It mentions the two optional purchases and the one-day trial, gives no price, and has no App Store link; the status stays "In preparation" and the Home row is unchanged. This supersedes the Midway teaser above.
- **Midway purchases in the policy (30 Dec 2026):** `privacy-midway.html`, effective 30 Dec 2026, adds the two optional purchases and the free one-day trial through Apple's App Store (new section 5, "Purchases"; later sections renumbered 6 to 9), and the count of free fine cards kept in the device's Keychain, not synced, which may outlive the app. Wording approved by the owner; checked against `ios-worktrees/purchases/` (FineCards.swift, Shop.swift). Still Data Not Collected.
- **Midway policy moved (1 Jan 2027):** Midway's policy is now `privacy-enigfy-product.html` ("Privacy Policy — The Enigfy App"), with a French version `privacy-enigfy-product-fr.html`, both effective 1 Jan 2027, wording approved by the owner (from `_platform/site-requests/midway/2027-01-01-privacy-page-address.md` and `-french.md`). Data practices unchanged; checked against build 7 (`ios-worktrees/round-7/`: step-by-step view, Restore purchases under Guide). `privacy-midway.html` forwards to the new page. The links on `midway.html` and `privacy.html` read "Privacy Policy — The Enigfy App"; the rest of the site still calls the app Midway.
- **Midway renamed "Enigfy, the app" (1 Jan 2027):** nav item on every page, Home intro line and row (with the icon), `enigfy-app.html` with icon and new text (two guides, The Falcon and The Old Fox; English, French, German, Italian and Spanish since later on 1 Jan 2027), `midway.html` forwards there. Home and privacy hub meta descriptions updated. "Midway" now appears only in "the Battle of Midway" and the old addresses. The `.app-icon` / `.app-icon-inline` / `.title-with-icon` styles are at the end of the stylesheet. This supersedes the Midway page entries above.
- **German, Italian and Spanish policies (1 Jan 2027):** `privacy-enigfy-product-de.html`, `-it.html` and `-es.html`, effective 1 Jan 2027, translations approved by the owner (`_platform/site-requests/midway/2027-01-01-privacy-page-german.md` and `-pages-italian-spanish.md`). All five language versions link to each other; `privacy-midway.html` lists each language.
- **Voynich on the App Store (27 Dec 2026):** version 1.0 was released on 18 Dec 2026 as "Voynich by Enigfy" (id6846188082). `voynich.html` carries the launch text of 1.0, taken from its App Store description, and the App Store button is on that page and in the Home row. This supersedes the Voynich teaser above. `Voynich-App-Store-Text.md` now describes version 1.1 (three layouts, EVA; on hold): do not use that text, or the 1.1 privacy wording in `_platform/site-requests/voynich/`, before 1.1 is out.
- **Privacy:** hub lists Marienbad, Midway and Voynich, and says the site sets no cookies and uses no analytics (true of the fonts too since 24 Dec 2026: they are served from the site). It does not mention the hosting provider or its logs (owner's decision, 10 Dec 2026; applied 27 Dec 2026).
- **Terms:** effective 27 Dec 2026; §1 defers to Apple's standard EULA where it applies; §5 generic in-app purchases; §12 names StoreKit, Game Center and Cloudflare (the server for Marienbad's games with a friend); §13 points to the per-app policies.
- The `.md` policy drafts were deleted from the repo.
