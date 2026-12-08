# Site notes

Personal site for Anim Ward. Two repos must stay identical: `animward-com` (animward.com) and `animward-online` (animward.online).

## Rules
- **Defense, not War.** Always "Department of Defense", "Under Secretary of Defense", "DoD". Never "Department of War" or "Secretary of War", even if a source uses it.
- **No email address** anywhere on the site. Contact is LinkedIn and ORCID only.
- **Single highlight:** Subject Matter Expert for CSIAC (sponsor and contract line plus the personal-views disclaimer). Don't add other roles unless asked.
- **Photos:** strip all metadata (EXIF, GPS, camera, software) before committing. Serve WebP with a JPEG fallback. Keep the photographer credit in the footer.
- **No trackers or analytics** unless asked.
- **No classification or control markings** (CUI, FOUO, ACCM, ORCON, USAP, etc.) or fake login gates.

## Keeping the two sites in sync
- Every change goes to both repos. They differ only in `CNAME`; animward.online also has no `sitemap.xml`.
- On both sites the canonical URL, `og:url` and schema `url` point to **https://animward.com/**.

## Workflow
- Plain static HTML, no build step (`.nojekyll`).
- Make changes on a branch and open a PR. Send desktop and phone screenshots, then merge only when the owner says so.

## Design
- Palette comes from the stage photo: curtain indigo `#13112b` background, stage violet `#8b72ff` for links and focus, lavender-white `#ece9f7` text, dusk `#a49fc0` secondary text.
- One typeface: Archivo variable, self-hosted in `fonts/` (OFL). The name is set in 62% width, weight 800, uppercase. Body text is set at normal width.
- The name is the single bold element. No ALL-CAPS labels, no decorative rules, no two-tone headlines.
- Motion: one page-load moment only (the stage lights coming up on the photo, then the name rising), switched off for reduced motion.
