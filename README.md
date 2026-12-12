AI Ai AI made i did not make any of this code!


[README.md](https://github.com/user-attachments/files/36253244/README.md)
# DiscSpeed-app


# Disc Speed (Android)

A small Android app that estimates average disc speed from two audio events:

1. the snap at release;
2. the impact at a known distance.

It records 8 seconds of mono microphone audio, detects sharp RMS-amplitude events, preselects the first two events, and calculates speed. The detected event timestamps remain editable so a person can correct a false detection.

## Open and run

1. Open this folder (`disc-speed-android`) in Android Studio.
2. Allow Gradle sync to download the configured Gradle and Android Gradle Plugin versions.
3. Install Android SDK Platform 35 if Android Studio asks for it.
4. Connect your Android phone with USB debugging enabled and press **Run**.
5. Grant microphone permission when the app asks.

The project uses JDK 17, Android Gradle Plugin 8.9.2, Gradle 8.11.1, Kotlin 2.1.20, and minSdk 26. No third-party app libraries are required.

You can also build from a terminal on a machine with the Android SDK installed:

```bash
./gradlew assembleDebug
```

The debug APK is written to `app/build/outputs/apk/debug/app-debug.apk`.

## First test

1. Set the measured release-to-impact distance. The default is 50 feet.
2. Select **At launch point** when the phone is at the throw/release location. Select **Halfway to target** only when the phone is physically halfway between the two points.
3. Press **RECORD THROW · 8 SECONDS**. Throw during the recording.
4. Check the detected sound-event list and the two selected timestamps.
5. Correct the timestamps if the app selected the wrong sounds, then press **RECALCULATE**.

The first two event times are measured from the beginning of the recording. You can type replacement times directly into the release and impact fields.

## Detection tuning

The detector uses 10 ms RMS windows with 5 ms hops. It groups nearby loud windows together so the ring/echo tail of one sharp sound is less likely to count as a second event. The sensitivity default is 15% of the loudest detected RMS window; the slider adjusts it from 8% to 30%.

I checked this detector setting against the two supplied audio examples before packaging the project:

- the raw M4A example produced strong events at approximately 4.210 s and 4.965 s;
- the earlier MP3 example produced strong events at approximately 0.805 s and 1.560 s.

Those are audio-event detections, not an independent validation of the actual throw speed. Different rooms, phones, release sounds, and targets can change the waveform. The manual time fields are included for that reason.

## Calculation and limitations

For a phone at the launch point, the app subtracts the approximate time sound takes to travel from the impact point back to the phone (distance / 343 m/s). For a phone halfway between the endpoints, the launch and impact sound paths are assumed equal, so no propagation correction is applied.

The result is **average speed over the measured distance**, not peak speed. Accuracy depends on correctly identifying the release and impact sounds, measuring the distance, and having the target at the far endpoint. Sound reflections, wind, automatic microphone gain, phone placement, and extra sharp sounds can cause errors. Repeat the test and compare the readings before relying on the number.

Use a safe, padded impact target; do not throw a disc at a person or an unprotected hard surface.
