# Neon Flow — Privacy Policy (GitHub Pages)

Public URL: **https://swiftzhou.github.io/neon-flow-privacy/**

This repository hosts the privacy policy for the **Neon Flow** mobile game. The game links to this URL from the main menu (`AppLinks.PrivacyPolicyUrl`).

## Deploy

Push to `main`; GitHub Pages serves `index.html` from the repository root.

## Sync from game repo

When updating policy text in the main `neon-flow` project:

```bash
cp /path/to/neon-flow/neon-flow-privacy/index.html ~/neon-flow-privacy/index.html
cd ~/neon-flow-privacy
git add index.html README.md
git commit -m "Update privacy policy"
git push origin main
```

**Last updated in policy:** 2026-06-04 (Firebase Crashlytics, L1–30 free, L31+ IAP)
