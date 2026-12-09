# Summer Browser 1.15.1

Veröffentlicht am 20. Juli 2026

Summer Browser 1.15.1 erweitert Summer-Apps um Einstellungen und Widgets und ergänzt ein vollständiges „Wiedergabe“-System. Der Browser kann Zahlungsdaten und mehrsprachige Profile automatisch ausfüllen. Summer wurde für die Verteilung über den Mac App Store vorbereitet.

## Wichtige Neuerungen

- Das Widget „Wiedergabe“ verfolgt laufendes Audio und Video über Tabs hinweg, zeigt Bilder oder eine Live-Videovorschau und bietet Steuerungen für Wiedergabe, Position, Lautstärke, Quellenwechsel und Fokus.
- Apps können Widgets bereitstellen, die in einer Sandbox laufen und Aktionen über das Hostprogramm ausführen. Sie unterstützen responsive voreingestellte Größen, Ziehen, freies Schweben, Andocken, Ablösen, Zustandsspeicherung und automatische Sichtbarkeit.
- Deklarative Einstellungen für Summer-Apps wurden ergänzt, darunter Abschnitte, bedingte Felder, Validierung, vertrauliche Werte, Zurücksetzen und eingebettete Konfiguration in den App-Informationen.
- Gespeicherte Zahlungskarten lassen sich automatisch ausfüllen. Dazu gehören eine sichere lokale Speicherung, Kartenverwaltung, Felderkennung und eine Einstellungsoberfläche.
- Paketierung für den Mac App Store, App-Berechtigungen, sandboxfähige Laufzeitunterstützung und automatisierte Veröffentlichungswerkzeuge wurden ergänzt.

## Summer-Apps und Widgets

- Apps können ein oder mehrere Widgets mitliefern und sie im Einstellungsbereich „Apps und Widgets“ anbieten.
- Ein wiederverwendbares Widget-SDK wurde ergänzt. Es unterstützt App-Kontext, Hostaktionen, Ziehen, Darstellung im Ruhezustand und das Streamen von Zeichenflächenbildern.
- Für Widgets gelten Berechtigungsgrenzen. Von Apps gelieferte HTML-Inhalte, Skripte, Stile, Ressourcen und Host-Befehle werden geprüft.
- Hinzugekommen sind Widget-Dokumentation, Schemaabdeckung, Beispiele und automatisierte Tests für Lebenszyklus, Andocken, Sandbox und Medien.
- CaptainWord erhielt konfigurierbare Einstellungen. Seine Optionen wurden in die Einstellungsspezifikation für Summer-Apps übernommen.
- Die App-Informationen haben den Tab „Einstellungen“ erhalten. Beschreibungen, Metadaten, Statusmarkierungen, Aktionen, Bildvorschauen und eingebettete Einstellungen bleiben im hellen Modus vollständig lesbar.

## Automatisches Ausfüllen und Browserimport

- Neu sind Zahlungskartenprofile, die Anzeige der Kartenmarke, Bedienelemente zum Bearbeiten und Löschen sowie automatisches Ausfüllen von Kreditkartenformularen.
- Die Erkennung von Namens-, Adress-, Kontakt- und Zahlungsfeldern deckt weitere in der Praxis verwendete Formularstrukturen ab.
- Das automatische Ausfüllen englischer, hebräischer und arabischer Formulare wurde verbessert, einschließlich übersetzter Feldbeschriftungen, Adressreihenfolge und Profilanzeige.
- Die Verwaltung gespeicherter Profile wurde vereinfacht. Profilbilder und Zusammenfassungen sind klarer, leere Ansichten und responsive Layouts kamen hinzu.
- Der Import von Browserdaten ist Teil der Einführung beim ersten Start. Importaktionen erscheinen auch in Browsern ohne Lesezeichen.

## macOS und Mac App Store

- Neu sind Build-Ziele für den Mac App Store, Unterstützung für Bereitstellungsprofile und App-Berechtigungen, universelle Pakete, Validierung und Veröffentlichungsdokumentation.
- Ergänzt wurden sichere Downloads, Sitzungen und Dateizugriffe innerhalb der Sandbox sowie die Behandlung von Lesezeichen mit eingeschränktem Sicherheitsbereich.
- Die Migration von Safari-Lesezeichen und die Diagnose bei Migrationsproblemen wurden verbessert.
- Die Integration in die Standardbrowser-Einstellung von macOS und eine vollständige Chromium-kompatible Browseridentität wurden ergänzt.
- In macOS-Paketen wurden die Seitensuche, die Wiederherstellung von Tabs und das Widget-Verhalten verbessert. Die Tests der Einführung beim ersten Start wurden erweitert.

## Verbesserungen an Browser und Medien

- Die integrierte Seite `summer://error` für Navigationsfehler wurde ergänzt.
- Die Verfolgung von Mediensitzungen und die Mediensteuerung wurden beim Aktivieren von Tabs und bei Navigationsänderungen verbessert.
- Vom Store erstellte Desktop-Verknüpfungen bleiben nach App-Updates erhalten und starten die App zuverlässiger.
- Ein eigener Einstellungsbereich „Apps und Widgets“ für installierte Apps und aktive Widgets wurde ergänzt.

## Fehlerkorrekturen

- Die Update-Erkennung, die fälschlich ein Update für die installierte Version melden konnte, wurde korrigiert.
- Der Kontrast des Symbols zum automatischen Ausfüllen gespeicherter Passwörter wurde korrigiert.
- Der Kontrast der Summer-App-Informationen im hellen Design wurde korrigiert. Primäre hervorgehobene Aktionen erhalten eine zum Design passende Vordergrundfarbe.
- Reihenfolge und Darstellung der Ausfüllprofile in links- und rechtsläufigen Sprachen wurden korrigiert.
- Desktop-Verknüpfungen wurden korrigiert, damit Store-verwaltete Installationen auch nach einem Update das vorgesehene Ziel öffnen.

## Entwicklung und Veröffentlichung

- Die Schnittstellen für Einstellungen und Widgets von Summer-Apps wurden dokumentiert und das App-Manifest-Schema wurde erweitert.
- Gezielte Tests für Karten, Ausfüllprofile, Widgets, App-Einstellungen, CaptainWord, Mediensteuerung, macOS-Integration, Safari-Migration, Aktualisierungsrichtlinien und Veröffentlichungsabläufe wurden ergänzt.
- Die Konfiguration für die Typprüfung der Veröffentlichungsoberfläche wurde korrigiert, damit die vollständige Qualitätsprüfung aus einer sauberen Arbeitskopie ausgeführt werden kann.
