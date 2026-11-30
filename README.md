# Chrome Pool Privacy Policy website

This folder contains the public Privacy Policy page for **Chrome Pool**. Use its URL as the Privacy Policy URL in Microsoft Partner Center.

| File | Purpose |
|---|---|
| `index.html` | The full Privacy Policy page. It is one self-contained file with inline CSS and no JavaScript, cookies, fonts, CDNs, or other external resources. |
| `.nojekyll` | Tells GitHub Pages to serve the files exactly as they are, with no Jekyll build step. |
| `README.md` | These instructions. |

No build step is needed. The page uses only relative links (`./` and `#section` anchors), so it works from a repository subpath such as `https://<user>.github.io/<repo>/`.

This folder is not part of the desktop app. `electron-builder.config.js` packages only the files it lists, so nothing in `docs/` is included in the app builds.

## Before publishing

1. Keep the contact address in section 12 ("Contact Information") of `index.html` current. Microsoft Store reviewers expect a working way to contact the publisher.
2. If the policy changes later, update both dates near the top of the page and the date in the footer.

## Publish with GitHub Pages

### Option A: serve from this repository's `docs/` folder (recommended)

1. Push this repository, including the `docs/` folder, to GitHub (for example on the `main` branch).
2. On GitHub, open the repository, then go to **Settings → Pages**.
3. Under **Build and deployment → Source**, choose **Deploy from a branch**.
4. Under **Branch**, select `main` and the folder `/docs`, then click **Save**.
5. Wait for the deployment to finish (usually 1–2 minutes). You can follow it on the **Actions** tab as a "pages build and deployment" run. The URL is then shown at the top of **Settings → Pages**.

Expected URL format:

```
https://<github-username>.github.io/<repository-name>/
```

### Option B: a dedicated public repository

Use this option if the app repository must stay private. On free GitHub plans, GitHub Pages needs a public repository.

1. Create a new public repository, for example `chrome-pool-privacy`.
2. Copy `index.html` and `.nojekyll` into the **root** of that repository and push them.
3. In **Settings → Pages**, choose **Deploy from a branch**, then branch `main` and folder `/ (root)`, and save.

Expected URL: `https://<github-username>.github.io/<repository-name>/`. If the repository is named exactly `<github-username>.github.io`, the URL is `https://<github-username>.github.io/`.

## After deployment

- Open the URL in a private/incognito window to confirm it loads without signing in.
- In Partner Center, go to **your app → Store listings** (or **Properties**, depending on the submission page) and enter the URL in the **Privacy policy URL** field.
- Keep the page online for as long as the app is listed in the Store.
