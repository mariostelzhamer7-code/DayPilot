# DayPilot – Version 1.0
**Dein Tag. Dein Kurs.** · Created by MS

Persönlicher deutschsprachiger Tagesplaner für Apple iPad. Erste Testversion als installierbare PWA im Ordner [docs/](docs/). Keine Codex-Nutzung.

## Enthalten
Ersteinrichtung mit Name und frei einstellbarem Wetterort; Dashboard mit Live-Uhr, Fortschritt, nächstem Termin und Wetter; Tagesplan, flexible Aufgaben/Termine, Kategorien/Farben/Prioritäten, ganztägige Aufgaben, Schnellablage, Kalender Tag/Woche/Monat/Jahr, ISO-Kalenderwochen, freie Zeitfenster, Projektgrundfunktionen, einfache Ziele und einzelne Routine-Einträge, Notizen, Suche, Duplizieren, Rückgängig, Papierkorb, lokale Speicherung, JSON-Sicherung/-Wiederherstellung, Druck/PDF über Browser, Dunkel/Hell/System. Wetter basiert auf dem Marianne-Modul MET Norway + GeoSphere Austria, Ortsauflösung über Open-Meteo. Keine GPS-Pflicht. Service Worker für Offline-App nach erfolgreichem Erstaufruf.

## Noch offen
Öffentliche HTTPS-Bereitstellung (GitHub Pages), Original-Logo, Safari-/iPad-Praxistest, Live-Wettertest, erweiterte Funktionen des Pflichtenhefts (insbesondere Wiederholungen, vollständiger Routine-Tracker, Arbeitszeit, Statistiken, Assistent, Vorlagen, Einkaufslisten, Ereignisse/Feiertage, Anhänge, Abwesenheiten, Erinnerungen, ICS und native Apple-Integrationen). SVG-Ersatzicon ist vorläufig, Original nicht übertragen. Lokale Daten sind nicht automatisch auf anderen Geräten verfügbar und können durch Löschen von Website-Daten verloren gehen; Sicherung exportieren.

## Installation
GitHub Pages: Settings → Pages → Deploy from a branch → main → /docs → Save. Private Repositories benötigen für Pages einen passenden bezahlten GitHub-Plan; kostenlose öffentliche Veröffentlichung nur nach ausdrücklicher Freigabe. Standard-Zieladresse nach erfolgreichem Deployment: https://mariostelzhamer7-code.github.io/DayPilot/ (noch nicht bestätigt). In Safari auf dem iPad öffnen → Teilen → Zum Home-Bildschirm → Hinzufügen. Keine native IPA-Datei.

## Dokumentation
- [PFLICHTENHEFT.md](PFLICHTENHEFT.md)
- [TECHNIK.md](TECHNIK.md)
- [AGENTS.md](AGENTS.md)
- [ENTWICKLUNGSAUFTRAG.md](ENTWICKLUNGSAUFTRAG.md)
- [CHANGELOG.md](CHANGELOG.md)
- [Assets/](Assets/)

## Prüfung
JavaScript-Syntax aller drei Skripte und Manifest-JSON geprüft. 12 Logiktests mit simuliertem DOM/Storage erfolgreich; kein echter Browser- oder iPad-Test. Keine Veröffentlichung bestätigt.
