# Brahmaas Digital Flex – Android app

The Play Store app. It packs the website in the website at the repository root into an Android app (Capacitor 7),
so the price list opens instantly and works offline. WhatsApp links open the WhatsApp app.

- Package name: `com.brahmaas.digitalflex`
- Min Android: 6.0 (API 23) · Target: Android 16 (API 36)
- Permissions: Internet only

## Build

Needs Node 20+, JDK 21 and the Android SDK (platform 36, build-tools 36).

```bash
npm install
npm run bundle   # signed release → android/app/build/outputs/bundle/release/app-release.aab
npm run apk      # debug APK to test on a phone → android/app/build/outputs/apk/debug/app-debug.apk
```

`npm run bundle` copies the website at the repository root into the app first, so **change rates in `index.html` at the repository root**,
then rebuild. Before each Play Store update, raise `versionCode` (and `versionName`) in
`android/app/build.gradle`.

## Signing (upload key)

Release builds are signed with the upload key in `android/upload-key.jks`, using the passwords in
`android/keystore.properties`:

```
storeFile=upload-key.jks
storePassword=...
keyAlias=upload
keyPassword=...
```

Both files are **git-ignored on purpose – never commit them**. Keep a backup somewhere safe
(Google Drive, a pendrive). With Play App Signing turned on (the default), Google holds the real
app-signing key, so if the upload key is ever lost it can be reset from Play Console.

## Publish on Google Play

1. Create a Google Play Developer account at https://play.google.com/console (one-time US$25).
   New personal accounts must run a closed test with at least 12 testers for 14 days before
   production; an organisation account (needs a D-U-N-S number) skips that.
2. **Create app** → name "Brahmaas Digital Flex", App, Free.
3. Fill **App content**: privacy policy URL, ads (none), data safety, content rating, target
   audience – answers are in `store/listing.md`.
4. **Main store listing**: text and graphics from `store/`.
5. **Testing → Closed testing** (or Production): create a release, upload `app-release.aab`,
   roll out.
