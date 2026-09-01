> **Language:** **English** · [فارسی](انتشار-و-ریلیز)

# Publishing and releases

## Cutting a release

1. Update `CHANGELOG.md` — move **Unreleased** items under the new version
2. Bump `version` in `package.json`
3. `npm run verify`
4. Commit, tag, push:

   ```bash
   git commit -am "chore(release): v0.1.0"
   git tag v0.1.0
   git push origin main --tags
   ```

The **Release** workflow then verifies the tree, checks the tag matches
`package.json`, builds both targets, and attaches to a GitHub release:

```
bale-privacy-<version>-chrome.zip
bale-privacy-<version>-firefox.zip
bale-privacy-source.zip          # for Mozilla's source-code review
```

Store uploads only run when the matching repository secrets exist, so the workflow is
safe to run before any store account is set up.

## Chrome Web Store

Everything the dashboard asks for is pre-written in
[`CHROMEWEBSTORE.md`](https://github.com/amiranmanesh/bale-privacy-extension/blob/main/CHROMEWEBSTORE.md)
— listing copy, category, single purpose, permission justifications and the data-use
answers. Copy from there rather than improvising at submission time.

Short version:

1. Register a developer account (one-off 5 USD fee) at
   <https://chrome.google.com/webstore/devconsole>
2. **New item** → upload `bale-privacy-<version>-chrome.zip`
3. Fill in the listing from `CHROMEWEBSTORE.md`; upload the screenshots in
   `site/assets/` (1280×800)
4. Privacy policy URL:
   <https://amiranmanesh.github.io/bale-privacy-extension/privacy.html>
5. Data use: *does not collect user data*, and tick the three certifications
6. Submit. Review usually takes a few days.

### Automating later releases

Add these repository secrets and the Release workflow uploads on every tag:
`CHROME_EXTENSION_ID`, `CHROME_CLIENT_ID`, `CHROME_CLIENT_SECRET`,
`CHROME_REFRESH_TOKEN`.

## Firefox Add-ons (AMO)

1. Sign in at <https://addons.mozilla.org/developers/>
2. **Submit a New Add-on** → upload `bale-privacy-<version>-firefox.zip`
3. Because the package is built with a bundler, AMO requires the **source code** too:
   upload `bale-privacy-source.zip` and give these build instructions:

   ```
   Requirements: Node 22 (see .nvmrc), npm.
   Build:  npm ci && npm run build:firefox
   Output: dist/firefox/ — identical to the submitted package.
   ```

4. The add-on id is pinned in `scripts/manifest.mjs` and must never change between
   releases

To automate: add `AMO_JWT_ISSUER` and `AMO_JWT_SECRET` as repository secrets.

## Other Chromium stores

The same `dist/chrome` package works for Microsoft Edge Add-ons
(<https://partner.microsoft.com/dashboard/microsoftedge>) and Opera. Both accept an
unmodified Manifest V3 zip.

## Naming and trademarks

- "for Bale Web" is a descriptive reference, never a claim of origin; never put "Bale"
  first in a way that reads like an official app
- No Bale logo, wordmark, colours or branded screenshots — the icon and every published
  screenshot in this project are original, and the screenshots use fabricated data
- Keep the disclaimer visible in the listing, the README, the site and the options page:
  *Independent open-source project. Not affiliated with, endorsed by, or connected to
  Bale.*
