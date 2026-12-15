
## Entwicklungsstand 1.0 (15.12.2026)
MS hat die Entwicklung der Version 1.0 und einen Homescreen-Installationslink freigegeben. Für den gewünschten Ablauf wie bei Ferienhaus Marianne wird zunächst eine responsive Progressive Web App (PWA) ohne Codex bereitgestellt. Die frühere native SwiftUI-Architektur bleibt ein möglicher späterer Weg und ist für diese PWA nicht die aktuelle Implementierung. Weitergehende Versionsentscheidungen bleiben offen. Keine kostenpflichtigen Dienste oder Änderung der Repository-Sichtbarkeit ohne gesonderte Freigabe.

# Technische Anforderungen – DayPilot
Stand 15.12.2026 · Konzept, keine Implementierungsfreigabe

## Früherer Architekturvorschlag (native App, nicht aktuelle PWA)
Native iPad-App mit Swift und SwiftUI, modulare Feature-Struktur, getrennte UI, Domänenlogik, Persistenz und Schnittstellen. Kein Web-App-Ersatz. Systemschrift und adaptive Layouts, keine festen Bildschirmabmessungen. Lokale Datenbank als Grundlage; Core Data als Kandidat bei älteren iPadOS-Versionen, SwiftData nur bei passender Mindestversion. Entscheidung erst nach Hardware-/OS-Prüfung. Keine unnötigen Drittanbieter-Abhängigkeiten.
- Datenmodell: Profil/Einstellungen, Kategorien, Aufgaben, Kalenderereignisse, Wiederholungsregeln und Instanzen, Routinen, Ziele, Projekte/Meilensteine, Notizen, Einkaufslisten, Arbeitszeitsitzungen/Pausen, Anhänge, Tagesvorlagen, Abwesenheiten, Erinnerungen, Papierkorb, Wettercache und Dashboard-Konfiguration.
- Stabile IDs, eindeutige Herkunft externer Einträge, Referenzen statt doppelter Datensätze, Erstellungs-/Änderungszeit, Status, gegebenenfalls Löschmarkierung. Zeitpunkte und lokale Kalenderdaten (insbesondere ganztägige und wiederkehrende Einträge) getrennt korrekt modellieren. Migrationen und Wiederherstellung testen.
- Schnittstellenkandidaten: EventKit (Kalender), Contacts (Geburtstage), UserNotifications (lokale Erinnerungen), CloudKit (optionaler Sync), LocalAuthentication (App-Schutz), WidgetKit, PDF-Rendering/PDFKit und systemweiter Druck, Charts soweit OS-kompatibel. Wetter: erst Originalimplementierung Ferienhaus Marianne prüfen, keine WeatherKit-Pflicht oder Providerannahme.
- Wetter, Kalender, Kontakte, iCloud, Benachrichtigungen und Biometrie als getrennte Adapter mit nachvollziehbaren Fehlerzuständen und Test-Doubles; bei verweigerter Berechtigung bleibt der Kern nutzbar.
- Keine Secrets, privaten Nutzerdaten, Zertifikate, Provisioning Profiles oder echten Backups in Git. Keine unnötigen externen Server oder bezahlten Dienste. Entitlements, Berechtigungsbeschreibungen und Signing dokumentieren. Daten lokal speichern; Netzwerk nur für ausdrücklich vorgesehene Funktionen.
- Sync: Konflikt- und Löschstrategie definieren, keine stillen Überschreibungen, Offline-Änderungen später synchronisieren, Status anzeigen. App-Daten nicht ungeprüft mit Apple-Kalenderdaten vermischen. Widgets begrenzen private Daten und verwenden geeigneten gemeinsamen Datenspeicher, falls freigegeben.
- Backupformat versionieren, Anhänge einbeziehen, Integrität prüfen, atomare Wiederherstellung mit Sicherung des vorherigen Stands. Keine stillen Teilimporte.
- Zeitlogik: Kalender/Zeitzone, Sommerzeit, Schaltjahre, Monatsenden, ISO-Kalenderwoche; Timer aus gespeicherten Zeitstempeln. Wiederholungen und Benachrichtigungen begrenzt/vorausschauend planen. Systemgrenzen nicht verschleiern.
- Datenschutz: Zugriff nur im benötigten Umfang, lokale Authentifizierung ersetzt keine Datenverschlüsselungszusage; Schutz bei App-Wechsel und Widgets prüfen.
- UI: einfache sechs Hauptbereiche, globales Plus/Suche, Dark/Light/System, Accessibility, Dynamic Type, VoiceOver, Tastatur-/Touch-Bedienung, erkennbare Alternativen zu Gesten. Sichere Ränder, Scrollen bei wenig Platz, kein Abschneiden. Optional Bildschirm wach halten nur im Vordergrund.

## Offene Entscheidungen für weitere Entwicklung
1. Konkrete Ziel-iPads und älteste unterstützte iPadOS-Version; ältere Geräte berücksichtigen, nicht blind eine OS-Version festlegen.
2. Xcode-Projekt oder Swift-Playgrounds-kompatibles App-Paket bzw. abgestimmter Weg. Die direkte Entwicklung erfolgt mit ChatGPT und GitHub, ohne Codex. GitHub allein erzeugt keine installierbare iPad-App; Build/Signing erfordern geeignete Apple-Toolchain und Installationsweg.
3. Private Installation/TestFlight/App Store, Apple-Developer-Konto, Team, Bundle-ID, Provisioning, iCloud-/Widget-Entitlements. Keine kostenpflichtigen Builds/Dienste ohne Freigabe.
4. Zugriff auf tatsächlichen Quellcode/Wettermodul Ferienhaus Marianne; Originalprovider, Lizenz, Limits und Wiederverwendung prüfen.
5. Version 1.0: konkreter Umfang durch MS freigeben. Alle Anforderungen bleiben im Produkt-Backlog. Lokaler Assistent zuerst empfohlen; externe KI nur separat.
6. Finale Oberfläche und Testgeräte.

## Vorgeschlagene Etappen (nicht freigegeben)
1.0 – Ersteinrichtung, Dashboard, Tagesplan, lokaler Kalender, Aufgaben/Schnellablage, Notizen, Kategorien, Persistenz.
1.1 – Projekte, Ziele, Routinen, Einkaufslisten, Vorlagen und Wiederholungen.
1.2 – Arbeitszeit, Rückblicke, Statistik, Suche, Export/Druck, Backup, Verlauf/Papierkorb.
1.3 – Wetter, Apple-Kalender/Kontakte, ICS, iCloud, Widgets, biometrischer Schutz und Benachrichtigungen. Abwesenheiten, Ruhezeiten und weitere Querschnittsfunktionen in geeigneten Etappen berücksichtigen.
1.4 – Lokaler Planungsassistent und Optimierung; keine ungefragte KI-Anbindung.
Die Aufteilung ist vorläufig; notwendige Grundlagen (z. B. Erinnerungen, Wiederholung, Wetterstandort) früh einplanen und keine bestätigte Funktion verlieren.

## Abnahmekriterien und Testplan
- Start: leere App ohne Beispieldaten, Name/Wetterort persistent, später änderbar; korrekte Begrüßung und Kennzeichnung.
- Layout: kleinste/größte Zielgeräte, Hoch-/Querformat, Split View soweit unterstützt, größere Schrift, Dark/Light; keine abgeschnittenen Inhalte und keine funktionslosen Schaltflächen.
- Tagesplan: ganztägige und zeitgebundene Einträge, Drag & Drop und Alternative, Fortschritt, freie Zeitfenster, Konflikte, Rückgängig, Übertragung und Historie. Keine Duplikate oder falschen Quoten.
- Wiederholung: Einzel-/Serienbearbeitung, Monatsende, Sommerzeit, Urlaubsmodus und Kalenderwochen.
- Kalender/Kontakte/ICS: Berechtigung erteilt/verweigert, read-only Kalender, externe Änderungen, Import derselben Datei zweimal, fehlendes Geburtsjahr, Zeitzonen und ganztägige Daten.
- Wetter: gültiger/mehrdeutiger/unbekannter Ort, Standortwechsel, Ausfall, Offline-Cache und Zeitpunkt.
- Benachrichtigungen: Rechte, Ruhezeit über Mitternacht, geänderte/gelöschte Einträge, keine Doppelmeldungen, Navigation vom Hinweis.
- Projekte/Routinen/Ziele: verknüpfte Änderungen, Duplizieren, Archivierung, Statistik, Pausen.
- Arbeitszeit: Start/Pause/Stop, Neustart, Mitternacht, manuelle Korrektur, Summen.
- Suche/Notizen/Anhänge: Erstellen, Finden, Löschen, Wiederherstellen, Zugriff offline.
- Persistenz: Neustart, Migration, Cloud-Konflikt, Backup inkl. Anhänge, beschädigte Sicherung, Wiederherstellung ohne Datenverlust, Papierkorb.
- PDF/Druck: richtige Zeiträume, lesbare mehrseitige Ausgabe und Vorschau.
- Assistent: feste Termine bleiben unverändert, freie Zeit korrekt, Überlastung begründet, keine Änderung ohne Zustimmung.
- Biometrie/Widgets/Daueranzeige: Abbruch, nicht verfügbare Hardware, Datenschutz, Systemverhalten.
- Unit-Tests für Domänenlogik; UI-/Integrationstests und manuelle Tests auf realer Hardware. Dokumentieren, welche Tests tatsächlich ausgeführt wurden und welche nicht. Keine Build-Erfolge behaupten, ohne echte Ergebnisse. Keine offenen kritischen Fehler bei Freigabe.
