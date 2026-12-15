# Änderungsprotokoll

## 1.3 – 15.12.2026
- Tägliche Ziele als eigener Bereich auf Heute und Meine Ziele. Wasser-Vorlage, frei definierbare Tagesmengen, Einheiten und Schrittgröße; Abhakziele mit Ziel 1.
- Fortschritt getrennt nach Datum, automatisch null für neue Tage, vergangene Werte über Datumsauswahl verfügbar. Bearbeiten, Löschen/Papierkorb und Sicherung. Bestehende langfristige Ziele bleiben erhalten.

## 1.2.2 – 15.12.2026
- Antippen eines Tages in Monats- und Wochenansicht öffnet sofort eine Tagesliste, gruppiert nach ganztägig, mit Uhrzeit und ohne Uhrzeit. Arbeitszeiten enthalten.
- Einträge direkt bearbeiten, erledigen oder hinzufügen; Rückkehr zur Tagesliste nach Bearbeiten oder Abbrechen. Keine Änderung gespeicherter Nutzerdaten.

## 1.2.1 – 15.12.2026
- Ganztägig-Schalter für Aufgaben, Termine und Routinen; Uhrzeitfelder werden bei Aktivierung ausgeblendet und deaktiviert.
- Ganztägige Einträge und importierte Geburtstage erscheinen ohne Uhrzeit im Kalender, Tagesplan und PDF. Bestehende Einträge ohne Uhrzeit bleiben kompatibel; freie Zeitfenster werden nicht blockiert.

## 1.2 – 15.12.2026
- Jährliche Wiederholung mit Erledigt-Status je Datum, Serienbearbeitung. 29. Februar nur in Schaltjahren.
- Lokaler ICS-Import einfacher jährlich wiederkehrender ganztägiger Termine und VCF-Geburtstage; Vorschau und Duplikatschutz. Komplexe Regeln, zeitgebundene Termine und nicht unterstützte Karten übersprungen. Keine Live-Synchronisation.
- Kategorien bearbeiten/löschen ohne Eintragsverlust; PDF-Datei für Tag, Woche und Monat erzeugen und öffnen/speichern/teilen.

## 1.1 – 15.12.2026
- Vereinfachte Navigation und kürzere Texte; Tagesplan zuerst, Zusatzfunktionen unter Mehr.
- Arbeitszeiten mit Datum, Wochentagen, Beginn/Ende, Pausen, einmalig/täglich/wöchentlich/zweiwöchentlich, optionalem Enddatum und Nachtschichten. Einzelne Schichten auslassen oder Serie bearbeiten/löschen.
- Wochenübersicht mit geplanten Nettostunden, Arbeitszeiten in Tagesplan/Kalender und freien Zeitfenstern. Bestehende Daten und Backup-Format bleiben kompatibel.

## 1.0.4 – 15.12.2026
- Hell/Dunkel/System direkt bei Auswahl anwenden und lokal speichern, unabhängig vom Speichern der restlichen Einstellungen.
- Systemmodus reagiert auf Änderungen der Geräte-Erscheinung; Browser-Themenfarbe wird aktualisiert.
- Zusätzliche Begrenzung nativer Datums- und Zeitfelder. Cache-Version aktualisiert.

## 1.0.3 – 15.12.2026
- Formular-ID über getAttribute statt der durch ein Eingabefeld namens id überschattbaren Eigenschaft auslesen. Speichern von Einträgen, Projekten, Notizen und Zielen korrigiert.
- Einträge explizit validieren; Meldungen direkt im Dialog sichtbar. Bei fehlgeschlagener lokaler Speicherung bleibt der Dialog geöffnet und die Änderung wird zurückgenommen.
- Datums- und Zeitfelder auf kleinen Bildschirmen begrenzt. Cache-Version aktualisiert.

## 1.0.2 – 15.12.2026
- Neues von MS freigegebenes, modernes Kalender-Navigationslogo in Dunkelblau, Weiß und Türkis ersetzt Bergsee-Motiv.
- Aus dem freigegebenen Bild abgeleitete, auf vier Farben reduzierte PNG-Symbole in 192 und 512 Pixeln; Schriftzug separat in der Oberfläche.
- Willkommensseite, Hauptmenü, Apple-Touch-Icon, Manifest und Offline-Cache aktualisiert. Nutzerdaten und Funktionen unverändert.
- Prüfsummen, JavaScript-Syntax und Manifest geprüft; iPad-Praxistest und Live-Deployment-Bestätigung noch offen.

## 1.0.1 – 15.12.2026 (Logo-Update)
- Freigegebenes Logo aus dem ursprünglichen Bild als verkleinerte, komprimierte 192×192-JPEG-Datei eingebunden: Willkommensseite, Menü, Manifest und Apple-Touch-Icon.
- Offline-Cache und Asset-Versionen aktualisiert; lokale Daten unverändert.
- Prüfsumme der Bilddatei und Skriptsyntax geprüft. iPad-Homescreen-Anzeige noch nicht praktisch getestet.

## 1.0 – 15.12.2026 (erste veröffentlichte PWA-Testversion)
- Entwicklung direkt mit ChatGPT und GitHub ohne Codex.
- Responsive Web-App in docs/, Manifest und Service Worker.
- Lokale Ersteinrichtung, Dashboard, Wetterstandort, Tagesplan, Kalender, Aufgaben, einfache Projekte/Ziele/Routine-Einträge, Notizen, Suche, Sicherung und Papierkorb.
- Wetteradapter auf Basis von Ferienhaus Marianne (MET Norway, GeoSphere Austria) plus Ortsauflösung.
- Syntaxprüfung und 12 Logiktests mit simuliertem DOM/Storage erfolgreich. Reale iPad-/Wetter-/Offline-Tests ausstehend.
- Vorläufiges SVG-Icon; freigegebenes Originalbild noch nicht im Repo.
- GitHub Pages nach Freigabe und Umstellung auf Public erfolgreich veröffentlicht.
- Weitere Anforderungen bleiben im Pflichtenheft. Keine native App/IPA erstellt.


## 2026-12-15 – Konzeptstand (unveröffentlicht)
- Name, Slogan, Logoentwurf, Farben und Entwicklerkennzeichnung festgelegt.
- Ersteinrichtung mit Name und manuellem Wetterstandort definiert.
- Hauptfunktionen, 14 Erweiterungen und 11 letzte Ergänzungen im Pflichtenheft dokumentiert.
- Technische Vorschläge, Abnahmekriterien und Arbeitsanweisungen dokumentiert.
- Entwicklungsweg auf Wunsch von MS korrigiert: direkt mit ChatGPT und GitHub, ohne Codex.
- Keine App-Version veröffentlicht. Kein Swift-Code und kein Build gestartet.
- Offen: Original-Logo im Repository, Mindest-iPadOS, Toolchain, Installationsweg, Marianne-Wettercode, Version-1.0-Umfang und endgültige UI.
