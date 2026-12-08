# Site notes

Personal site for Anim Ward. Two repos must stay identical: `animward-com` (animward.com) and `animward-online` (animward.online).

## Rules
- **Defense, not War.** Always "Department of Defense", "Under Secretary of Defense", "DoD". Never "Department of War" or "Secretary of War", even if a source uses it.
- **No email address** anywhere on the site. Contact is LinkedIn and ORCID only.
- **Single highlight:** Subject Matter Expert for CSIAC (sponsor and contract line plus the personal-views disclaimer). Don't add other roles unless asked.
- **Photos:** strip all metadata (EXIF, GPS, camera, software) before committing. Serve WebP with a JPEG fallback. Keep the photographer credit in the footer.
- **No trackers or analytics** unless asked.
- **No links to sister or network domains** (egex.ai, cia-us.com, anduril.wtf, freemasons.ai and the rest of the old network list), whether in pages, robots.txt, sitemaps, schema `sameAs` or manifests. The only external links are LinkedIn, ORCID and the official CSIAC, DTIC and DoD sites. animward.com and animward.online refer only to animward.com.
- **No classification or control markings** (CUI, FOUO, ACCM, ORCON, USAP, etc.) or fake login gates.

## Keeping the two sites in sync
- Every change goes to both repos. They differ only in `CNAME`; animward.online also has no `sitemap.xml`.
- On both sites the canonical URL, `og:url` and schema `url` point to **https://animward.com/**.

## Workflow
- Plain static HTML, no build step (`.nojekyll`).
- Make changes on a branch and open a PR. Send desktop and phone screenshots, then merge only when the owner says so.

## Design
- Palette comes from the stage photo: curtain indigo `#13112b` background, stage violet `#8b72ff` for links and focus, lavender-white `#ece9f7` text, dusk `#a49fc0` secondary text.
- One typeface: Montserrat variable, self-hosted in `fonts/` (OFL). The name is set in weight 700, normal case, at a modest size (the owner finds a huge name "too ego"). The role line is in 600 and body text in 400. (The owner asked for Alliance No. 2 or Proxima Nova; both are paid fonts, so Montserrat is the free stand-in. Swap it in if licensed files arrive.)
- The photo is the hero. Keep the name modest: no giant or all-caps name treatment. No ALL-CAPS labels, no decorative rules, no two-tone headlines.
- Motion: one page-load moment only (the stage lights coming up on the photo, then the name rising), switched off for reduced motion.

## SEO
- The title, meta description, Open Graph and Twitter tags all lead with the CSIAC / U.S. DoD affiliation. Keep them in sync with the visible page.
- The JSON-LD `@graph` holds ProfilePage → Person (worksFor CSIAC) → CSIAC → DTIC → DoD. Only state facts that appear on the page or that the owner has confirmed.
- animward.online has a canonical pointing to animward.com, so all ranking goes to .com.
