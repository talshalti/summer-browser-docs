# Summer Browser 1.15.0

Veröffentlicht am 15. Juli 2026

Summer Browser 1.15.0 bietet ein durchgängiges helles Design, schnellere Lesezeichenverwaltung, ausführlichere App-Informationen, PDF-Unterstützung und sicherere Website-Berechtigungen.

## Wichtige Neuerungen

- Wähle ein dunkles oder helles Design oder folge den Systemeinstellungen. Das Design gilt im Browser, auf der Willkommensseite, in den Einstellungen, in der Systemtitelleiste und der durchscheinenden Navigationsansicht.
- Prüfe Lesezeichenordner aus Chrome oder Safari vor dem Import. Große Sammlungen lassen sich danach dank schnellerem Seitenwechsel und bedarfsgesteuertem Laden von Bildern leichter durchsehen.
- Öffne PDF-Links direkt in Summer und nutze schnellere, zuverlässigere Tab-Vorschauen.
- Sieh ausführlichere Informationen zu Summer-Apps ein, darunter Beschreibungen, Berechtigungen, Links, Bilder und verfügbare Aktionen.
- Prüfe WebAuthn-Anfragen, bevor Windows-Sicherheit geöffnet wird. Die Auswahl wird je Website gespeichert.

## Weitere Verbesserungen

- Eine Ladeanzeige für Tabs und flüssigere Karten- und Navigationsanimationen wurden ergänzt.
- Die Lesezeichensuche wurde ergänzt und die Bearbeitung großer Sammlungen verbessert.
- Neu ist `window.summi`, eine Website-API, die Berechtigungen für tabübergreifende Dienste und E-Mail-Weiterleitung berücksichtigt.
- Hebräische Übersetzungen, Einführung, App-Informationen, Symbole und Desktop-Verknüpfungen wurden verbessert.
- Die automatisierte Release-Prüfung wurde um ESLint, grundlegende Browsertests, Tests für Profil-Upgrades und gezielte Unit-Tests erweitert.

## Fehlerkorrekturen

- Die integrierte Willkommensseite wird wieder zuverlässig geladen und hat im hellen Design einen besseren Kontrast.
- Importierte Lesezeichen mit URLs ohne ausdrückliches Schema wurden korrigiert.
- YouTube-Favicons bleiben beim Neuladen und bei Navigationsfehlern erhalten.
- Die Eingabe bleibt beim Überfahren von Navigationsvorschlägen flüssig. Veraltete Anfragen werden gelöscht, wenn der Tab unter dem Mauszeiger geschlossen wird.
- Gespeicherte Zugangsdaten werden nicht mehr allein wegen vorhandener Duplikate gelöscht.
- Eine gelegentlich verschwindende Trennlinie in den Einstellungen wurde korrigiert. Benachrichtigungen haben passendere Größen.
- Systemeigene Fenstersteuerungen und ihr freigehaltener Bereich werden in hebräischen und arabischen Layouts gespiegelt.
- Die Windows-Update-Versionierung für Veröffentlichungen nach 1.14.0 wurde korrigiert.
