# ComPrioz 1.0.0 — Android MVP source

Speak. Prioritize. Achieve. | A product of Compsavvy Solutions

Package: `com.compsavvy.comprioz`. Native Java Android app, no WebView and no third-party library dependencies. The company logo is included in Settings and the generated CP/checkmark app icon is the launcher image.

## Build on Windows / Android Studio
1. Install Android Studio, JDK 17 (or use Android Studio's embedded JDK), and Android SDK Platform 35 and Build Tools 35.0.0.
2. Extract the ZIP. Open the `ComPrioz` folder containing `settings.gradle` in Android Studio. Allow Gradle sync and download the Android Gradle Plugin 8.7.3. Use Gradle 8.9. This source archive does not contain a Gradle wrapper JAR or Android SDK.
3. Connect an Android 8+ device or start an emulator. Press Run to test the app.
4. Build > Generate App Bundles or APKs > Generate APKs (menu wording varies by IDE release). Debug APK path: `app/build/outputs/apk/debug/app-debug.apk`. If using installed Gradle 8.9, run `gradle :app:assembleDebug` from the project directory.
5. For public distribution use Build > Generate Signed App Bundle or APK > APK, create or choose YOUR release keystore, and build the release variant. Keep signing keys private and backed up. Do not distribute debug builds as production releases. Share the signed APK via a secure HTTPS link or file sharing. Recipients can allow installation from the trusted source in Android settings, without disabling security protections. Keep the same package name and release key for future updates.

## Optional GitHub build
Upload the extracted project contents to a private GitHub repository (including `.github/workflows/android.yml`). Run **Build ComPrioz Android** from the Actions tab. The workflow installs SDK 35 and Gradle 8.9, runs the parser tests and builds a debug APK, then uploads it as an artifact. GitHub usage/quotas may apply. This workflow has not been executed in this environment.

## Implemented in this MVP source
- Native dashboard with today's progress, priority counts and next three recommended tasks.
- Add, edit, delete, complete and reopen tasks; category/workspace text, notes, deadline, five priority levels, sorting and filtering, search, bulk text tasks and Android text sharing into the app.
- Voice entry through the installed Android speech-recognition activity with 19 language choices (including device default), editable transcription and conservative local parser. Recognition language availability depends on the installed provider and device; internet may be required. Basic English priority/time parsing, Marathi/Hindi priority and relative day words, Unicode numeric normalization. A date without an explicit AM/PM time defaults to 6 PM. Hindi `kal` is interpreted as tomorrow for task creation; confirm the draft. The parser preserves the original transcript as the task title. No cloud AI integration.
- Schedule agenda, automatic top-three priority suggestion (does not reschedule tasks), deadline notifications using inexact AlarmManager, rescheduling after boot. Notification permission is required on Android 13+. Force-stop, denied permissions, Doze and vendor battery policies can delay/prevent reminders. No exact-alarm permission is requested.
- Completion XP, one on-time bonus per completed task, badges and levels; reopening removes XP so completion cannot accumulate repeated points. Reports derive from current tasks, not an immutable activity history; deletion removes task history and XP.
- Day/week/month/year/all-time completion summaries, CSV export, plain-text report sharing, local JSON backup and replace-on-restore with confirmation. JSON/CSV files are not encrypted; store them securely.
- Focus countdown, light/dark dashboard theme, personal name and voice-language preferences. Focus countdown is shown while app is open; no background completion notification.
- All core task functions use local SharedPreferences JSON storage; no login, analytics, advertising or custom server. The speech provider has its own privacy policy.

## Not yet implemented
Cloud AI, automatic recognition of every language, multi-task voice splitting, recurring tasks, full time blocking, Google Calendar sync, attachments, OCR, notifications before the deadline by priority, PDF/XLSX export, encrypted backups, biometric lock, team collaboration, cloud sync, automated update service, full accessibility audit, Play Store publishing and signed production APK. These are next-phase features, not dummy buttons. Trademark clearance remains pending.

## Verification status
The standalone Java voice parser was compiled and tested with the seven cases in `tests/VoiceParserTest.java`. The Android SDK and Gradle are not available in the creation environment, and network downloads are blocked. Therefore the Android source has NOT been compiled, installed or device-tested here. No APK or release signing key is supplied. The first Android Studio/CI build and on-device test are required before distribution.

## Manual acceptance test after building
1. Install on an Android 8+ phone; verify launcher icon, dashboard, light/dark settings and empty states.
2. Add a task, choose priority and a future deadline, edit, search, filter, complete, reopen and delete. Check XP is awarded once and reversed upon reopen.
3. Test voice entry with English, Marathi and Hindi, including denied/unsupported speech service. Confirm transcript and deadline before saving.
4. Schedule a near-future reminder, grant notification permission, leave the app, and confirm delivery (timing may be inexact). Restart device and check rescheduling.
5. Verify agenda order and day/week/month/year report figures. Export CSV and JSON, restore after confirmation, and validate persistence after restart.
6. Start a focus timer; test rotation, navigation, stop and session completion. Check layout on small and large devices, large font settings and Android 15 edge-to-edge behavior.
7. Test install/update using the same signing key on a spare phone before public release.
