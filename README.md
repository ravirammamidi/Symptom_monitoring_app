# Symptom Monitoring

An Android mobile-computing coursework prototype exploring sensor processing, data entry, and local persistence.

## How it works

- Captures a short video and experimentally processes red-channel frame intensities for a heart-rate estimate.
- Samples the phone accelerometer and applies a moving average and peak detection for an experimental respiration estimate.
- Lets the user select and rate symptoms, then saves the ratings and estimates to an on-device SQLite database.

The project uses Java, Android SDK 31 (minimum Android 8 / API 26), and SQLite. `Page1` handles sensor/video processing and local database writes, `Page2` handles symptom ratings, and `DBhelper` manages the database.

## Build for academic review

Use Android Studio with Android SDK Platform 31 and JDK 11. The original project uses Android Gradle Plugin 7.0.1 / Gradle 7.0.2.

```sh
bash gradlew assembleDebug testDebugUnitTest
```

This project is not a medical device. Its estimates are unvalidated and must not be relied on for diagnosis, monitoring or clinical decisions. The stored information can be sensitive; use only synthetic test data. Raw symptom ratings, sensor samples, video paths and measurement estimates are no longer printed to logcat by the app's activity code. Android storage/backup rules and physical-device behavior still require review. No public installable release is provided.

For reference only: source code remains available for academic review.
