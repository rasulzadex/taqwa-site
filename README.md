# Taqwa — public pages

Privacy policies (iPhone, Android) and support page for the Taqwa app, served by GitHub Pages:

- https://rasulzadex.github.io/taqwa-site/privacy/
- https://rasulzadex.github.io/taqwa-site/privacy/android/
- https://rasulzadex.github.io/taqwa-site/support/

Generated — do not edit by hand. The text lives in the app repository (`docs/13-privacy-policy.md`, `docs/15-android-privacy.md`); rebuild with `python3 Tools/site/build_site.py <this folder> --date <effective date>`.

`app/version.json` is the exception: edit it by hand. `latest` = newest version live in the store (shows the update banner), `minimum` = oldest version allowed to run (older ones must update). Raise `latest` only after the store offers the new version.
