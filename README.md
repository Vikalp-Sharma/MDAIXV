<div align="center">

<img src="App%20Icon.png" width="108" alt="Max App Icon" />

# Max (`MDAIXV`)

**A fast, private, voice-powered mobile companion with ultra-responsive `"Hey Max"` wake detection (from 4 cm close-up to 4 m whispers, with speaker-playback protection), full 4-direction scroll/swipe & repeat gestures, pinch/zoom, pull-to-refresh, auto-rotate toggle, app switching, focused text editing, audible voice replies, live message & balance reading, math & unit conversions, hardware controls, FamPay/UPI shortcuts, camera & QR, calling, cross-app messaging, notes, and game controls.**

[![Latest Release](https://img.shields.io/badge/release-v3-ff6fa5?style=for-the-badge)](https://github.com/Vikalp-Sharma/MDAIXV/releases/tag/v3)
[![Android](https://img.shields.io/badge/Android-8.0%E2%80%9315-3ddc84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/Vikalp-Sharma/MDAIXV/releases/tag/v3)
[![iOS](https://img.shields.io/badge/iOS%2017%2B-Unsigned%20Max.ipa-111111?style=for-the-badge&logo=apple&logoColor=white)](https://github.com/Vikalp-Sharma/MDAIXV/releases/tag/v3)
[![Total Size](https://img.shields.io/badge/Total%20w%2F%20Context-191.25%20MB-6c8cff?style=for-the-badge)](#storage--privacy)

**[Download `Max.apk` & `Max.ipa` (`v3`)](https://github.com/Vikalp-Sharma/MDAIXV/releases/tag/v3)** · [Overview](docs/ARCHITECTURE.md) · [Voice Commands](#voice-commands) · [FAQ](#faq)

</div>

---

## Why Max?

Just say **"Hey Max"** — or tap the floating bunny / Quick Settings tile — and speak naturally. Max uses **strict multi-hop neural wake confirmation** (`2` hops normally, `3` hops during speaker playback), **20th-percentile per-band Mel noise-floor subtraction**, comprehensive **phone-speaker audio detection** (`isMusicActive()` + media/game/alarm/ringtone/VoIP/unknown playback), **single-layer echo cancellation**, and an optional far-field personal voiceprint.

- **Under 200 MB including learning memory** — `Max.apk` (`144.06 MB`) + `45 MiB` learning cap = **`191.25 MB`**. `Max.ipa` (`132.03 MB`) + `45 MiB` = **`179.21 MB`**.
- **Private & safe by design** — zero accounts, zero cloud storage, **zero hardcoded personal contact names**, and **payments always stop on your app's confirmation/PIN screen** (Max never enters a PIN or sends money silently!).
- **Works across your daily apps** — **FamPay/FamApp**, Google Pay, PhonePe, Paytm, BHIM, CRED, Phone/Dialer, WhatsApp, WhatsApp Business, Instagram, Telegram, Threads, Snapchat, Discord, Messenger, Signal, Messages, Gmail, Outlook, YouTube, Spotify, Maps, Zomato, Swiggy, Blinkit, Zepto, Rapido, Meesho, DigiLocker, IRCTC, JioHotstar, JioMart, Minecraft (`mc`), Roblox, and apps you install later.

---

## What's New in `v3` (`versionCode 32` / iOS Build `32`)

- **Audible, Reliable Voice Replies (Zero Ghost Voices, Zero Races)** — fixed silent TTS on real Android devices by skipping uninstalled stub voicepacks (`KEY_FEATURE_NOT_INSTALLED` — filtered **`404`** ghost voices live on Android 14!), adding a `5.0 s` TTS init watchdog with `com.google.android.tts` + installed-engine fallback, removing the blocking pre-speech silent item so speech starts immediately (`0.15–0.4 s` latency!), setting self-TTS mic protection **synchronously** before posting to main thread so wake listening never ducks/steals the audio HAL, stopping chimes before speech starts, adding a `5.5 s` start watchdog + media-volume-0 UI notice, and moving iOS `AVSpeechSynthesizer` speech onto the main thread with an `en-US` fallback.
- **Silenced Google / Gboard Listening Chimes & Silent Notification Channel** — temporarily mutes only unmuted `STREAM_MUSIC`/`STREAM_SYSTEM`/`STREAM_NOTIFICATION` streams across `startListening()` and `stopListening()` (restoring cleanly after `120 ms` in `onReadyForSpeech()`, failsafe timer, `onError()`, `onResults()`, `destroyRecognizer()`, `abortNow()`, `speak()`, and `onDestroy()` — zero stuck muted streams!), removes noisy double-listen retries on silence/no-match, and upgrades to the silent **`maxo_v31_silent`** notification channel (deleting the legacy channel).
- **Direct App Launch, `WRITE_SETTINGS` Permission & Honest Feature Execution** — added **Modify Settings** (`ACTION_MANAGE_WRITE_SETTINGS`) to the Permissions tab for direct hardware brightness (`40% → 102/255`) and auto-rotate (`0`/`1`), enabled direct app launching even when Accessibility is off, added `CATEGORY_APP_CALCULATOR` lookup, returned honest success/failure feedback across timers/alarms/SMS/URLs/camera/volume/call history, and fixed **`stop music`**, **`zoom out`**, **`compose email to <addr>`**, and rotation/media phrasing (`125/125` = **`100.0%`** end-to-end feature accuracy, **`18/18`** live Android 14 checks!).
- **Responsive `"Hey Max"` Wake & Full Gesture Set** — keeps `soup_25` KWS (`440 ms` tail hangover + `smooth2` `2`-hop smoothing + `3`-hop speaker guard), `intent_router_v22` (`0.9980`), `asr_ranker_v22` (`1.0000`), **`119/120` (`99.2%`)** acoustic wake accuracy, and full **`73/73`** actions (4-direction scroll/swipe, repeats, small/big, pinch/zoom, pull-to-refresh, app switch, and focused text editing).
- **Updated Unsigned `Max.ipa` (`build 32`)** — genuine `Mach-O 64-bit arm64` iOS 17+ build with main-thread `.playback`/`.spokenAudio` TTS + `en-US` fallback, `vc 32` routing/autocorrect fixes, and `soup_25` wake core. **Note:** unsigned (`CODE_SIGNING_ALLOWED=NO`) — sideload via AltStore, Sideloadly, or TrollStore.
- **Final Polish (`vc 32`)** — moved routine mic/speech auto-fallbacks out of the user-facing Errors tab so the red gear dot only flags genuine issues, throttled mic-unavailable warnings to 60 s, reset TTS voice-fallback state on successful completion, guarded SFX playback during brief beep suppression, and verified honest browser-failure handling on weather/translate.

---

## Voice Commands

| Category | Try Saying |
|---|---|
| **Scroll, Swipe & Gestures** | *"Scroll left"* · *"Scroll right"* · *"Scroll down 3 times"* · *"Swipe left twice"* · *"Scroll up a lot"* · *"Scroll down a little"* · *"Next page"* · *"Previous page"* · *"Swipe back"* · *"Zoom in"* · *"Zoom out"* · *"Refresh page"* · *"Turn off auto rotate"* · *"Switch app"* · *"Recent apps"* |
| **Text Editing** | *"Select all"* · *"Copy all"* · *"Cut text"* · *"Clear text"* · *"Backspace"* · *"Cursor to start"* · *"Cursor to end"* · *"Paste"* · *"Press enter"* |
| **Balance & FamPay / UPI** | *"What is my balance?"* · *"Read my balance"* · *"Bank balance"* · *"How much money do I have?"* · *"Read FamPay balance"* · *"Open FamPay"* · *"Scan QR in FamPay"* · *"Open FamCard"* · *"Send 50.5 rupees to Rahul on FamPay"* · *"Pay 100 to mom on GPay"* |
| **Read, Reply & Summarize** | *"Read my messages"* · *"Read messages"* · *"Read notifications"* · *"What did Alex say on WhatsApp?"* · *"Summarize my notifications"* · *"Read my emails"* · *"Swipe to reply sounds good"* · *"Clear notifications"* |
| **Math, Units & Utilities** | *"2 + 2"* · *"What is 15% of 2400?"* · *"What is 2 plus 3 times 4?"* · *"What is (2 + 3) * 4?"* · *"Square root of 144"* · *"15% tip on 800"* · *"Split 1200 by 4"* · *"Convert 100°F to C"* · *"How many miles in 5 km?"* · *"Flip a coin"* · *"Roll a dice"* · *"Random number between 1 and 10"* |
| **Alarms, Timers & Time** | *"What's the time?"* · *"What is today's date?"* · *"Set alarm for 7:30 pm"* · *"Wake me up at half past 7 pm"* · *"Remind me to drink water in 10 minutes"* · *"Set a 30 second timer"* |
| **Camera & QR** | *"Take a selfie"* · *"Selfie video"* · *"Take a photo"* · *"Record a video"* · *"Flip camera"* · *"Press shutter"* · *"Camera flash on"* · *"Scan QR code"* |
| **Calling & WhatsApp Calls** | *"Call mom on speaker"* · *"Call Sam on Bluetooth"* · *"Call Alex on phone"* · *"Call mom on WhatsApp"* · *"Video call Alex on WhatsApp"* · *"Hold call"* · *"Resume call"* · *"Press #"* · *"Press *"* · *"Press 1"* · *"Call history"* · *"End call"* · *"Answer call"* · *"Mute call"* · *"Redial"* |
| **Notes, Email & Device** | *"Save a note finish homework"* · *"Read my notes"* · *"Delete last note"* · *"Email Bob hello"* · *"Check storage"* · *"What is my battery?"* · *"Hearing check"* · *"Am I on Wi-Fi?"* · *"Turn on flashlight"* · *"Decrease brightness"* · *"Volume half"* · *"Take a screenshot"* · *"Lock screen"* · *"Stop"* |
| **Message (Any App)** | *"Hey Max, send Alex hello"* · *"Message Alex on WhatsApp that I am busy"* · *"DM Priya on Instagram hello"* · *"Message Rahul on Telegram on my way"* · *"Message Aman on Threads hi"* |
| **Share Reels, Vids & Memes** | *"Send this reel to Alex on insta"* · *"Share this video from YT to Sam on WhatsApp"* · *"Send this meme from insta to Aman on Telegram"* |
| **Daily Tools & Games** | *"Open stopwatch"* · *"What is the weather in Delhi?"* · *"Translate hello to Hindi"* · *"Open calculator"* · *"Open calendar"* · *"Open dialpad"* · *"Find me directions to airport"* · *"Open mc and mine block"* · *"Retry"* · *"Skip ad"* |
| **Voice Lock & Security** | *"Learn my voice"* · *"Forget my voice"* · *"Scan for fake apps"* · *"Delete virus app"* |

---

## Quick Install

### Android (`Max.apk`)
1. Download **`Max.apk`** from the **[`v3` Release](https://github.com/Vikalp-Sharma/MDAIXV/releases/tag/v3)**.
2. Open the APK on your Android 8.0+ phone and allow **Install unknown apps** if prompted.
3. Launch **Max** and complete the guided permission walkthrough (enable **Notification Access** for messages & balance alerts, and **Modify system settings** for direct brightness control).
4. **Recommended:** say **"learn my voice"** once so Max locks onto your voice even while videos/music play on the phone speaker.
5. *(Optional)* Pull down Quick Settings → **Edit** → drag the **Max** rabbit tile next to Flashlight.

### iOS (`Max.ipa`, Unsigned)
1. Download **`Max.ipa`** from the **[`v3` Release](https://github.com/Vikalp-Sharma/MDAIXV/releases/tag/v3)**.
2. Sideload onto your iPhone/iPad (iOS 17+) using **AltStore**, **Sideloadly**, or **TrollStore** (no Apple Developer certificate is embedded).
3. Grant Microphone, Speech Recognition, and Contacts access, and optionally enable **"Ask Max"** in Apple **Shortcuts / Siri**.

---

## Storage & Privacy

| Slice | Measured (`v3`, `vc 32`) | Limit |
|---|---:|---:|
| **`Max.apk` Install Download (Android)** | **`144.06 MB`** (`137.39 MiB`) | ≤ `190 MiB` |
| **Android App UI & Native Code (3 ABIs)** | **`5.68 MiB`** (`5,954,606 B`) | ≤ `10 MiB` |
| **`Max.ipa` Install Download (iOS, unsigned)** | **`132.03 MB`** (`125.91 MiB`) | ≤ `190 MiB` |
| **Private Adaptive Learning Cap** | **`45.00 MiB`** (`47,185,920 B`) | `45 MiB` cap |
| **Combined Total (Android APK + Context)** | **`191.25 MB`** (`182.39 MiB`) | **< `200 MB`** |
| **Combined Total (iOS IPA + Context)** | **`179.21 MB`** (`170.91 MiB`) | **< `200 MB`** |

Source code, training datasets, and proprietary model assets are kept private; this repository distributes official compiled releases and documentation only.

---

## License

Copyright © 2026 Vikalp Sharma. See [LICENSE](LICENSE).
Source code, training datasets, and proprietary model assets are kept private; this public repository distributes official compiled releases and documentation only.
