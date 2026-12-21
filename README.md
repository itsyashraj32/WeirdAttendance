# Weird Attendance

**Debug prerelease for testing only · Android 13 or newer**

[Download the debug APK](https://github.com/itsyashraj32/WeirdAttendance/releases/download/v1.0-debug/WeirdAttendance-1.0-debug.apk) · [Download the Android Studio source](WeirdAttendance-source.zip)

Weird Attendance is a Kotlin and Jetpack Compose prototype for an academic dashboard. It includes local storage, attendance models and a school portal client. Some screens, including timetable and tasks, are unfinished.

## Try the preview

Open the APK on a spare Android device or emulator. Android will prompt you to confirm installation. This is a debuggable build signed with a development certificate. Use test data only. Avoid entering real school credentials. A future release with a different signing key may require uninstalling the preview, which clears its local data.

SHA-256 for the debug APK

`e81a5a0d1ff27505949a699f31819b1582529215c4a87c6899ca503a7358ba3a`

## Build from source

Extract the ZIP and open the folder containing `settings.gradle.kts` in Android Studio. Install Android SDK 36.1, sync Gradle, and run on Android 13+.

```sh
chmod +x gradlew
./gradlew :app:assembleDebug :app:testDebugUnitTest
```

## Privacy and testing

Login failures no longer dump raw portal responses, passwords, or session cookies. Credential preferences are excluded from Android backup and device transfer. No live school login or end-to-end attendance sync was tested. The separate Python helper requires its own dependencies and authorized test credentials. Keep local configuration and any captured data out of Git.

## License

Yashraj Singh’s original code is available under the [MIT License](LICENSE). You may use, modify, redistribute, and sell it. Keep the copyright and license notice with copies or substantial portions of the code. Third-party components retain their own licenses.
