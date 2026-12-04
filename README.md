# htl-3d-construction-SI

**KI-Konstruktion 3.0.0 für Windows x64** · Unterrichtswerkzeug für Inventor 2026

[Portable EXE herunterladen](https://raw.githubusercontent.com/t7prfnyjt4-source/htl-3d-construction-SI/main/downloads/HTL-KI-Konstruktion.exe) · [Setup herunterladen](https://raw.githubusercontent.com/t7prfnyjt4-source/htl-3d-construction-SI/main/downloads/HTL-KI-Konstruktion-Setup-x64.exe) · [Prüfsummen](SHA256.txt)

## In drei Schritten zur Baugruppe

1. **Autodesk Inventor 2026** unter Windows x64 installieren, lizenzieren und einmal öffnen. Die App enthält keine Inventor-Lizenz. Die EXE ist unsigniert. Vor Ausführung die SHA-256-Prüfsumme kontrollieren.
2. KI-Konstruktion starten, **Neuer Chat → Baugruppe** wählen und `Koordinatentisch 160 × 90 × 40 mm` senden. Alternativ die [Projektdatei für den Tandem-Prüfstand](https://raw.githubusercontent.com/t7prfnyjt4-source/htl-3d-construction-SI/main/beispiele/Tandem.htla) lokal speichern und in den Chat ziehen. Für diese Funktionen ist kein KI-Konto nötig.
3. In der 3D-Ansicht drehen, zoomen und die Achsen verschieben. **Messdatei verbinden** lädt aktuelle externe Positionen. **Projekt** öffnet alle Dateien. IAM, Unterbaugruppen und IPT zusammen aufbewahren.

![Digitaler Zwilling mit simulierten Messwerten](Zwilling.png)

[Bedienung und CSV-Format](ANLEITUNG.md) · [Benchmark und Grenzen](BENCHMARK.md) · [Beispielprojekte](beispiele)

### Umfang

Die Baugruppenfunktion erzeugt einen parametrisierbaren Koordinatentisch oder verarbeitet eigene deklarative HTLA-Projekte. Der digitale Zwilling visualisiert drei translatorische Achsen mit einem lokalen Messdatenstrom. Er steuert keine Anlagen. Geprüft werden einzelne Stellungen. Die Software ersetzt keine Sicherheitsprüfung oder Fertigungsfreigabe.

Die optionale Fotoauswertung für einzelne Bauteile verwendet NVIDIA NIM und erfordert einen eigenen API-Schlüssel. Nur freigegebene Inhalte hochladen. Für Dokumentation eines geprüften Einzelteils im Chat `FMEA` senden.
