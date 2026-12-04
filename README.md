# SpendTracker releases

SpendTracker is a private expense tracker for Android 8.0 and newer. Your records stay on your phone: no account, no
ads, no analytics. This repository holds the signed app files, not the source code.

This version uses the internet only to fetch its own updates and notices from this repository. Nothing about you or
your records is sent. As with any download, GitHub sees your internet address.

## Install
1. On your phone, open [the latest release](../../releases/latest) and download the file ending in `.apk`.
2. Open the downloaded file. Android will ask you to let your browser or file app install apps. Allow it for this
   install; you can switch it off again afterwards.
3. Tap **Install**.

## Warnings you may see
Android is careful with apps that do not come from the Play Store.
- **Play Protect may ask to scan the app, or warn about it.** SpendTracker is new to Google. If you are not sure, do
  not install it.
- **Payment detection is optional.** It needs notification access, and Android's warning for that is broad. The app
  only reads notifications to find payments, and saves nothing until you confirm. Everything else works without this access.
- **"Restricted setting".** On newer Android versions, notification access may be blocked for apps installed this way.
  Android's own advice is not to allow restricted settings unless you trust the developer
  ([Android Help](https://support.google.com/android/answer/12623953), which also shows how to allow it).
  You can skip detection and add payments yourself.

## Check the download (optional)
Each release has a `.sha256` file. On a computer: `shasum -a 256 -c <file>.sha256`.

Releases are signed with the same key every time. Certificate SHA-256:
`33c8fec5cd360d07f0dd433e1e1fdecb7b88027d1634228a7118b5a963b3309e`

## Updating and removing
The app tells you when a newer version is out, under **Settings → Updates**. Updating keeps your records.
**Uninstalling removes them from the phone**, so export a backup first under **Settings → Backup and restore**.
