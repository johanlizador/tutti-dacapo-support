# Tutti DaCapo website files

Static, bilingual English and Spanish support and privacy pages for the Tutti DaCapo iPhone and iPad app. The site has no build step, JavaScript framework, external fonts, analytics, or paid hosting dependency.

## Files

- `index.html` — support page and frequently asked questions.
- `privacy.html` — privacy policy. Use this as the App Store Connect Privacy Policy URL.
- `app-icon.png` — site icon and app branding, copied from the app's icon asset.
- `404.html` — bilingual not-found page.
- `.nojekyll` — tells GitHub Pages to serve the files as-is.

## Publish with GitHub Pages

1. Create or open the public repository `tutti-dacapo-support`.
2. Upload the contents of this folder to the repository root, including `.nojekyll`.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/(root)`, then save.
5. After Pages finishes publishing, open the URL shown on that Settings page and check both the support and privacy links.

The URL normally follows this pattern (replace `YOUR-GITHUB-USERNAME` with the account that owns the repository):

- Support URL: `https://YOUR-GITHUB-USERNAME.github.io/tutti-dacapo-support/`
- Privacy Policy URL: `https://YOUR-GITHUB-USERNAME.github.io/tutti-dacapo-support/privacy.html`

Enter those published URLs in App Store Connect under the app version's **Support URL** and the app's **Privacy Policy URL**. Do not submit the placeholder username.

## Before publishing

- Verify that the support email `johanlizador@hotmail.com` is correct and monitored.
- Read the privacy policy against the exact release build and revise it if the app adds analytics, ads, cloud services, accounts, or other data collection.
- Open the published pages on both a phone and a desktop browser.
