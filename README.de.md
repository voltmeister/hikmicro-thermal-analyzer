# Thermal Analyzer für HIKMICRO

[English](README.md) · **Deutsch**

Auswertung **radiometrischer JPG-Fotos von HIKMICRO-Wärmebildkameras** im Browser – eine Alternative zum HIKMICRO Analyzer, der nur unter Windows läuft. Funktioniert auf macOS, Windows und Linux. Eine einzige HTML-Datei: keine Installation, kein Server, kein Konto. Die Bilder verlassen deinen Computer nicht.

**[▶ App öffnen](https://voltmeister.github.io/hikmicro-thermal-analyzer/)** (mit Beispielbild) · oder [HTML-Datei herunterladen](https://github.com/voltmeister/hikmicro-thermal-analyzer/releases/latest) und lokal öffnen

![Screenshot](docs/screenshot-de.png)

> **Inoffizielles Tool – nicht mit HIKMICRO verbunden.** Die Messwerte werden aus den im Bild gespeicherten Daten berechnet; kritische Werte an der Kamera prüfen.

## Getestet mit

**HIKMICRO B10** (Firmware V5.5.62) unter macOS mit Chrome.

Andere HIKMICRO-Handkameras, die radiometrische JPGs speichern (z. B. **B20**), nutzen sehr wahrscheinlich dasselbe Dateiformat, sind aber ungetestet. Rückmeldungen mit einer Beispieldatei sind sehr willkommen – als Issue oder Pull Request.

## Erste Schritte

1. Kamera per USB anschließen und an der Kamera **USB Drive** wählen – oder die Fotos von der SD-Karte kopieren.
2. App öffnen und die Fotos (`HM….jpeg`) ins Fenster ziehen – oder **Bilder öffnen** klicken. Gleichzeitig ausgewählte Echtbilder (`HM….VIS.jpeg`) werden automatisch zugeordnet.
3. Mit der Maus über das Bild fahren, um Temperaturen abzulesen; Punkte, Linien und Bereiche setzen.

Keine Kamera zur Hand? In der Online-Version **Beispiel laden** klicken oder die Dateien aus [`samples/`](samples) herunterladen.

Läuft in allen aktuellen Desktop-Browsern (Chrome, Edge, Firefox, Safari). Installation als App und der Beispiel-Knopf funktionieren nur über `https://` (z. B. der Link oben), nicht bei einer lokal geöffneten Datei.

## Funktionen

- **Temperatur unter dem Mauszeiger**, direkt am Cursor angezeigt, für jedes Pixel des Sensors (z. B. 192 × 256).
- **Messungen:** Punkte, Linien mit Profilkurve, Bereiche mit Min/Max/Mittelwert; Hot- und Coldspot werden automatisch markiert.
- **Paletten** (Eisen, Regenbogen, Weiß heiß, Schwarz heiß, Lava, Arktis) und Temperaturskala automatisch oder manuell – nachträglich, unabhängig von der Kameraeinstellung.
- **Emissionsgrad und Umgebungstemperatur (Reflexion)** nachträglich änderbar (Näherung über das Strahlungsgesetz).
- **Echtbild** daneben oder überlagert, mit Zoom und Versatz zum Ausgleich der Parallaxe zwischen den beiden Objektiven.
- **Export:** Temperaturmatrix als CSV, Übersicht aller Bilder und Messungen als CSV, Bericht als PNG (Bild mit Messungen, Farbskala, Echtbild und Kameradaten).
- **Mehrere Bilder** gleichzeitig, nach Aufnahmezeit sortiert, Wechsel mit den Pfeiltasten.
- **Deutsch und Englisch**, Zahlenformat (Komma/Punkt, CSV-Trennzeichen), Hell-/Dunkelmodus.
- Tastatur: `1`–`4` Werkzeuge, `Entf` löscht die ausgewählte Messung, Pfeiltasten wechseln das Bild.

## Wie genau sind die Werte?

Das Tool liest die Sensor-Rohwerte und rechnet sie über die minimale und maximale Temperatur, die die Kamera in der Datei speichert, in °C um. Im Vergleich mit der Kameraanzeige lag die Abweichung bei typischen Motiven (Temperaturspanne bis etwa 15 K) bei **≤ 0,2 °C**. Bei großen Spannen (z. B. Raumtemperatur neben einem 150 °C heißen Bauteil) ist die Umrechnung linear und damit eine Näherung – die Kalibrierdaten der Kamera werden nicht ausgewertet.

Die Korrektur des Emissionsgrads rechnet jedes Pixel mit dem Stefan-Boltzmann-Gesetz um. Auf blankem Metall (niedriger Emissionsgrad) ist das nur eine grobe Schätzung; besser auf Isolierband oder Lack (ε ≈ 0,95) messen.

## Daten und Datenschutz

Die Bilder werden ausschließlich lokal im Browser verarbeitet. Das Tool lädt keine externen Inhalte, setzt keine Cookies und nutzt kein Tracking. Gespeichert werden nur Einstellungen (Sprache, Palette, Ansicht) im Browser (`localStorage`, Schlüssel `hmta.settings`).

Hinweis: HIKMICRO-Fotos enthalten die Seriennummer der Kamera. Die Beispieldatei in `samples/` ist anonymisiert.

## Entwicklung

Alles steckt in [`index.html`](index.html) (HTML, CSS, JavaScript, kein Build-Schritt, keine Abhängigkeiten). [`manifest.webmanifest`](manifest.webmanifest), [`sw.js`](sw.js) und [`icons/`](icons) machen daraus eine installierbare, offline nutzbare App, wenn sie über https ausgeliefert wird.

Dateiformat in Kürze (wie in B10-Dateien vorgefunden): Hinter dem sichtbaren JPEG (nach `FF D9`) folgt ein Block, der mit `HDRI` beginnt. Bei Offset 12/16 stehen Breite und Höhe (uint32 LE), bei Offset 20 die Größe der Rohdaten; ab Offset 44 folgen die Rohwerte als uint16 LE, Zeile für Zeile. Nach den Rohdaten beginnt ein Parameterblock (`HIDR`); relativ zu dessen Anfang: Emissionsgrad bei 160, Luftfeuchte bei 168, reflektierte Temperatur bei 180, Abstand bei 184, Max-/Min-Temperatur des Bildes bei 248/252, Messbereich bei 260/264 (alle float32 LE). Modell, Seriennummer und Firmware folgen als Text.

Fehlermeldungen und Pull Requests sind willkommen – bitte Kameramodell und Firmware-Version angeben, am besten mit Beispieldatei.

## Siehe auch

- [Thermal Live für HIKMICRO](https://github.com/voltmeister/hikmicro-thermal-live) – Livebild, Aufnahme und Zeitraffer der Kamera per USB.

## Lizenz

[MIT](LICENSE) © 2026 Daniel Ettenhuber ([voltmeister.de](https://voltmeister.de/))

„HIKMICRO“ ist eine Marke des jeweiligen Inhabers. Dieses Projekt ist nicht mit HIKMICRO verbunden und wird nicht von HIKMICRO unterstützt.
