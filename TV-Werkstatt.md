# 📺 TV-Werkstatt

> ℹ️ **Stand dieses Textes:** TV-Werkstatt 0.5.0, 13.11.2026. Aktuelle Version im Modul-Hub: **0.14.0**. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Die **TV-Werkstatt** baut einen geprüften Startbildschirm für Android TV und Google TV. 📺 Der Bau läuft in einem abgeschotteten Bereich auf dem Server; am Fernseher wird beim Prüfen nur gelesen.

## Was sie kann
- **Bauumgebung:** Android-Werkzeuge werden geladen, geprüft und in einem Container eingerichtet.
- **Startbildschirm bauen:** Die Quelle von cleanyourtv kommt von einem festgelegten Stand; Prüfsummen werden kontrolliert.
- **Ergebnis prüfen:** Version, Größe, SHA-256 und Signatur der gebauten APK werden angezeigt.
- **Fernseher prüfen:** Android-TV-Gerät im Heimnetz eintragen, per ADB verbinden und Modell, Android-Version, SDK und aktuellen Startbildschirm lesen.
- **Sicherheitsnetz:** Die Bauumgebung darf ins Internet und nur zu eingetragenen Fernsehern, nicht zum Server oder zu anderen privaten Geräten.

## So startest du
1. Ein Admin installiert **TV-Werkstatt** unter **Admin → Module**.
2. Unter **Bauumgebung** die Google-Android-SDK-Lizenz bestätigen und **Werkstatt einrichten** wählen. Das lädt etwa 1 GB und dauert einige Minuten.
3. Unter **Fernseher** Namen und Adresse im Heimnetz eintragen. Am TV **Debugging über das Netzwerk** einschalten.
4. Beim ersten Prüfen am Fernseher **„Debugging zulassen?“** bestätigen, am besten mit **Immer zulassen**.
5. Unter **Startbildschirm** **Startbildschirm bauen** wählen und Protokoll, Version, Prüfsumme und Signatur prüfen.

## 💡 Drei Beispiele

## Der erste Bau
Du bestätigst die Lizenz, richtest die Bauumgebung ein und startest den Bau. Wenn Quelle, Prüfsummen oder Signatur nicht passen, wird vorsichtshalber keine App verwendet.

## Der unbekannte Fernseher
Du trägst „Wohnzimmer“ und die Heimnetz-Adresse ein. Beim ersten Kontakt bestätigst du ADB am TV. Danach zeigt die Werkstatt, ob es Android TV oder Google TV ist, welche Android-Version läuft und welcher Startbildschirm aktiv ist.

## Die Abschottung
Der Container darf die cleanyourtv-Quelle aus dem Internet holen und den eingetragenen Fernseher erreichen. Server, andere Heimnetzgeräte und private Netze bleiben gesperrt. Greift die Sperre nicht, bricht die Werkstatt ab.

## 🧠 Gut zu wissen
- **Aktueller Stand:** 0.5.0 baut und prüft die APK und prüft Geräte. Die aktuelle Oberfläche enthält noch keinen Knopf zum Installieren oder zum Zurückwechseln auf den Original-Startbildschirm.
- **Keine Fremdscripte:** Fremde Installationsskripte laufen nicht; das Modul baut selbst und prüft Paket, Version und Signatur.
- **Debugging:** ADB läuft nur im Container. Das Modul schaltet Debugging nicht selbst ein und ändert beim Prüfen nichts am Fernseher.
- **Android:** Der Startbildschirm braucht mindestens Android 8 (SDK 26).
- **Schlüssel:** Der ADB-Schlüssel des Containers wird gesichert, damit ein späteres Prüfen nicht jedes Mal eine neue Freigabe verlangt.
- **Rechte:** Die TV-Werkstatt ist laut Manifest nur für Admins freigegeben.

## 🗺️ Was noch kommt
Geplant, aber in 0.5.0 noch nicht als Oberfläche vorhanden: APK auf den Fernseher installieren, zum Original zurückkehren, Zusätze aus dem Katalog oder einem geprüften Repository bauen und eine Abschaltliste für Werbung/Tracking pflegen.

## 🔗 Passt dazu
- Vitrine · [[Zerlege-Werkstatt|Hydra-Labor]] · [[VMs & Container|VMs]]

*Stand: TV-Werkstatt 0.5.0, 13.11.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
