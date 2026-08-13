# Vexilla Support

Official support and privacy website for the Vexilla iOS app.

## Pages

- `index.html` — customer support and factual-correction guidance
- `privacy.html` — pre-release privacy policy

## Deployment

This repository is designed for GitHub Pages with the site published from the root of the `main` branch.

Expected URLs after Pages is enabled:

- Support URL: `https://flyer1.github.io/vexilla-support/`
- Privacy Policy URL: `https://flyer1.github.io/vexilla-support/privacy.html`

## Before App Store submission

- Create and verify the dedicated `vexilla.support@gmail.com` account used in the site links.
- Reconcile the privacy policy with the exact submitted iOS build.
- Remove the pre-release notice after that review.
- Confirm whether the build includes analytics, advertising, iCloud sync, crash reporting, or other third-party SDKs and update the policy and App Store privacy answers accordingly.
- Test every support and privacy link on iPhone.

## Local preview

Run any static HTTP server from this directory, for example:

```powershell
python -m http.server 8040
```

Then open `http://localhost:8040/`.
