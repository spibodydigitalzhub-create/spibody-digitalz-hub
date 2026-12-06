## GitHub Pages deployment — V1.1

Every HTML page now embeds its CSS and JavaScript. No external stylesheet or script is required. Extract the ZIP and replace all old HTML files in the published branch/folder. Include `.nojekyll` if possible. In repository Settings → Pages, confirm the correct branch and folder (usually main / root). Commit the files, check the deployment status under Actions, then reload the published URL in a private browser tab. Do not upload the ZIP itself. Preserve any existing custom domain CNAME file. Remote project photos still need verification.

# Spibody Digitalz Hub — website rebuild

A standalone, multi-page HTML/CSS/JavaScript implementation of the approved black, ivory and electric-lime creative direction. No build dependencies or account required for local preview. This choice differs from the earlier proposed Next.js stack: the current features can be delivered on static hosting without a runtime, and the site can later be migrated to Next.js for server-side features.

## Preview and deployment

1. Extract the ZIP into a folder.
2. Open `index.html` in a browser, or run `python -m http.server 8000` in the extracted folder and visit `http://localhost:8000`.
3. Upload the *contents* of the folder to a staging host first. Keep `assets/` alongside the HTML files. Do not overwrite the current live website before you have reviewed it and backed it up.
4. For Vercel or Netlify, select a static site / no framework, no build command, and the root folder as the published directory. Configure your custom domain and HTTPS in the host's dashboard. The domain is not connected by this package.

## Important pre-launch verification

- **Images:** The supplied Imgur URLs could not be accessed from the build environment. They are included as remote references, assigned provisionally using the previously transcribed list. See `assets/asset-manifest.json`. The image list may be offset by one project; verify every image including the founder portrait before publication. Arthur Mall GH lacks a confirmed separate image. When an image is missing or fails, a typographic project card appears instead. Replace the URLs in the HTML with verified local optimized WebP images for reliable, private hosting. No stock imagery is used as project evidence.
- **Brand and content:** Wordmark, favicon, service descriptions, project categories, general approach and insights are proposed original content. Confirm company information, contact number, founder title and actual project scopes. Case study pages intentionally omit unverified client outcomes, features and technologies. Add the real case study details once available.
- **Reviews:** Names are retained in the manifest but no public testimonial section or quotes are published because actual review text and authorization are missing.
- **Enquiries:** The four-step form validates the visible fields and prepares a brief locally, with email, WhatsApp and copy options. It does not submit to a backend, send messages automatically or store personal details. Verify both contact destinations. A secure form endpoint, email provider and anti-spam measures are needed for direct submissions; never put a private API key into client JavaScript.
- **SEO:** Titles, descriptions, canonical URLs, social metadata, sitemap and robots.txt are included. Confirm the production URL and canonical strategy when deploying. No analytics IDs, tracking scripts or unverified business schema are included.
- **Policies:** The short privacy notice only describes current website behavior. Have the owner review it for actual hosting and business practices, and prepare terms of service before launch.
- **Fonts:** The stylesheet names Space Grotesk and Manrope, with system fallback. No external font request is made; add licensed, locally hosted WOFF2 fonts if you want the exact named typefaces. The site's abstract hero graphic is original CSS, not a client screenshot.
- **Testing:** Browser/device rendering, remote images, mail clients, WhatsApp handoff, accessibility and performance need real-world staging checks. No production security or Lighthouse scores are claimed.

## Structure

- `index.html`: homepage
- `work.html`: filterable portfolio
- `project-*.html`: seven individual portfolio detail pages
- `services.html`, `service-*.html`: services directory and six service detail pages
- `about.html`, `insights.html`, `contact.html`, `start.html`: company and enquiry pages
- `privacy.html`, `404.html`: informational/error pages
- `assets/style.css`, `assets/site.js`: shared styles and behavior
- `assets/asset-manifest.json`: provisional image references and reviewer names
- `sitemap.xml`, `robots.txt`: search engine discovery

Edit the actual HTML files to customize the content. Keep the project and founder image assignments synchronized with the manifest. Use a hosting preview before publishing.
