# Stitchwright_testers

Test builds of **Stitchwright**, which turns a picture into a printable cross-stitch chart (or a plastic canvas chart),
for people trying it before it is released. Builds here are for testing: please tell the owner what you find.

Every build is on the [Releases page](../../releases). Windows builds are tagged `stitchwright-v<number>` and Android
builds are tagged `stitchwright-android-v<number>`. Pick the newest of the kind you need (the page lists newest first).

## Windows (Windows 10 or 11)

1. Open the [Releases page](../../releases) and find the newest release whose tag starts with `stitchwright-v`
   (not `stitchwright-android-v`).
2. Under **Assets**, download `StitchwrightSetup-<number>.exe` (about 110 MB).
3. Double-click it. Stitchwright's own setup window opens; press **Install** (Enter does the same).
   It installs for you only, so it needs **no administrator rights**, and it adds Desktop and Start Menu shortcuts.
4. **"Windows protected your PC" (SmartScreen):** the setup is not code-signed, so Windows may say the publisher is
   unknown. Choose **More info**, then **Run anyway**.
5. The last setup page, **Cloud drives**, is optional: tick the drives you use if you want exports saved there.
   You can change this later in the app.
6. When it finishes, press **Open Stitchwright**.

**Optional check:** each setup has a `.sha256` file beside it. In PowerShell, `Get-FileHash .\StitchwrightSetup-<number>.exe`
should print the same value.

**Updating:** run the newer setup the same way; it replaces the program and keeps your data. Or open Stitchwright and press
**Check for updates** at the foot of the side panel.

**Uninstalling:** close Stitchwright, then use **Uninstall Stitchwright** in the Start Menu or **Settings > Apps**.
Your studio template and accounts stay in `%APPDATA%\Stitchwright`; delete that folder too if you want them gone.

## Android (tablets and phones, Android 7 or later)

1. On the device, open the [Releases page](../../releases) and find the newest release whose tag starts with
   `stitchwright-android-v`.
2. Under **Assets**, download `Stitchwright-<number>.apk`.
3. Open the downloaded file (from your browser's downloads or the Files app). The first time, Android asks you to allow
   installs from that browser or app: allow it, then press **Install**. If Play Protect warns about an unfamiliar app,
   choose **Install anyway**: these are test builds that are not on Google Play.
4. Open **Stitchwright**.

**Updating:** open Stitchwright and press **Check for updates**; **Install now** downloads the newer build, checks it
against its fingerprint (SHA-256) and hands it to Android's installer, which asks you once more. Your patterns and thread
box stay as they are. Every build is signed with the same test key, so updates install over the old one. If you ever
uninstall it first, you lose what it stored on the device.

**Optional check:** `Stitchwright-<number>.apk.sha256` holds the file's fingerprint.

**Not in the Android build yet:** Open in ChartVault, cloud-drive folders, and opening a saved PDF inside the app
(Export saves it; open it in your PDF app).

## Privacy

Check for updates sends one request to this repository's public releases and nothing about you, your charts or your
device. Pictures and charts never leave the device.
