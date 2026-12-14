# TTN AkkuCheck

[Download the signed Android APK · Version 1.9](https://github.com/starbase64/TTN-AkkuCheck/raw/refs/heads/main/downloads/TTN-AkkuCheck-1.9.apk)

## Deutsch

TTN AkkuCheck erklärt den Akkuverbrauch deines Android-Geräts. Die App wertet Fehlerberichte direkt auf dem Handy aus. Du siehst unter anderem die Zeit ohne Ladegerät, die Bildschirmzeit und den geschätzten Verbrauch von Apps und Gerätefunktionen.

1. Lade die APK auf ein Gerät mit Android 10 oder neuer und öffne sie zur Installation.
2. Erstelle in den Android-Entwickleroptionen einen Fehlerbericht. Tippe auf die Benachrichtigung, sobald er fertig ist, und teile ihn mit TTN AkkuCheck. Die geteilte Datei wird in Downloads gespeichert.
3. Alternativ kannst du in der App eine vorhandene Berichts-ZIP oder eine batterystats-Textdatei öffnen. Unter den technischen Details findest du die Einzelwerte.

Die App übernimmt Hell- und Dunkelmodus vom System. Bei deutscher Systemsprache erscheint sie auf Deutsch, sonst auf Englisch. Der geschätzte Verbrauch in mAh beschreibt den Berichtszeitraum und erlaubt keine Aussage zur verbleibenden Akkukapazität.

## English

TTN AkkuCheck explains battery usage on Android 10 and later. Download and open the APK above to install it. In Android Developer options, select **Take bug report**. When the report is ready, share it with TTN AkkuCheck. The app saves the shared file to Downloads and analyzes it on your device. You can also open an existing bug report ZIP or a batterystats text file from within the app.

Review time on battery, screen-on time and estimated consumption by app or device feature. Expand the technical details or compare two saved reports. Consumption estimates describe charge used during the reporting period. They do not measure battery health. The interface follows the system theme and uses German on German-language devices and English elsewhere.

## Build

Open the project root in Android Studio with Android SDK 35 installed, sync the Gradle project and build the app module.

## Version 1.5

Wachzeit, Systemschlaf und Displayaktivierungen werden angezeigt, sofern erfasst. Zwei vollständige Berichte können nach Aufnahmezeit und Akkustand verglichen werden. Eine Kurzfassung lässt sich über Android teilen.

View awake time, sleep time and screen activations when recorded, compare charge levels across two timestamped bug reports, and share a plain-text summary.

## Version 1.6

Zeitanteile, Verbrauchsrangliste und Akkukurve bei vorhandenen Verlaufsdaten. Die Entwickleroptionen lassen sich direkt aus der App öffnen.

View usage charts and a charge-level trend when the report includes history. Open Developer options from the app to take a bug report.

## Version 1.7

Der Import erkennt referenzierte Hauptdateien und eine zusätzliche ZIP-Ebene in Herstellerarchiven. Bei ausgeschalteten Entwickleroptionen zeigt die App eine Anleitung für das Gerät.

The importer follows main-entry pointers and supports one nested ZIP layer. When Developer options are disabled, the app explains how to enable them on the device.

## Version 1.8

Display- und Stromphasen unter der Akkukurve, Intervallauswahl per Antippen zweier Messpunkte und CSV-Export. Für Ereignisse in älteren Auswertungen den Originalbericht erneut importieren.

View screen and external power states along the battery timeline. Tap two points to compare them or export the whole report to CSV. State columns use 1 (on/connected), 0 (off/disconnected), and blank (unknown). Times in the CSV are milliseconds since the start of recorded history.

## Version 1.9

Die Akkukurve erscheint direkt oben. Fehlen Zeitreihendaten, lässt sich die Intervallauswahl mit einer gekennzeichneten Beispielkurve ausprobieren.

The battery timeline is shown at the top. An optional simulated example demonstrates interval selection when a report has no usable history.
