# Vexilla Support

Official support and privacy website for the Vexilla iOS app.

## Pages

- `index.html` — customer support and factual-correction guidance
- `privacy.html` — privacy policy for the Vexilla iOS app and support site

## Deployment

This repository is designed for GitHub Pages with the site published from the root of the `main` branch.

Expected URLs after Pages is enabled:

- Support URL: `https://flyer1.github.io/vexilla-support/`
- Privacy Policy URL: `https://flyer1.github.io/vexilla-support/privacy.html`

## Release checks

- Create and verify the dedicated `vexilla.support@gmail.com` account used in the site links.
- Reconcile the privacy policy with each submitted iOS build and update it when data practices change.
- Confirm FlagCDN, StoreKit, optional Game Center, analytics, advertising, sync, and crash-reporting behavior before each release.
- Test every support and privacy link on iPhone.

## Local preview

Run any static HTTP server from this directory, for example:

```powershell
python -m http.server 8040
```

Then open `http://localhost:8040/`.
