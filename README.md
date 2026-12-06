# Spibody Digitalz Hub — GitHub Pages V1.2

## Deploy from a branch
1. Back up the repository. Extract this ZIP; upload its CONTENTS, not the archive or outer folder. `index.html`, `CNAME`, `.nojekyll` and all other HTML files belong at the root of your selected publishing folder. Keep `assets/` intact.
2. In repository Settings → Pages, select Deploy from a branch, then the branch you uploaded to (e.g. main) and / (root), or use /docs only if the files are in docs. Save. Check Actions for a successful Pages deployment.
3. This package uses `www.spibody.online` as the canonical domain. If you own and control this domain, verify it in GitHub, then set it in Settings → Pages → Custom domain. The CNAME file must match that setting. Do not change an already-working domain configuration unnecessarily.
4. Confirm the DNS provider has a www CNAME pointing to your actual GitHub account hostname (ACCOUNT.github.io, not the repository URL). If using the apex domain too, use GitHub’s documented apex records. Avoid deleting unrelated MX/TXT records. Enable HTTPS when available.
5. If you use an Actions publishing workflow rather than branch publishing, ensure the artifact has index.html at the top level and configure the domain in Settings; a CNAME file is not required for that workflow.
6. Open the address shown in Pages settings. If 404 persists, inspect the publishing source, successful deployment and DNS configuration. See https://docs.github.com/en/pages/getting-started-with-github-pages/troubleshooting-404-errors-for-github-pages-sites and https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site/managing-a-custom-domain-for-your-github-pages-site

## Changes and limitations
- Embedded CSS and JavaScript retained in all 22 HTML pages. Static hosting, no build step required.
- Image-to-project assignments corrected from the full screenshot. See assets/asset-manifest.json. Image bytes could not be retrieved; check all remote images. Possible ambiguous characters: 679ArCl vs 679ArCI; 9RH90OZ vs 9RH900Z. Replace with verified local assets if needed. Fallbacks appear if images fail.
- Testimonials are omitted pending authentic text and permission. Founder and project details require owner review.
- Project form prepares a WhatsApp/email brief; no backend email submission or storage. No API keys, analytics or tracking added.
- Live deployment, visual rendering, remote images, accessibility and device testing remain unverified. This archive does not change the live repository or DNS.

## V2 editorial redesign
- Embedded CSS and JS on every HTML page; no CDN animation library.
- Entrance animations, scroll reveals, service ticker, hover motion, progress indicator and reviewer carousel. Reduced-motion setting respected; ticker can be paused by activating it.
- All seven project pages contain contextual storytelling based on project descriptions and sector; client-specific briefs, design decisions and results are not asserted without evidence.
- Client voices lists the four supplied reviewer names; actual testimonial statements are unavailable. Before publication, replace the four “Written testimonial not yet published.” lines in index.html and about.html with approved quotes, and obtain permission.
- Supplied Imgur URLs remain remote and unverified. If any images fail, download the originals yourself and replace URLs with local files.
- Existing project enquiry sends via user-opened mail or WhatsApp, not server-side.
- GitHub Pages: extract this archive and upload its contents (not the enclosing folder) to the configured publishing directory. Preserve CNAME and .nojekyll.
