# AryoClip official website

Static website for the AryoClip product and TikTok Developer review. It uses HTML, CSS, and vanilla JavaScript and is designed for GitHub Pages project hosting at `https://aryoblack.github.io/aryoclip-legal/`.

## Pages

- `index.html` — product overview and landing page
- `features.html` — feature descriptions with availability caveat
- `privacy.html` — privacy policy
- `terms.html` — terms of service
- `tiktok.html` — TikTok connection and permission disclosure
- `data-deletion.html` — data deletion request instructions
- `contact.html` — support information
- `404.html` — custom not-found page

Shared styles, favicon, and mobile navigation are in `assets/`. All page links are relative so the site works from the GitHub Pages project path. `sitemap.xml` and `robots.txt` are included. The existing TikTok developer verification token file is retained.

## Publish with GitHub Pages

1. Commit and push the site files to the repository branch used for Pages.
2. In the repository, open **Settings → Pages** and select the intended branch and folder (usually the repository root).
3. Wait for the Pages deployment to finish, then open `https://aryoblack.github.io/aryoclip-legal/` and check the published pages.
4. Replace `[SUPPORT_EMAIL]` and complete the owner confirmations below before treating the legal and support disclosures as final.

## Owner confirmations required

- Support email and legal developer/operator name.
- Which listed product features are currently available and their actual behavior.
- TikTok OAuth implementation, exact scopes, data fields accessed, API calls, publishing support, token handling, and revocation/deletion behavior.
- Application data categories, processing/storage locations, security controls, third-party providers, and retention periods.
- Applicable jurisdiction, legal review, and deletion-request verification and response process.

These facts are deliberately not invented by this static site. The repository does not include the application implementation needed to verify them.
