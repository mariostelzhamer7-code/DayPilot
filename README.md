# DayPilot – Version 1.0.1
**Dein Tag. Dein Kurs.** · Created by MS

Persönlicher deutschsprachiger Tagesplaner für Apple iPad. Erste Testversion als installierbare PWA im Ordner [docs/](docs/). Keine Codex-Nutzung.

## Enthalten
Ersteinrichtung mit Name und frei einstellbarem Wetterort; Dashboard mit Live-Uhr, Fortschritt, nächstem Termin und Wetter; Tagesplan, flexible Aufgaben/Termine, Kategorien/Farben/Prioritäten, ganztägige Aufgaben, Schnellablage, Kalender Tag/Woche/Monat/Jahr, ISO-Kalenderwochen, freie Zeitfenster, Projektgrundfunktionen, einfache Ziele und einzelne Routine-Einträge, Notizen, Suche, Duplizieren, Rückgängig, Papierkorb, lokale Speicherung, JSON-Sicherung/-Wiederherstellung, Druck/PDF über Browser, Dunkel/Hell/System. Wetter basiert auf dem Marianne-Modul MET Norway + GeoSphere Austria, Ortsauflösung über Open-Meteo. Keine GPS-Pflicht. Service Worker für Offline-App nach erfolgreichem Erstaufruf.

## Noch offen
Safari-/iPad-Praxistest, Live-Wettertest, erweiterte Funktionen des Pflichtenhefts (insbesondere Wiederholungen, vollständiger Routine-Tracker, Arbeitszeit, Statistiken, Assistent, Vorlagen, Einkaufslisten, Ereignisse/Feiertage, Anhänge, Abwesenheiten, Erinnerungen, ICS und native Apple-Integrationen). Das freigegebene Logo ist als komprimierte 192×192-JPEG-Version in docs/daypilot-logo.jpg eingebunden; das hochauflösende Original ist noch nicht im Repository. Lokale Daten sind nicht automatisch auf anderen Geräten verfügbar und können durch Löschen von Website-Daten verloren gehen; Sicherung exportieren.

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
JavaScript-Syntax aller drei Skripte und Manifest-JSON geprüft. 12 Logiktests mit simuliertem DOM/Storage erfolgreich; kein echter Browser- oder iPad-Test. Version 1.0 erfolgreich veröffentlicht. Logo-Update 1.0.1: Dateiprüfsumme und Skriptsyntax geprüft; tatsächliches Homescreen-Icon auf iPad noch testen.
