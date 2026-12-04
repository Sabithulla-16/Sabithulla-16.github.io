# TwistWord Legal & `app-ads.txt` Static Site (GitHub Pages)

Before publishing, fill in all placeholders in `legal/legal_config.json` (including `admobPublisherId`) and re-run:

```bash
dart run tool/build_legal.dart
dart run tool/build_legal.dart --check
```

Replace the publisher ID in `app-ads.txt` with the exact line provided in your AdMob console (**Apps > View all apps > app-ads.txt**).

## Option A (Recommended): `<your-username>.github.io`

1. Create a public GitHub repository named **exactly** `<your-username>.github.io`.
2. Copy the **contents** of `legal-site/` into the root of that repository (`index.html`, `twistword/`, `app-ads.txt`, `.nojekyll`, `404.html`).
3. Push to the `main` branch.
4. In GitHub: **Settings > Pages > Build and deployment > Source: Deploy from a branch > Branch: `main` / `(root)`**.
5. Your live URLs will be:
   - Developer website: `https://<your-username>.github.io/`
   - Privacy Policy: `https://<your-username>.github.io/twistword/privacy-policy/`
   - Terms of Service: `https://<your-username>.github.io/twistword/terms/`
   - `app-ads.txt`: `https://<your-username>.github.io/app-ads.txt`

> Why Option A is recommended: AdMob requires `app-ads.txt` to be hosted at the **root of the developer website domain** listed on your Google Play store listing.

## Option B: Any other repository name (Project site)

If you use a repository like `github.com/<username>/twistword-legal`, GitHub Pages serves it under `https://<username>.github.io/twistword-legal/`. The privacy policy and terms pages will work, **but `app-ads.txt` will NOT be at the domain root**, so AdMob will not verify it.

## Where to paste the URLs

- **Google Play Console:**
  - **App content > Privacy policy**: paste your Privacy Policy URL (`.../twistword/privacy-policy/`).
  - **Store presence > Store settings > Developer website**: paste `https://<your-username>.github.io/`.
- **Google AdMob:**
  - **App settings > Privacy policy** (and inside your UMP consent message): paste your Privacy Policy URL.
  - **app-ads.txt**: wait up to ~24 hours after publishing for AdMob to crawl and verify `https://<your-username>.github.io/app-ads.txt`. Note: `github.io` hosting usually works; if AdMob cannot verify `app-ads.txt` on `github.io`, pointing a cheap custom domain to your GitHub Pages site is the fallback.
