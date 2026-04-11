# Atlas Legal Docs

Draft Privacy Policy and Terms of Service for Atlas. Hosted at GitHub Pages.

## Files

- `privacy-policy.md` — full Privacy Policy
- `terms-of-service.md` — full Terms of Service

## Deployment to GitHub Pages (one-time setup)

The goal: host both docs at stable public URLs so the Atlas app, App Store Connect, and the App Store submission can link to them.

### Step 1 — Create a new public GitHub repo

Create a new public repo called `atlas-legal` on your GitHub account (github.com/grottski/atlas-legal).

### Step 2 — Copy these files into the repo root

```
cp /Users/grantotto/Desktop/Atlas/legal/privacy-policy.md  <new-repo>/privacy.md
cp /Users/grantotto/Desktop/Atlas/legal/terms-of-service.md <new-repo>/terms.md
cp /Users/grantotto/Desktop/Atlas/legal/index.md            <new-repo>/index.md
```

(File names get shortened for cleaner URLs. The Atlas app expects `/privacy` and `/terms`.)

### Step 3 — Enable GitHub Pages

In the new repo: **Settings → Pages → Source → Deploy from a branch → main / root → Save**.

Within ~2 minutes, the site is live at `https://grottski.github.io/atlas-legal/`.

### Step 4 — Verify the URLs resolve

- https://grottski.github.io/atlas-legal/privacy
- https://grottski.github.io/atlas-legal/terms

GitHub Pages' Jekyll will render the `.md` files as HTML automatically. The URLs drop the file extension.

### Step 5 — Tell Claude the URLs resolved

Once both URLs load, confirm to Claude and `SettingsView.swift` will be updated to point to them.

## Updating the docs later

Before Atlas exits beta, you'll want a lawyer to review both documents. Key things that may change:

- Governing law / jurisdiction (currently generic, will need a specific US state once you decide)
- Arbitration clause (consider adding)
- Detailed data-processing addendum if you get EU users
- California CCPA-specific "Do Not Sell My Info" link (required if you ever add advertising, which we currently don't)
- COPPA-specific parental-consent flow if you ever drop age minimum below 13

When you update a doc:
1. Edit the file in this repo
2. Bump the `Last updated:` date
3. Push
4. If a material change: notify users inside the app and give 14 days' notice (the current Terms promise this)
