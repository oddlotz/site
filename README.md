# oddlotz.app

The public site for the Odd Lotz iOS app. Two pages, no build step.

- `/` — a placeholder, so the bare domain does not 404.
- `/privacy` — the privacy policy. **Generated.** Do not edit it here.

The policy's source is `PRIVACY.md` in the app repository; `tools/make-privacy-page.py`
renders it to `site/privacy.html`, which is copied here as `privacy/index.html`. Editing
this copy means the published policy and the one the app ships against drift apart,
which for a privacy policy is the one thing that must not happen.

`CNAME` pins the custom domain. Removing it drops the site back to a github.io address.
