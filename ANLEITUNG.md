# HTL KI-Konstruktion 3.0 · Bedienung

## Installation
Windows x64 mit lokal installiertem und aktiviertem Autodesk Inventor 2026, metrischen Vorlagen und STEP- und STL-Übersetzern verwenden. Inventor zuerst starten und Einrichtungsdialoge abschließen. Die portable EXE direkt starten oder das Setup ohne Administratorrechte für das aktuelle Konto installieren. Die Dateien sind nicht digital signiert. SHA256 vor dem Start mit Get-FileHash vergleichen. Die Baugruppenfunktion benötigt weder API-Schlüssel noch Internet.

## Erste Baugruppe
1. Neuer Chat → Baugruppe. Beispiel „Koordinatentisch 160 × 90 × 40 mm“ senden. Die Werte sind Verfahrwege X, Y und Z in Millimetern, keine Außenmaße. Ganze Zahlen von 20 bis 500 für X und Y, Z optional von 0 bis 500. Das Unterrichtsmodell verwendet vordefinierte Führungen und Bohrungen.
2. Inventor während der Berechnung nicht bedienen. Stopp beendet den Auftrag am nächsten sicheren Arbeitsschritt. Erst nach Prüfung erscheinen die Dateilinks.
3. Inventor öffnet Baugruppe.iam mit Unterbaugruppen G0.iam usw. und parametrischen P0.ipt usw. Den gesamten Projektordner zusammenhalten. STEP enthält den Ausgangszustand. Stückliste öffnet die UTF-8-CSV mit Semikolon. Projekt zeigt den Ordner mit Projekt.htla und verification.json.
4. Für eigene Konstruktionen Projekt.htla kopieren, bearbeiten und als einzelne Datei in den Chat ziehen. Die JSON-Datei enthält version 1, name, travel in mm, parts mit vollständigen Bauteilplänen sowie groups. Jede Gruppe enthält name, axes und items. Ein Eintrag {"part":0,"xyz":[0,0,0]} setzt den ersten Teiletyp an den Ursprung. Positionen sind absolute mm-Werte bei Nullstellung. axes ist leer für das Gestell oder X, Y, Z, XY, XZ, YZ oder XYZ für gemeinsam verschobene Teile. Bis 32 Typen, 12 Gruppen, 150 Instanzen und 220 Merkmale. Keine Skripte oder externen Dateipfade im Plan. Jede Ausführung erstellt einen neuen Ordner.
5. Die Baugruppe ist ein positioniertes Modell mit fixierten Vorkommen. Das Programm prüft die Einzelkörper, gespeicherte Zuordnung, Positionen und Kollisionen an den Eckpunkten und neun Zwischenpunkten der Diagonalen. Keine kontinuierliche Kollisionsgarantie, dynamische Simulation oder Fertigungsfreigabe. Die Schieber verändern nur die Vorschau. Keine Drehgelenke, frei gelösten Gelenkbedingungen oder automatische Montage aus beliebigen Fotos.

## Digitaler Zwilling
Modell ziehen zum Drehen, Mausrad zum Zoomen. Schieber ohne Datenquelle simulieren den Verfahrweg. Messdatei verbinden liest eine lokale CSV einmal pro Sekunde. Der Datenlieferant schreibt UTF-8, vorzugsweise per atomarem Dateiaustausch. Er muss die Achsen gegenüber dem Nullpunkt in mm kalibrieren. Kopfzeile und Beispielzeile

    utc;x_mm;y_mm;z_mm
    2026-01-01T12:00:00+00:00;30;15;8

Den Zeitstempel durch die aktuelle Zeit mit Zeitzone ersetzen. Zeit muss streng steigen. Dateien vor 1 MB rotieren. Die zuletzt gültige Position bleibt bei Fehlern sichtbar. Daten älter als zehn Sekunden, mehr als zwei Sekunden in der Zukunft und Werte außerhalb des Hubs lösen eine Warnung aus. Der Zwilling zeigt den letzten Messpunkt und seine Abweichung von den Sollschiebern. Die einstellbare Toleranz gilt pro Achse, keine Sicherheitsschwelle. Verbindung trennen wechselt zurück zur Simulation. Es werden keine Steuerbefehle gesendet. Die CSV bleibt lokal.

## Datenschutz und Fehlerbehebung
Baugruppen, Messdaten und Prüfberichte verbleiben lokal. Bei KI-Fotoaufträgen werden Eingabe, Kontext und Anhänge an NVIDIA übertragen. Nur freigegebene Bilder verwenden. Schlüssel in der App über NVIDIA verbinden hinterlegen. Vor Weitergabe auch die Eigenschaften nativer CAD-Dateien, absolute Pfade und Protokolle prüfen. Bei Kollision Position und Gruppennummer im Fehlertext prüfen, das Projekt korrigieren und neu einlesen. Bei fehlender Inventor-Verbindung Lizenz, Vorlagen, laufende Dialoge und Installation prüfen. Für technische Dokumentation eines Einzelteils im Chat nach der Konstruktion „FMEA“ senden.
