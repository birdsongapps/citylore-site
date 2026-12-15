# site: citylore.app

The public website, served by GitHub Pages from the public repo
[birdsongapps/citylore-site](https://github.com/birdsongapps/citylore-site) at https://citylore.app.

- `index.html` + `home.css`: the home page (DECISIONS 110), with its own `fonts/` (OFL, licences beside them)
  and `images/`: no cookies, no script, nothing loaded from other sites. The Android beta button waits in a
  comment in `index.html` until Google has approved open testing.
- `privacy/index.html`: the privacy policy for the apps, the web editor and this site (English and German).
  App Store Connect (TestFlight) and Google Play link to https://citylore.app/privacy/.
- `oauth/client-metadata.json` is added at publish time from `apps/mobile/oauth/client-metadata.json`
  (generated from `apps/mobile/src/auth/oauthConfig.ts`). Its URL is the phone app's OAuth client ID,
  so it must always match the app.

Publish after changing either: `site/publish.sh` (pushes to the public repo; Pages updates in a minute).
