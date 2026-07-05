# utility-apps (privacy/support pages)

Shared GitHub Pages site for privacy policy + support pages across the utility-apps track. One repo, one shared `style.css`, one folder per app.

**Live at:** https://mdasif.github.io/utility-apps/ (once Pages is enabled on this repo)

## IMPORTANT before submitting any app to the App Store

Every page currently uses a placeholder contact email: `support@yourdomain.example`. Find-and-replace this across all HTML files with a real, monitored email address before submitting to App Store Connect — Apple's review team may actually use it.

## Adding a new app

1. Create a new folder named after the app (e.g. `tip-calculator/`)
2. Copy `qr-scanner/privacy.html` and `qr-scanner/support.html` into it as a starting template
3. Update the app-specific content (what data/permissions it actually uses)
4. Add a link to it in `index.html`'s app list

## Structure

```
index.html          - landing page listing all apps
style.css            - shared theme (matches ui-kit colors)
qr-scanner/
  privacy.html
  support.html
```
