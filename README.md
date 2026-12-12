# oddlotz.app

The public site for the Odd Lotz iOS app. Three pages, no build step.

- `/` — a placeholder, so the bare domain does not 404.
- `/privacy` — the privacy policy. **Generated.** Do not edit it here.
- `/support` — the support page. **Generated.** Do not edit it here.

Both generated pages come from the app repository: `PRIVACY.md` and `SUPPORT.md` are
rendered by `tools/make-pages.py` into `site/privacy.html` and `site/support.html`, which
are copied here as `privacy/index.html` and `support/index.html`. Editing these copies
means the published pages and the ones the app ships against drift apart, which for a
privacy policy is the one thing that must not happen.

Both URLs are load-bearing for the App Store listing: Apple requires a privacy policy URL
and a support URL, and will not accept a support URL that lacks real contact details. If
either page 404s, the listing is in breach.

`CNAME` pins the custom domain. Removing it drops the site back to a github.io address.
