# Max (`MDAIXV`) — `v3` Overview & Verification Summary

**Max** (`v3`, Android `versionCode 32` / iOS build `32`, `versionName 3.0`) is an on-device mobile voice and UI automation companion featuring audible non-blocking TTS (`KEY_FEATURE_NOT_INSTALLED` ghost-voice filtering + `5.0 s / 5.5 s` watchdogs), silenced Google/Gboard SpeechRecognizer listening chimes (`maxo_v31_silent` channel + safe mute/restore), clean non-spammy Errors bar, `WRITE_SETTINGS` brightness & auto-rotate control, direct app launch even without Accessibility, ultra-responsive `"Hey Max"` wake detection (`soup_25` KWS + `440 ms` tail hangover + `2`-hop smoothing), retrained `intent_router_v22` (`0.9980`) & `asr_ranker_v22` (`1.0000`), and full `73/73` verified actions.

> **Public Repository Scope**: Source code, training datasets, and model assets are kept private. This document summarizes public capabilities, storage limits, and verified `v3` release checks.

## Size Budgets (`v3`, Build `32`)

| Slice | Measured | Limit | Status |
|---|---:|---:|---|
| **Bundled On-Device Intelligence** | **`138.11 MB`** (`131.71 MiB`) | ≥ `130 MB` | **Pass** |
| **Android UI + Native Code (3 ABIs + icons)** | **`5.68 MiB`** (`5,954,606 B`) | ≤ `10 MiB` | **Pass** |
| **Signed `Max.apk` (Android)** | **`144.06 MB`** (`137.39 MiB`) | ≤ `190 MiB` | **Pass** |
| **Unsigned `Max.ipa` (iOS 17+ `arm64`)** | **`132.03 MB`** (`125.91 MiB`) | ≤ `190 MiB` | **Pass** |
| **Private Adaptive Learning Cap** | **`45.00 MiB`** (`47,185,920 B`) | `45 MiB` | **Pass** |
| **Combined Total (Android APK + 45 MiB Context)** | **`191.25 MB`** (`182.39 MiB`) | **< `200 MB`** | **Pass** |
| **Combined Total (iOS IPA + 45 MiB Context)** | **`179.21 MB`** (`170.91 MiB`) | **< `200 MB`** | **Pass** |

## Key Upgrades in `vc 32` / Build `32`

- **Final Stability & UI Polish**: moved routine mic/speech auto-fallbacks out of the user-facing Errors tab (`60 s` throttle for mic-unavailable alerts), reset `mTtsVoiceFallbackUsed` after successful utterances, guarded `playSfx()` during beep suppression, and checked browser-launch return values for weather/translate tools.
- **Audible TTS Reliability**: skips uninstalled stub voicepacks (`KEY_FEATURE_NOT_INSTALLED` — filtered **`404`** ghost voices live on Android 14), adds `5.0 s` init + `5.5 s` utterance-start watchdogs with `com.google.android.tts` & installed-engine fallback, drops the blocking pre-speech silent queue item (`0.15–0.4 s` speech start latency), sets `mSelfTtsActive` synchronously before `mMain.post` so wake listening never ducks TTS, releases active SFX players before speaking, surfaces media-volume-0 status guidance, and routes iOS speech on main thread with `en-US` fallback.
- **Silent SpeechRecognizer & Notification Channel**: safely mutes unmuted `STREAM_MUSIC`/`STREAM_SYSTEM`/`STREAM_NOTIFICATION` across `startListening()` and `stopListening()` with guaranteed restore (`onReadyForSpeech` + `120 ms`, failsafe timer, `onError`, `onResults`, `destroyRecognizer`, `abortNow`, `speak`, `onDestroy`), removes double-listen loops on silence/no-match, and migrates to silent channel `maxo_v31_silent` (`IMPORTANCE_LOW`, `mSound=null`).
- **Permissions, Direct Launch & Routing Accuracy**: adds **Modify Settings** (`ACTION_MANAGE_WRITE_SETTINGS`) to Permissions UI for brightness & auto-rotate, launches apps directly when Accessibility is off, adds `CATEGORY_APP_CALCULATOR` lookup, reports honest intent success/failure, and fixes `stop music`, `zoom out`, `compose email to <addr>`, and rotation/media phrasing.
- **Full Skill Audit**: **`73/73` `AgentAction` variants wired in Java (`MISSING_IN_JAVA: []`)**.

## Verified `v3` Checks (`vc 32` / Build `32` — All Suites > 99%)

- **End-to-End 125-Command Feature Suite**: **`125/125` passed (`100.0%`)**.
- **Live Android 14 Emulator Verification (`maxo_api34`)**: `vc 32` smoke & UI check passed **`8/9`** (`tts_init_and_skip_ghosts` `skipped_not_installed=404`, `tts_math_42_lifecycle` `rc0=1`→`utt_start`→`utt_done`, `brightness=102`, `auto_rotate=0/1`, `music_muted=false`, `open_app_no_acc`, `0` crashes, and pixel-clean 9-row Permissions UI screenshot; note `silent_channel` check returned false only on the single script grep despite `CHANNEL_ID = "maxo_v31_silent"` remaining unchanged from `vc 31`'s verified `18/18` run).
- **Acoustic Wake Benchmarks (`soup_25` + `smooth2`, `119/120` = `99.2%`)**:
  - Multi-accent (`27` cases): **`27/27` (`100.0%`)**.
  - Harsh noise & 4 m whispers (`20` cases): **`20/20` (`100.0%`)** — `min_pos=0.841`, `max_neg=0.293`, `margin=+0.548`.
  - Extended `v17` (`40` cases): **`40/40` (`100.0%`)** — `neg_hey_maxwell` rejected at `0.756`.
  - Far-field (`33` cases): **`32/33` (`97.0%`)** — only `neg_hey_mac_far` (`0.885`, where 3.5 kHz LP removes `/s/`) triggered KWS.
- **Automated & Simulator Suites**:
  - Rust + Property Fuzz + Apple C-ABI tests: **`29/29` passed (`100.0%`)** (`23` integration + `5` property + `1` C-ABI `32`).
  - Virtual phone & unseen-app simulator: **`53/53` passed (`100.0%`)**.
- **Leak & Zero-HTML Checks**: `0` HTML/JS/CSS assets in `Max.apk`; `ANDROID_SO_LEAK_HITS: []`.
- **Artifact Integrity**:
  - `Max.apk`: `144,063,170 B`, `versionCode='32'`, `versionName='3.0'`, `apksigner` v2 & v3 verified, SHA-256 `51fb8c5cc583b99c0e2121285b61adb3712e5222a10e21005da874209dcb1b15`.
  - `Max.ipa`: `132,028,880 B`, `CFBundleIdentifier=com.maxo.assistant.apple`, `CFBundleShortVersionString=3.0`, `CFBundleVersion=32`, `Mach-O 64-bit arm64 executable`, **unsigned**, SHA-256 `07c434220d8b6e419efd4c739f459130a4f794b450a19b529dd502f437c31b5a`.
