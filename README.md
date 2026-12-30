# SecForge Cyber Exam Prep

An Android study app for IT and cybersecurity certification practice, written in Kotlin.

## Certification tracks
CompTIA Security+ (SY0-701), A+ (220-1101/1102), Network+ (N10-009), CySA+ (CS0-003), PenTest+ (PT0-002) and Linux+ (XK0-005).

## Features
- **Practice mode** with answer checking, and a timed **exam mode**
- Exam questions selected by each domain's official weighting
- Question types: single choice, multiple response, true/false, ordering, matching and log analysis
- Resume unfinished sessions, bookmark questions and retry missed ones
- History with a score breakdown by domain to show what to study next

## Built with
Kotlin, Jetpack Compose (Material 3), Room, Hilt, kotlinx.serialization, GitHub Actions

## Build
Requirements: JDK 17, the Android SDK (compile SDK 35) and Gradle 8.9. Runs on Android 8.0 (API 26) or newer.

```bash
gradle wrapper --gradle-version 8.9
./gradlew assembleDebug
```

The APK is written to `app/build/outputs/apk/debug/`. GitHub Actions also builds it on every push to `main`.

---
This is an independent study project. It is not affiliated with or endorsed by CompTIA.
