# Android 15 Puzzle support pages

Static GitHub Pages files for `com.axiomgames.fifteen`.

- `index.html`: entry page.
- `privacy-policy.html`: policy for current Android implementation.
- `support.html`: help and contact.
- `styles.css`: shared styles, retaining the existing page palette.

Expected project-site URLs:

- https://otajonoov.github.io/pages/privacy-policy.html
- https://otajonoov.github.io/pages/support.html

These files are prepared locally. The URLs derive from the repository
`Otajonoov/pages`; live publication and GitHub Pages settings must be verified
separately. The Android release inputs live in sibling
`axiom-hub/release/fifteen.toml`.

Preview without publishing:

```sh
python3 -m http.server 4193 --bind 127.0.0.1
```

The photo/permission paragraph describes the M2 system picker implementation
(single selected image, private copy, no broad media permissions).
Store Data Safety review, publisher details and
live publication remain part of M3/M6; the presence of these files is not store
approval.

## Axiom X/O (`xo/`)

Pages for `com.axiomgames.xo`, sharing the root `styles.css`. English with an
Uzbek section (`#uz`) on each page.

- https://otajonoov.github.io/pages/xo/privacy-policy.html
- https://otajonoov.github.io/pages/xo/support.html

The text was checked on 2026-12-24 against the development APK and source of the
version after 1.0.0: one AdMob banner on the game page (UMP consent, child-directed
treatment, no advertising-ID or Topics permission), no purchases, accounts, own
analytics or crash reporting; saves stay in `persistentDataPath/xo/save.json` plus
one `.bak`. The pages state that 1.0.0 has no ads and no network use. Check the
permissions of the signed release and update Play's "Contains ads" and Data Safety
answers with it. The developer name and email are the 15 Puzzle values. Verify the
live URLs after pushing.

## Axiom 2048 (`2048/`)

Pages for `com.axiomgames.game2048`, sharing the root `styles.css`. English with
an Uzbek section (`#uz`) on each page.

- https://otajonoov.github.io/pages/2048/privacy-policy.html
- https://otajonoov.github.io/pages/2048/support.html

The text was checked on 2026-12-23 against the 1.0.0 AAB and source: the only
permission is `android.permission.VIBRATE`; there is no internet, ads, purchases,
account, analytics or crash reporting (Unity Connect services off); saves stay in
`persistentDataPath/game2048/save.json` plus one `.bak`. Update these pages and
Play Data Safety before releasing any build that changes this. The developer name
and email are the 15 Puzzle values. Verify the live URLs after pushing.

## Axiom Checkers (`checkers/`)

Pages for `com.axiomgames.checkers`, sharing the root `styles.css`. English with
an Uzbek section (`#uz`) on each page.

- https://otajonoov.github.io/pages/checkers/privacy-policy.html
- https://otajonoov.github.io/pages/checkers/support.html

The text was written on 2026-12-29 for 1.1.0 from the source and the manifest of the
development APK: AdMob banner, interstitial and rewarded ads with UMP consent (13+,
not child-directed, PG), the one-time No Ads purchase through Google Play, no
accounts, own analytics or crash reporting; saves stay in
`persistentDataPath/checkers/` (`save.json`, `ad-onboarding.txt`,
`verified-no-ads.json`, each with a backup). 1.0.0 (versionCode 2) has no ads,
purchases or internet, so push these pages together with 1.1.0, not before. Check
the permissions of the signed release first. The developer name and email are the
15 Puzzle values.

## Chromaze (`chromaze/`)

Pages for `com.axiomgames.chromaze`, sharing the root `styles.css`. English with
an Uzbek section (`#uz`) on each page.

- https://otajonoov.github.io/pages/chromaze/privacy-policy.html
- https://otajonoov.github.io/pages/chromaze/support.html

The text was checked on 2026-12-23 against the 1.0.0 (versionCode 1) AAB and
source: the manifest requests no permissions; there is no internet, ads,
real-money purchases, account, analytics or crash reporting (Unity Connect
services off); saves stay in `persistentDataPath/standalone/chromaze/` with a
backup. In-game coins have no money value. Update these pages and Play Data
Safety before releasing any build that changes this. The developer name and
email are the 15 Puzzle values. Verify the live URLs after pushing.
