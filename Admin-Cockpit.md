# 🧭 Admin-Cockpit

> ℹ️ **Stand dieses Textes:** Admin-Cockpit im HydraHive-Kern, 13.11.2026. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Das **Admin-Cockpit** ist die Landkarte für die Verwaltung von HydraHive. 🧭 Es bündelt die wichtigsten Einstiege links, die Betriebszentrale in der Mitte und den echten Systemzustand rechts.

## Was du dort findest
- **Verwaltung:** System, Benutzer, Freigaben, Module, Extensions, Plugins, Credentials und Archiv.
- **Betriebszentrale:** LLM, MCP, Skills, VMs, Container, Compute-Nodes, Compute-Jobs, Automationen, Föderation, Zahnfee und globale Einstellungen.
- **Zustand:** laufende Gesundheitsprüfungen für DB, LLM, Workspaces, freien Speicher und System-Updates.
- **Fenster statt Umwege:** Ein Klick öffnet das passende Admin-Fenster; Reiter und Filter bleiben in der Adresse erhalten.

## So startest du
1. Als Admin **Admin-Cockpit** öffnen.
2. Links die Verwaltung wählen, etwa **Module** zum Installieren und Aktualisieren oder **Credentials** für Tokens und Schlüssel.
3. In der Mitte Betriebsaufgaben öffnen, etwa **Container** oder **Compute-Jobs**.
4. Rechts den **Zustand** prüfen. Ein roter Check führt zum System-Fenster; der Admin-Agent hilft bei der Einordnung.
5. Ein Fenster mit **Schließen** verlassen; du landest wieder auf der Cockpit-Landkarte.

## 💡 Drei Beispiele

## Ein Modul installieren
Du öffnest links **Module**, suchst nach dem Modul und wechselst zwischen **Installiert** und **Verfügbar**. Updates und Fehler stehen an der Karte; der Vorgang zeigt seinen Fortschritt.

## Ein Problem einordnen
Rechts meldet der Zustand, dass etwa die DB nicht lesbar ist, kein Default-LLM existiert oder wenig Speicher frei ist. Klick auf den Check öffnet den Systembereich mit Details statt einer allgemeinen grünen Ampel.

## Container prüfen
In der Betriebszentrale öffnest du **Container**. Dort siehst du Gesamtzahl und laufende Container, Logs, Statistiken, Konfiguration und Ports; Starten, Neustarten und Stoppen liegen am jeweiligen Container.

## 🧠 Gut zu wissen
- **Echtzustand:** Das rechte Panel zeigt Daten aus den Systemprüfungen, keine statische Erklärung. Das System-Fenster aktualisiert sich automatisch.
- **System-Reiter:** Überblick, Harness, Netzwerk, Erweiterungen und Sicherung. Nicht-Admins sehen keine leeren Admin-Reiter.
- **Sicherheit:** Das Cockpit selbst führt keine beliebigen Shell-Befehle aus. Aktionen laufen über die jeweiligen geprüften Bereiche und Bestätigungen.
- **Module:** Die Modulverwaltung hat die Reiter **Installiert** und **Verfügbar**, Suche und Update-Hinweise.
- **Rechte:** Das Admin-Cockpit und seine Verwaltungsfenster sind für Admins gedacht; Projekt- und Modulrechte gelten zusätzlich.

## 🗺️ Was noch kommt
Das Admin-Cockpit ist die aktuelle Kern-Landkarte. Neue Verwaltungsbereiche können als eigene Fenster oder Reiter dazukommen; der Einstieg bleibt zentral unter `/admin`.

## 🔗 Passt dazu
- [[Module, Plugins & Extensions|Module]] · [[Freigaben & Gruppen|Freigaben-und-Gruppen]] · [[Credentials|Credentials]]

*Stand: Admin-Cockpit im HydraHive-Kern, 13.11.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
