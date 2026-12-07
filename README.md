# Musiligt

<img src="assets/logo.png" width="96" alt="Musiligt logo">

Offline music player for Android (WebView UI + native playback service).
Plays the songs already on your phone. No account, no sign in, no internet needed.

- Package: `com.musiligt.app`
- Min SDK 21, target SDK 33
- Theme: **Lumina Sonic** ("The Sonic Sculpture"): soft white/gray surfaces (`#F9F9F9`, `#F3F3F4`, `#FFFFFF`), ink `#1A1C1C`, neumorphic dual shadows, glass floating dock, black radial-gradient buttons. Fonts: Manrope (headlines) + Inter (body), both bundled for offline use.

## Permissions
- Audio library access (`READ_MEDIA_AUDIO` / `READ_EXTERNAL_STORAGE`) is requested on first launch.
- Notification permission (`POST_NOTIFICATIONS`, Android 13+) is requested the first time you play a song. Denying it does not stop playback; only the player notification is hidden.

## Install
Download the APK from the Releases page and open it on your phone (allow "Install unknown apps" for your file manager if asked).
If an older build is installed, uninstall it first (the signing key changed).

## Project layout
- `decompiled/assets/www/index.html` – whole UI (HTML, CSS, JS). Design tokens are CSS variables at the top (`--bg`, `--low`, `--card`, `--ink`, `--sh`, `--cta`).
- `decompiled/assets/www/fonts/` – Inter and Manrope `.woff2` files.
- `decompiled/smali/com/musiligt/app/` – native code (player service, bridge, engine).
- `decompiled/res/values/colors.xml`, `decompiled/res/values-v22/styles.xml` – window, status bar and navigation bar colors.

## Build
Needs [apktool](https://apktool.org/) and Android build-tools (`zipalign`, `apksigner`).
The app targets SDK 33, so the APK **must** be signed with v2+ signing (v1-only APKs fail with "You can't install the app on your device").
```
apktool b decompiled -o Musiligt-unsigned.apk
zipalign -f -p 4 Musiligt-unsigned.apk Musiligt-aligned.apk
keytool -genkeypair -keystore my.jks -alias musiligt -keyalg RSA -keysize 2048 -validity 10000
apksigner sign --ks my.jks --min-sdk-version 21 --out Musiligt.apk Musiligt-aligned.apk
apksigner verify -v Musiligt.apk
```
Alternatively `java -jar uber-apk-signer.jar -a Musiligt-unsigned.apk` does align + sign in one step.

Never commit your keystore (`.jks` / `.keystore` / `.p12`); it is already in `.gitignore`.
