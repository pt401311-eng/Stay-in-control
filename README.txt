STAY IN CONTROL — VERSION 3.0
================================

This package is an installable Progressive Web App (PWA), designed for Android Chrome.

INSTALL ON ANDROID
1. Upload the complete folder to a static HTTPS host (for example, your own web hosting).
2. Open the hosted address in Chrome on Android.
3. Tap the three-dot menu > Install app (or Add to Home screen).
4. Open the installed app.

IMPORTANT
- A PWA must be served from HTTPS (or localhost) for service workers and installability. Opening index.html directly from Downloads will not install it as a PWA.
- This package is not a compiled APK. A native APK requires an Android build environment and signing.
- Offline caching is provided after the first successful load.
- Data is stored in browser localStorage on the device. It is not synced or encrypted.
- PIN lock is a convenience lock only, not cryptographic protection. Do not rely on it to protect highly sensitive data.
- Daily reminders use browser notifications and a timer while the app is open. Android may suspend background tabs, so delivery at an exact time is not guaranteed. Reliable closed-app scheduled notifications require a native Android app or a push-notification service.
- Export CSV periodically if you want a backup.

FEATURES
- Urge/arousal, masturbation, pornography and managed-urge records
- Trigger and intensity tracking
- Weekly and rolling 30-day summaries
- Personal weekly target
- 10-minute reset protocol and direct motivational prompts
- CSV export and local data deletion
- PIN convenience lock
- Installable, offline-capable PWA shell
