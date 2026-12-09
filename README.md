# in_mo

<img src="in_mo-icon.png" alt="in_mo icon" width="128" />

**in_mo — InstaEclipse 0.8.2 rebuilt with a clean, professional Apple Settings-style UI. UI-only rebuild, all functionality identical.**

in_mo is the real InstaEclipse 0.8.2 APK (`ps.reso.instaeclipse`, v0.8.2 / code 20), rebuilt with a simple, clean home screen — dark grouped cards, green toggles, no big title at the top — and renamed to **in_mo**, with a new cool dark neon-ghost logo.

> Not affiliated with Meta or Instagram. Educational project. See License / Disclaimer below.

## How it works

in_mo is an Xposed module for Instagram. It does not change Instagram itself — it hooks into it at runtime.

1. **Install / patch:** install in_mo, then either enable it in LSPosed / Vector and tick Instagram (rooted), or re-patch Instagram with it in LSPatch (no root, Manager mode).
2. **Open in_mo:** the home screen shows the module status, e.g. `Instagram 457.0.0.55.73 · Module loaded`.
3. **Turn both view-once switches ON:**
   - **Unlock View-Once/Twice** — keeps a view-once photo in the chat
   - **Download DM Photos & Videos** — save with Instagram's Save button
4. **Open a view-once photo in Instagram**, long-press it, tap Instagram's own native **Save** button. The photo downloads to the module folder.
5. That's it — there is no special view-once download row. The photo is rewritten to permanent at parse time, so Instagram treats it like a normal DM photo, while the badge still says view-once.

### Home-screen switches

| Switch | What it does |
|---|---|
| Unlock View-Once/Twice | Keep a view-once photo in the chat |
| Download DM Photos & Videos | Save with Instagram's Save button |
| Bypass Screenshot Detection | No screenshot notification sent |
| Allow Screenshots in DMs | Remove the secure flag |
| Custom Theme | Change Instagram's colours (opens the theme customizer) |
| Hide Notes | Hide the notes tray |

Turn **both** view-once switches on to save a view-once photo. Both are OFF by default.

## Compatibility

| Instagram version | Channel | Notes |
|---|---|---|
| **451.0.0.20.80** | Beta / Alpha | **Recommended for compatibility** — listed version for this build |
| 457.0.0.55.73 | Stable | Version shown as `Module loaded` in the reference screenshot |

- Android 9 and newer.
- Framework: LSPosed / Vector (libxposed) or LSPatch 1.0+.
- **Status:** this UI rebuild was verified on a build machine only (apktool build, zipalign, APK Signature Scheme v3 signing, layouts parse). It has **not** been run on a phone yet — on-device testing is still pending. If a switch does not work after an Instagram update, check the Features tab / logs first.

## Installation

### Rooted, with LSPosed / Vector

1. Install the in_mo APK from Releases.
2. In LSPosed / Vector, enable in_mo and tick Instagram.
3. Force-stop Instagram and reopen it.

### No root, with LSPatch

1. Install the in_mo APK.
2. Install LSPatch (JingMatrix fork).
3. In LSPatch, start a new patch, pick the Instagram APK or installed app, choose **Manager** mode.
4. Install the patched APK, log in, then in LSPatch → Manage → Instagram → Modules, enable in_mo.
5. Force-stop Instagram and reopen it.

## Download

Get the APK from **Releases** on this repo — `in_mo-0.8.2-AppleUI.apk`.

- Source APK: InstaEclipse 0.8.2, SHA256 `b1308bdf4edc2956671fe5a0ec04972ba77a25edd51e144072b9b157755d2dc5`
- in_mo rebuild (`in_mo-0.8.2-AppleUI.apk`): SHA256 `436756d6f488caf1289719372f0b249423142f4f77f4f97c92f020970fba208e`

## License / Disclaimer

in_mo continues InstaEclipse by ReSo7200, via Eclipse 2 (GPL-3.0). The original InstaEclipse code was Apache-2.0. If you distribute a modified build, publish its source under the GPL as well.

This project is independent and educational. Meta and Instagram have nothing to do with it, and it contains no Instagram code or artwork.
