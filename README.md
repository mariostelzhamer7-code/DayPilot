# DayPilot – Version 1.3
**Dein Tag. Dein Kurs.** · Created by MS

Persönlicher deutschsprachiger Tagesplaner für Apple iPad. Erste Testversion als installierbare PWA im Ordner [docs/](docs/). Keine Codex-Nutzung.

## Enthalten
Tägliche Ziele auf Heute und unter Meine Ziele: eigene Mengen, Einheiten, Schritte und Abhakziele, Wasser-Vorlage (2 l, 0,25 l je Schritt), Fortschritt pro Datum und Papierkorb. Neue Tage beginnen bei null; ältere Werte bleiben lokal erhalten. 
Kalendertage öffnen direkt eine Tagesliste mit ganztägigen, zeitgebundenen und übrigen Einträgen; Bearbeiten und Hinzufügen mit Rückkehr zur Liste.
Ganztägig-Schalter bei Einträgen: Uhrzeiten ausblenden und beim Speichern entfernen; importierte Geburtstage ganztägig. Ganztägige Einträge blockieren freie Zeitfenster nicht.
Jährliche Wiederholung, lokaler Import einfacher jährlich wiederkehrender ganztägiger ICS-Termine und VCF-Geburtstage mit Duplikatschutz. Keine Live-Synchronisierung. Kategorien umbenennen, Farbe ändern und löschen ohne Eintragsverlust. PDF für Tages-, Wochen- oder Monatsplan lokal erzeugen, öffnen, speichern und auf kompatiblen Geräten teilen.
Neue kompakte Navigation Heute, Kalender, Aufgaben, Arbeit und Mehr. Arbeitszeiten: einmalig, täglich, wöchentlich oder zweiwöchentlich, Wochentage, Beginn/Ende, Pausen, Start-/Enddatum, Nachtschichten, einzelne Tage auslassen, Wochenübersicht mit geplanten Nettostunden. Arbeit erscheint im Tagesplan/Kalender und blockiert freie Zeiten. Keine Ist-Zeiterfassung. 
Ersteinrichtung mit Name und frei einstellbarem Wetterort; Dashboard mit Live-Uhr, Fortschritt, nächstem Termin und Wetter; Tagesplan, flexible Aufgaben/Termine, Kategorien/Farben/Prioritäten, ganztägige Aufgaben, Schnellablage, Kalender Tag/Woche/Monat/Jahr, ISO-Kalenderwochen, freie Zeitfenster, Projektgrundfunktionen, einfache Ziele und einzelne Routine-Einträge, Notizen, Suche, Duplizieren, Rückgängig, Papierkorb, lokale Speicherung, JSON-Sicherung/-Wiederherstellung, Druck/PDF über Browser, Dunkel/Hell/System. Wetter basiert auf dem Marianne-Modul MET Norway + GeoSphere Austria, Ortsauflösung über Open-Meteo. Keine GPS-Pflicht. Service Worker für Offline-App nach erfolgreichem Erstaufruf.

## Noch offen
Safari-/iPad-Praxistest, Live-Wettertest, erweiterte Funktionen des Pflichtenhefts (insbesondere Wiederholungen, vollständiger Routine-Tracker, Arbeitszeit, Statistiken, Assistent, Vorlagen, Einkaufslisten, Ereignisse/Feiertage, Anhänge, Abwesenheiten, Erinnerungen, ICS und native Apple-Integrationen). Das neue freigegebene Kalender-Navigationslogo ist als zugeschnittenes, farblich vereinfachtes PNG in 192 und 512 Pixeln eingebunden; der DayPilot-Schriftzug wird als Text dargestellt. Lokale Daten sind nicht automatisch auf anderen Geräten verfügbar und können durch Löschen von Website-Daten verloren gehen; Sicherung exportieren.

## Installation
GitHub Pages: Settings → Pages → Deploy from a branch → main → /docs → Save. Private Repositories benötigen für Pages einen passenden bezahlten GitHub-Plan; kostenlose öffentliche Veröffentlichung nur nach ausdrücklicher Freigabe. Installationsadresse: https://mariostelzhamer7-code.github.io/DayPilot/ (GitHub Pages für Version 1.0 erfolgreich veröffentlicht; Status des Updates separat prüfen). In Safari auf dem iPad öffnen → Teilen → Zum Home-Bildschirm → Hinzufügen. Keine native IPA-Datei.

## Dokumentation
- [PFLICHTENHEFT.md](PFLICHTENHEFT.md)
- [TECHNIK.md](TECHNIK.md)
- [AGENTS.md](AGENTS.md)
- [ENTWICKLUNGSAUFTRAG.md](ENTWICKLUNGSAUFTRAG.md)
- [CHANGELOG.md](CHANGELOG.md)
- [Assets/](Assets/)

## Prüfung
JavaScript-Syntax aller drei Skripte und Manifest-JSON geprüft. 12 Logiktests mit simuliertem DOM/Storage erfolgreich; kein echter Browser- oder iPad-Test. Version 1.0 erfolgreich veröffentlicht. Logo-Update 1.0.2: Dateiprüfsummen und Skriptsyntax geprüft; tatsächliches Homescreen-Icon auf iPad noch testen.
