# Tremvia

[![Ko-fi](https://img.shields.io/badge/Ko--fi-support-ff5e5b?logo=ko-fi&logoColor=white)](https://ko-fi.com/711it)
[![PayPal](https://img.shields.io/badge/PayPal-tip-00457C?logo=paypal&logoColor=white)](https://paypal.me/711IT)

<p align="center">
  <img src="docs/live.png" alt="Live measurement" width="30%">
  <img src="docs/report.png" alt="Analysis report" width="30%">
  <img src="docs/dashboard.png" alt="Comparison dashboard" width="30%">
</p>

*[English](#english) · [Deutsch](#deutsch)*

---

## English

**Tremvia** turns an Android phone into a vibration and noise meter **specifically
for the Midea Portasplit air conditioner**. Lay the phone on the unit, run a guided
test, and Tremvia measures how much the unit shakes and how loud it is across its
fan and compressor states — then lets you compare your Portasplit against others on
a shared dashboard.

It is built for this one model: the guided test, the automatic LAN control, and the
measurement steps are all tailored to the Midea Portasplit and are not meant for
other air conditioners.

The name comes from *tremor* + *via* — "the path through the vibration."

### What you need

- A **Midea Portasplit** air conditioner with the Wi-Fi module set up.
- The AC and your phone on the **same Wi-Fi network** — Tremvia finds the unit on
  the local network and drives it through its states automatically (no cloud, no
  remote control needed).
- An Android phone (see requirements below) that you can lay flat on the indoor
  unit during the test.

### Download & install

1. Download **[Tremvia.apk](Tremvia.apk)**.
2. On your phone, open the file (Files app → Downloads) and tap **Install**.
3. If prompted, allow installation from this source ("unknown sources").
4. Open **Tremvia** and follow the guided test.

**Requirements:** Android 8.0 (API 26) or newer. Grants a microphone permission
(used for the noise measurement); motion sensors need no permission.

### What it measures

- **Vibration** — RMS of the raw accelerometer in mg (milli-m/s²) plus the
  dominant frequency (FFT).
- **Noise** — relative sound level (dBFS) and a live log-frequency spectrogram
  (20 Hz – 15 kHz).
- **Compressor signature** — magnetometer-based, to tell compressor RPM from fan
  speed.

The app guides you through a baseline plus a fan/compressor sweep, shows a live
readout and spectrogram, and can upload the results for comparison.

### Notes

- Sound levels are **uncalibrated** — for relative comparison only. Results depend
  on phone placement and the device's sensors; treat the numbers as indicative.
- This repository contains only the installable app.

### Support development

Tremvia is free and ad-free. If it helps you, a small tip keeps it going:

- ☕ **Ko-fi:** https://ko-fi.com/711it
- 💸 **PayPal:** https://paypal.me/711IT

---

## Deutsch

**Tremvia** macht aus einem Android-Handy ein Mess­gerät für Vibration und Geräusch
**speziell für die Midea Portasplit Klimaanlage**. Lege das Handy auf das Gerät,
starte einen geführten Test, und Tremvia misst, wie stark die Anlage vibriert und
wie laut sie über ihre Lüfter- und Kompressorstufen ist — und lässt dich deine
Portasplit auf einem gemeinsamen Dashboard mit anderen vergleichen.

Die App ist genau für dieses eine Modell gemacht: der geführte Test, die
automatische LAN-Steuerung und die Messschritte sind auf die Midea Portasplit
zugeschnitten und nicht für andere Klimaanlagen gedacht.

Der Name kommt von *tremor* + *via* — „der Weg durch die Schwingung".

### Was du brauchst

- Eine **Midea Portasplit** Klimaanlage mit eingerichtetem **WLAN-Modul**.
- Anlage und Handy im **selben WLAN** — Tremvia findet die Anlage im lokalen Netz
  und steuert sie automatisch durch ihre Stufen (keine Cloud, keine Fernbedienung
  nötig).
- Ein Android-Handy (Voraussetzungen siehe unten), das du während des Tests flach
  auf das Innengerät legen kannst.

### Herunterladen & installieren

1. **[Tremvia.apk](Tremvia.apk)** herunterladen.
2. Am Handy die Datei öffnen (Dateimanager → Download) und auf **Installieren** tippen.
3. Falls gefragt: Installation aus dieser Quelle erlauben („unbekannte Quellen").
4. **Tremvia** öffnen und dem geführten Test folgen.

**Voraussetzungen:** Android 8.0 (API 26) oder neuer. Fragt eine Mikrofon­berechtigung
ab (für die Geräusch­messung); die Bewegungssensoren brauchen keine Berechtigung.

### Was gemessen wird

- **Vibration** — RMS des rohen Beschleunigungssensors in mg (milli-m/s²) plus die
  dominante Frequenz (FFT).
- **Geräusch** — relativer Schallpegel (dBFS) und ein Live-Spektrogramm mit
  logarithmischer Frequenzachse (20 Hz – 15 kHz).
- **Kompressor-Signatur** — über das Magnetometer, um Kompressordrehzahl von der
  Lüfterstufe zu unterscheiden.

Die App führt dich durch eine Grundmessung plus einen Lüfter-/Kompressor-Durchlauf,
zeigt Live-Werte und Spektrogramm und kann die Ergebnisse zum Vergleich hochladen.

### Hinweise

- Schallpegel sind **nicht kalibriert** — nur für den relativen Vergleich. Die
  Ergebnisse hängen von der Platzierung des Handys und seinen Sensoren ab; verstehe
  die Werte als Anhaltspunkt, nicht als absolute Größe.
- Dieses Repository enthält nur die installierbare App.

### Unterstützen

Tremvia ist kostenlos und werbefrei. Wenn es dir hilft, hält ein kleines
Trinkgeld es am Leben:

- ☕ **Ko-fi:** https://ko-fi.com/711it
- 💸 **PayPal:** https://paypal.me/711IT
