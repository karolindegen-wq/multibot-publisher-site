# Free Static Hosting Guide for TikTok Production Audit

These files (`index.html`, `privacy.html`, `terms.html`, `styles.css`) are ready to upload **as-is** for **$0/month** so you can submit your **Production** TikTok app for Compliance Audit (and verify a free URL prefix for native `PULL_FROM_URL` photo carousels).

## 1. Personalize Before Uploading
Replace these two placeholders in `index.html`, `privacy.html`, and `terms.html`:
- `[YOUR NAME OR BUSINESS NAME]` → your real name or store/brand name
- `[YOUR_EMAIL@EXAMPLE.COM]` → your real support email address

Preview them locally anytime at `http://localhost:8000/site/`, `/site/privacy.html`, and `/site/terms.html`.

## 2. Host for Free on GitHub Pages (5 minutes)
1. Create a free GitHub account at https://github.com if you don't have one.
2. Create a new **public** repository (e.g., `multibot-publisher-site`).
3. Upload `index.html`, `privacy.html`, `terms.html`, and `styles.css` (with `href="styles.css"`).
4. Go to **Settings → Pages → Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: `main` / `/ (root)` → **Save**.
5. After ~1 minute, your free HTTPS URLs will be live:
   - Website URL: `https://<your-username>.github.io/multibot-publisher-site/`
   - Privacy Policy URL: `https://<your-username>.github.io/multibot-publisher-site/privacy.html`
   - Terms of Service URL: `https://<your-username>.github.io/multibot-publisher-site/terms.html`

*(Alternative: drag-and-drop the folder into **Cloudflare Pages** — free, HTTPS, custom `.pages.dev` URL.)*

## 3. Fill Out TikTok Production App Review
In TikTok for Developers → **Production** tab:
1. **App Icon:** Upload a 1024×1024 logo PNG.
2. **Website URL:** `https://<your-username>.github.io/multibot-publisher-site/`
3. **Terms of Service URL:** `.../terms.html`
4. **Privacy Policy URL:** `.../privacy.html`
5. **Login Kit → Redirect URI:** Add your callback URL (or the Pages URL for paste-back during review demo).
6. **Products & Scopes:** Add **Login Kit** + **Content Posting API** (`user.info.basic`, `video.publish`, `video.upload`).
7. **Demo Video (required!):** Record a 1–2 minute screen video showing:
   - Opening AI Caption Studio
   - Clicking **TikTok: Authorize** and approving permissions on TikTok
   - Reviewing/editing a caption and privacy choice (`SELF_ONLY` / `PUBLIC_TO_EVERYONE`)
   - Publishing the post and seeing it appear in TikTok
8. Click **Submit for review**.

## 4. Bonus: Verify URL Prefix for Native Photo Carousels
Once hosted on GitHub Pages / Cloudflare Pages, click **URL properties** in the top right of the TikTok Developer Portal, add your URL prefix (`https://<your-username>.github.io/multibot-publisher-site/`), and upload TikTok's verification file (or meta tag) to that repo. After verification, native `PULL_FROM_URL` photo carousels work too!
