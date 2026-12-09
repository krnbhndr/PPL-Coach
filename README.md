# PPL Coach — Capacitor Android app

Offline push/pull/legs gym guide: day selection, exercise lists, looping vector movement illustrations, sets/reps/rest, form cues, and per-day set-completion tracking saved on the device.

The app is a [Capacitor](https://capacitorjs.com/) wrapper around the self-contained `www/index.html`. The HTML is packaged inside the APK, so the app works fully offline with no internet permission. Workout tracking uses WebView localStorage, which persists across app restarts. The Capacitor shell adds a proper native app icon, a launch splash screen, and a base for native plugins later (e.g. rest-timer notifications).

## Prerequisites
- Node.js 20+ (tested on 22)
- Android Studio (current stable) with Android SDK Platform 36

## Build an APK
1. `npm install`
2. `npx cap sync android` (copies `www/` into the Android project; already committed, so optional unless `www/` changed)
3. Open the `android/` folder in Android Studio, let Gradle sync.
4. Build > Build Bundle(s) / APK(s) > Build APK(s). Debug APK lands at `android/app/build/outputs/apk/debug/app-debug.apk`.
5. Sideload the APK directly, or Build > Generate Signed App Bundle / APK for a release build to share.

App ID is unchanged (`com.example.pplcoach`), matching the previous WebView build.

## Editing the app
All app logic lives in `www/index.html` (single file, inline CSS/JS, embedded GIF illustrations). After changing it, run `npx cap sync android` and rebuild.

## Notes
- No internet permission requested; all content is bundled locally.
- Animations are simple looping illustrations, not photorealistic coaching videos.
- The sample routine is a general beginner/intermediate template. Adjust loads and exercises to your ability and any trainer/clinician guidance.
- Play Store distribution still requires a Google Play Console account ($25 one-time); sideloading the APK is free.
