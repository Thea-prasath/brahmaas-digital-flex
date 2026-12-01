# Brahmaas Digital Flex

Price list website and Android app for Brahmaas Digital Flex, 166 Mahendran Tower, 5 Corner,
Dharapuram – 638656. Phone / WhatsApp +91 70103 59186.

| Folder | What it is |
|---|---|
| `/` (this folder) | The website: `index.html` (price list), `privacy.html`, offline support (`sw.js`), app manifest and icons |
| `app/` | The Android app for the Google Play Store – see `app/README.md` |

## Website

Turn on **GitHub Pages** (Settings → Pages → Deploy from branch → `main`, folder `/ (root)`).
The site is then at `https://brammahsdigital.com/` and the privacy
policy at `https://brammahsdigital.com/privacy.html`.
On a free GitHub plan, Pages needs the repository to be public.

The `CNAME` file points the site at **brammahsdigital.com**. DNS records at the domain provider:

| Type | Name | Value |
|---|---|---|
| A | @ | 185.199.108.153 |
| A | @ | 185.199.109.153 |
| A | @ | 185.199.110.153 |
| A | @ | 185.199.111.153 |
| CNAME | www | thea-prasath.github.io |

Then tick **Enforce HTTPS** under Settings → Pages once GitHub has issued the certificate.

It installs like an app ("Add to Home screen") and keeps working offline.

## Changing prices

Edit the `DATA` list near the bottom of `index.html`. The website updates when pushed.
For the Android app, rebuild (`cd app && npm run bundle`) after raising `versionCode` in
`app/android/app/build.gradle`, and upload the new `.aab` to Play Console.
