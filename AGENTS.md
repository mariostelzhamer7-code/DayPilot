# Verbindliche Arbeitsanweisungen für ChatGPT bei der direkten Entwicklung

Projekt: DayPilot – Dein Tag. Dein Kurs. · Created by MS

## Entwicklungsweg
Direkte Zusammenarbeit mit MS in ChatGPT und über GitHub, ohne Codex. Keine Weitergabe an Codex oder Voraussetzung einer Codex-Umgebung.

## Aktueller Status: Konzeptphase
MS hat bisher ausschließlich die Erstellung der Projektdokumentation freigegeben. **Keine Programmierung, kein Build, keine Tests mit Build, keine CI-Workflows oder Veröffentlichung**, solange MS nicht ausdrücklich die jeweilige Entwicklungsphase freigibt. Schreibzugriff auf das Repository ist keine automatische Entwicklungsfreigabe.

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
