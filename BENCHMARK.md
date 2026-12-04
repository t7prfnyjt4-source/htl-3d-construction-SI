# Prüfprotokoll · Windows x64 · 3.1.0

## Geprüft mit Version 3.1.0

- 97 Anwendungstests und 9 Benchmarktests bestanden.
- Das installierte Programm erzeugte nacheinander eine Platte und eine Buchse. Inventor 2026 öffnete beide Modelle und Zeichnungen erneut. Die Markdown-Berichte enthielten IPT, IDW, STEP und PDF.
- Die automatische Fensteraufteilung wurde während eines CAD-Auftrags geprüft. Der NVIDIA-Bildtest mit Werkzeugaufruf lieferte Tokenwerte. Das Archiv der Beispielnotizen enthielt zwei lesbare Markdown-Dateien.
- Das Setup enthielt die gleiche EXE wie der portable Download und eine lokale Anleitung.
- Der ältere RangeBox-Messweg wurde auf Inventor 2026 erzwungen und mit einem Bogenprofil getestet. Bei der Versionssuche werden Registrierungen ab 2016 berücksichtigt. Andere Inventor-Versionen sind nicht praktisch bestätigt.

## Frühere Baugruppentests · Version 3.0.0

Die folgenden Ergebnisse stammen aus dem Testlauf für 3.0.0. Die vollständigen Baugruppenläufe wurden für 3.1.0 nicht wiederholt.


### Testaufbau

Ausführung des Windows-Programms mit dem lokalen CLI-Harness und Inventor 2026. Es wurden parametrische Bauteilpläne erzeugt, IPT gespeichert und wieder geöffnet, Teile gruppiert, Unterbaugruppen platziert und die Hauptbaugruppe erneut geöffnet. Anschließend erfolgten STEP-Export, Stellungsprüfung und Stücklistenabgleich.

| Test | IPT-Typen | Vorkommen | Unterbaugruppen | Stellungen | STEP-Volumenkörper |
|---|---:|---:|---:|---:|---:|
| Koordinatentisch | 13 | 48 | 4 | 17 | 48 |
| Tandem-Prüfstand | 14 | 97 | 9 | 17 | 97 |

Beide Modelle verwenden dieselbe Familie von Führungen. Der Tandem-Prüfstand koppelt zwei Stationen auf einem gemeinsamen Fundament. Die 17 Prüflagen sind die acht Eckpunkte und neun Zwischenpunkte der Raumdiagonale. Inventor meldete dort keine Interferenzen. Das Programm fixiert die Baugruppen in der Ausgangsstellung und verschiebt sie während der Prüfung temporär.

### Was die interne Stufe 10/10 bedeutet

Der Tandemtest deckt zehn selbst definierte Prüfpunkte ab. Das ist keine externe Einstufung der mechanischen Schwierigkeit.

1. Mehr als 90 Vorkommen und mindestens zehn Teiletypen
2. Mehrstufige Bauteile mit Bohrmustern und Absätzen
3. Wiederverwendung identischer Teile
4. Mindestens acht native Unterbaugruppen
5. Drei gekoppelte translatorische Achsen
6. Erneutes Öffnen und Zuordnen der gespeicherten Referenzen
7. Stücklistenabgleich über alle Vorkommen
8. Kollisionsanalyse in mindestens 17 Stellungen
9. Unabhängiger STEP-Import mit Open Cascade und Vergleich jedes Körpers
10. Messdatenwechsel, Grenzwertfehler, Unterbrechung und Wiederanlauf im Desktop-Fenster

Der STEP-Abgleich prüfte Gültigkeit, Lage der sechs Außenbegrenzungen mit maximal 0,01 mm Abweichungsnorm sowie Einzelvolumen mit weniger als 0,01 mm³ Abweichung gegen die Eingabepläne. Maximaler gemessener Volumenfehler unter 0,000001 mm³. Es gab keinen unabhängigen Nachbau des Mechanismus und keine vollständige Flächenidentitätsprüfung.

### Gegenproben

- Zwei Würfel mit je 20 mm Kantenlänge. Die Startstellung ist kollisionsfrei. Am Hubende überlappen sie um 5 mm. Inventor meldete 2.000 mm³ Überschneidung, der Harness bestätigte die verweigerte Freigabe.
- Mit beiden Modellen wurde eine synthetische CSV-Messquelle verbunden. Die Oberfläche aktualisierte die Position, erkannte Sollabweichung, veraltete Messungen und Überhub und erholte sich nach einem gültigen Messwert. Keine physische Maschine angeschlossen.
- 93 Anwendungstests und 9 Benchmarktests bestanden. Die isolierte Testinstallation enthielt die bytegleiche EXE und die Anleitung. Ein unzulässiger Verfahrweg wurde abgelehnt.

### Einsatzgrenzen

Die Tests belegen die beschriebenen Fälle auf einem Windows-System. Keine unabhängige Produktionszertifizierung, keine Langzeit- oder Hardwarevalidierung. Zwischenpositionen, Reibung, Materialfestigkeit und Getriebedynamik sind nicht abgedeckt. Die Baugruppenpläne enthalten weder Motorsteuerung noch eine Funktions- oder Sicherheitsfreigabe. Die CAD-Dateien verbleiben beim Anwender.
