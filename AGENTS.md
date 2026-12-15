# Verbindliche Arbeitsanweisungen für ChatGPT bei der direkten Entwicklung

Projekt: DayPilot – Dein Tag. Dein Kurs. · Created by MS

## Entwicklungsweg
Direkte Zusammenarbeit mit MS in ChatGPT und über GitHub, ohne Codex. Keine Weitergabe an Codex oder Voraussetzung einer Codex-Umgebung.

## Aktueller Status: Version 1.0 freigegeben
MS hat die Programmierung und Vorbereitung eines Homescreen-Links für Version 1.0 freigegeben. Weitere Versionen und kostenpflichtige Dienste sowie Repository-Sichtbarkeitsänderungen benötigen gesonderte Freigabe. Schreibzugriff allein erlaubt keine zusätzlichen Maßnahmen.

## Vor jeder Arbeit
- README.md, PFLICHTENHEFT.md, TECHNIK.md, ENTWICKLUNGSAUFTRAG.md und CHANGELOG.md lesen.
- Repository-Status und existierende Dateien prüfen; keine fremden Änderungen überschreiben.
- Bestätigte Anforderungen einhalten, Vorschläge und offene Entscheidungen nicht als entschieden behandeln. Keine Funktionen stillschweigend entfernen oder hinzufügen.
- Original-Logo verwenden, sobald es vorliegt. Keine eigenmächtige Neuerstellung. Wettermodul Ferienhaus Marianne erst anhand des tatsächlichen Codes prüfen.
- Einfache deutschsprachige iPad-Oberfläche, adaptiv für Hoch-/Querformat. Created by MS exakt verwenden.
- Offline-first, Datenschutz, Datenmigration, keine Doppelhaltung, kein Verlust bestehender Daten. Keine Secrets oder realen Nutzerdaten committen.
- Keine externen Konten, kostenpflichtigen Dienste, KI-Anbindung, Veröffentlichungen oder Änderungen an Sicherheits-/Signing-Einstellungen ohne gesonderte Freigabe.

## Nach späterer expliziter Entwicklungsfreigabe
- Kleine nachvollziehbare Änderungen, vorzugsweise Feature-Branches und Pull Requests; keine Force-Pushes, keine ungefragten Merges oder Releases.
- Zuerst Architektur/Kompatibilität/Installationsweg und Etappenumfang bestätigen. Funktionsfähige Einträge statt Attrappen; echte Einschränkungen offen kommunizieren.
- Tests und Prüfergebnisse nachvollziehbar dokumentieren. Nicht behaupten, Xcode/iPad-Build sei erfolgreich, wenn Toolchain oder Gerät fehlen.
- README, CHANGELOG und Anforderungsstatus bei relevanten Änderungen aktualisieren. Änderungen, offene Punkte, Risiken und Testgrenzen berichten. Versionen erst nach Freigabe kennzeichnen.

## Entwicklungsstand 1.0 (15.12.2026)
MS hat die Entwicklung der Version 1.0 und einen Homescreen-Installationslink freigegeben. Für den gewünschten Ablauf wie bei Ferienhaus Marianne wird zunächst eine responsive Progressive Web App (PWA) ohne Codex bereitgestellt. Die frühere native SwiftUI-Architektur bleibt ein möglicher späterer Weg und ist für diese PWA nicht die aktuelle Implementierung. Weitergehende Versionsentscheidungen bleiben offen. Keine kostenpflichtigen Dienste oder Änderung der Repository-Sichtbarkeit ohne gesonderte Freigabe.
