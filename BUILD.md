# in_mo — build notes

## What this is

`in_mo` is the real InstaEclipse 0.8.2 APK, rebuilt with a clean Apple
Settings-style dark UI, renamed to **in_mo**, with a new dark neon-ghost
app icon. UI / label / icon change only — no functionality changed.

## Source and hashes

| File | Size | SHA256 |
|---|---|---|
| Original InstaEclipse 0.8.2 APK (`InstaEclipse-0.8.2_0_p3bx.apk`) | 15,621,572 bytes | `b1308bdf4edc2956671fe5a0ec04972ba77a25edd51e144072b9b157755d2dc5` |
| AppleUI rebuild (`InstaEclipse-0.8.2-AppleUI.apk`) | 15,805,821 bytes | `fb909d4758e956b2253f252f838ccbbcedd241a0b8e535bfc53c0a7a1b5c13eb` |
| **in_mo rebuild (`in_mo-0.8.2-AppleUI.apk`)** | ~16 MB | `436756d6f488caf1289719372f0b249423142f4f77f4f97c92f020970fba208e` |

- Package: `ps.reso.instaeclipse` — **unchanged**
- Version: `0.8.2` / versionCode `20` — **unchanged**
- Signing certificate SHA-256: `16be684482d0a56390a4761c9b96cd05b974b7c85478c7ec1b2db4abd6c4bc60`
  (same key as the AppleUI rebuild, so in_mo installs over it without
  uninstalling; DN `CN=InstaEclipse, OU=Mod, O=InstaEclipse, C=IN`)

## What changed vs the AppleUI rebuild

1. **App label:** `app_name` changed from `InstaEclipse` to `in_mo` in the
   default `strings.xml` **and** in all 18 locale `strings.xml` files that
   carried their own copy, so the launcher shows `in_mo` in every language.
2. **Home version line:** `home_version_line` changed from
   `InstaEclipse v0.8.2` to `in_mo v0.8.2`.
3. **App icon:** the launcher icon (`ic_launcher`, `ic_launcher_round`,
   and the adaptive-icon foreground `ic_launcher_foreground`) replaced at
   every density (mdpi 48/108, hdpi 72/162, xhdpi 96/216, xxhdpi 144/324,
   xxxhdpi 192/432) with the new dark neon purple/cyan ghost + camera lens
   artwork (`in_mo-icon.png` in this repo). The in-app logo
   (`ic_instagram_logo`, used in the home status card) was replaced with a
   tight crop of the same ghost artwork. Nothing else was touched — all
   preference keys, hooks, and the view-once behaviour are identical.

## How it was built

Decoded the AppleUI rebuild with apktool 2.11.1, applied the label/icon
changes above, rebuilt, re-zipped (`.dex`, `resources.arsc` and `.so`
stored uncompressed, like aapt2/AGP output), zipaligned (`zipalign -c -p 4`
passes), and signed. Working tree kept at `workspace/.build/in_mo`
(repeatable from `workspace/.build/instaeclipse-appleui`).

## Verification (build machine only — NOT run on a device)

- `apksigner verify --verbose`: **Verifies** — APK Signature Scheme **v3:
  true**. v1 and v2 show false: this apksigner (build-tools 34.0.0) strips
  a jarsigner v1 signature when it signs, and adding a v3 signature drops
  the v2 block, so v1+v2+v3 could not be produced with this toolchain.
  This is fine in practice: minSdk is 28 (Android 9), and every device
  that can install this APK supports v3. The previous AppleUI build is
  v3-only the same way.
- `aapt2 dump badging`: package `ps.reso.instaeclipse`, versionCode `20`,
  versionName `0.8.2`, `application-label: 'in_mo'` (default and all
  checked locales).
- Round-trip apktool decode of the built APK: layouts parse, `app_name`
  is `in_mo`, `home_version_line` is `in_mo v0.8.2`, no locale file still
  says `InstaEclipse` for `app_name`, and the new icon webp files are
  present at every density.

## Still to test on a phone (not verified here)

1. Install / re-patch Instagram with in_mo in LSPatch and open it — check
   the home screen, the `in_mo` launcher name, and the new ghost icon.
2. Turn **Unlock View-Once/Twice** and **Download DM Photos & Videos** ON,
   open a view-once photo, tap Instagram's **Save** button — confirm the
   photo saves.
3. Check the Features tab still lists everything and Custom Theme opens
   the theme customizer.

## Release notes

- The APK binary (~16 MB) is **not** stored in this repo — it is
  distributed via the repo's **Releases** page (`in_mo-0.8.2-AppleUI.apk`).
  `in_mo-icon.png` (512×512) is in this repo for the README.
- The GitHub snapshot-push tool only accepts UTF-8 text files, so the
  binary icon PNG and the APK cannot go through that route — they need a
  normal git push / Release upload.
