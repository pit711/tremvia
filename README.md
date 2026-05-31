# Tremvia

**Tremvia** turns an Android phone into a vibration and noise meter for air
conditioners. Lay the phone on the unit, run a guided test, and Tremvia measures
how much the unit shakes and how loud it is across its fan and compressor states —
then lets you compare your AC against others on a shared dashboard.

The name comes from *tremor* + *via* — "the path through the vibration."

## Download & install

1. Download **[Tremvia.apk](Tremvia.apk)**.
2. On your phone, open the file (Files app → Downloads) and tap **Install**.
3. If prompted, allow installation from this source ("unknown sources").
4. Open **Tremvia** and follow the guided test.

**Requirements:** Android 8.0 (API 26) or newer. Grants a microphone permission
(used for the noise measurement); motion sensors need no permission.

## What it measures

- **Vibration** — RMS of the raw accelerometer in mg (milli-m/s²) plus the
  dominant frequency (FFT).
- **Noise** — relative sound level (dBFS) and a live log-frequency spectrogram
  (20 Hz – 15 kHz).
- **Compressor signature** — magnetometer-based, to tell compressor RPM from fan
  speed.

The app guides you through a baseline plus a fan/compressor sweep, shows a live
readout and spectrogram, and can upload the results for comparison.

## Notes

- Sound levels are **uncalibrated** — for relative comparison only. Results depend
  on phone placement and the device's sensors; treat the numbers as indicative.
- This repository contains only the installable app. 
