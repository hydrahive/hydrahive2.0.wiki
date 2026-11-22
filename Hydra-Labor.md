# 🧪 Hydra-Labor

> ℹ️ **Stand dieses Textes:** Hydra-Labor 0.3.2, 13.11.2026. Aktuelle Version im Modul-Hub: **0.4.1**. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Im **Hydra-Labor** baust du an HydraHive mit, ohne deinen Server zu gefährden. 🧪 Ein eigener Agent arbeitet am Code von HydraHive in einem abgeschotteten Container. Deinen Server und dein Heimnetz erreicht er von dort nicht.

## Was es kann
- **Labor-Chat:** Du beschreibst, was du bauen oder reparieren möchtest. Der Labor-Agent arbeitet nur im Labor und lässt vor jedem „fertig“ die Tests laufen.
- **Testlauf:** Ein Knopf startet die Tests und zeigt, wie viele grün und rot sind.
- **Probe ansehen:** Dein Labor läuft als eigenes HydraHive im Browser, mit eigener Anmeldung und leeren Daten. So siehst du deine Änderung, bevor du sie einreichst.
- **Änderung einreichen:** Deine Änderung geht als Vorschlag an das HydraHive-Projekt bei GitHub. Git musst du dafür nicht kennen.
- **Fehler melden:** Ein kurzes Formular legt eine Fehlermeldung bei GitHub an.
- **Zurücksetzen:** Ein Knopf bringt das Labor auf den frischen Stand nach dem Anlegen.

## So startest du
1. Ein Admin installiert das Modul im Bereich **Admin** unter **Module**.
2. **Hydra-Labor** öffnen. Der Assistent hat drei Schritte: **Voraussetzungen** prüfen, **Modell und Größe** wählen, **Labor anlegen**. Das Anlegen dauert etwa 2–5 Minuten, du kannst die Seite währenddessen verlassen.
3. **Zum Labor-Chat** wählen und loslegen.
4. Zum Einreichen und Melden verbindest du dein GitHub-Konto über **Mit GitHub verbinden**. Ohne GitHub geht alles andere trotzdem.

## 💡 Drei Beispiele

## Der kleine Fehler
Ein Knopf in der Oberfläche macht nicht, was er soll. Du beschreibst das im Labor-Chat. Der Agent sucht die Stelle, repariert sie und lässt die Tests laufen. Mit **Probe bauen**, **Probe starten** und **Probe öffnen** prüfst du das Ergebnis im Browser.

## Der eigene Beitrag
Die Reparatur gefällt dir. Über **Änderung einreichen** wählst du, ob sie HydraHive selbst oder ein Modul betrifft, gibst einen Titel und zwei, drei Sätze dazu ein und schickst sie ab. Unter **Meine Einreichungen** siehst du später, ob sie übernommen wurde.

## Der Neuanfang
Ein Versuch ist schiefgegangen und im Labor geht nichts mehr. **Zurücksetzen** stellt den frischen Stand wieder her. Deine Chats bleiben erhalten.

## 🧠 Gut zu wissen
- **Voraussetzungen:** Auf dem Server muss die Container-Verwaltung incus ab Version 6.0 installiert sein. Der Assistent prüft außerdem freien Speicherplatz, freien Arbeitsspeicher und die Version von HydraHive.
- **Größe:** Voreingestellt sind 2 Prozessorkerne, 4096 MB Arbeitsspeicher und 20 GB Platz.
- **Sperre:** Für das Labor sind dein Server, dein Heimnetz und Tailscale gesperrt, das Internet bleibt offen. **Sperre prüfen** testet, ob der Server aus dem Labor erreichbar ist. Ist er es, wird das Labor ausgeschaltet.
- **Einreichen:** Vorher laufen die Tests, sie müssen grün sein. Erlaubt sind höchstens 50 Dateien und 3000 Zeilen auf einmal. Sieht etwas nach Passwort oder Schlüssel aus, wird nicht eingereicht. Einige Bereiche wie die Installation ändert nur das Projekt selbst.
- **Fehler melden:** Mitgeschickt werden nur die Versionen von HydraHive und dem Labor sowie das Betriebssystem. Protokolle und Daten gehen nicht mit.
- **Probe:** Sie läuft auf Port 8443 und ist nur aus dem Heimnetz und über Tailscale erreichbar.
- **Rechte:** Das Labor dürfen nur Admins nutzen.

## 🗺️ Was noch kommt
Einreichen geht bisher für HydraHive selbst und für Module. Plugins sind als drittes Ziel geplant, aber noch nicht gebaut.

## 🔗 Passt dazu
- [[Werkstatt|Werkstatt-und-Chat]] · [[VMs & Container|VMs]] · [[Module, Plugins & Extensions|Module]]

*Stand: Hydra-Labor 0.3.2, 13.11.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
