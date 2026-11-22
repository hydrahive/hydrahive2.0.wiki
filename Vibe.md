# ✨ Vibe

> ℹ️ **Stand dieses Textes:** Vibe 0.1.1, 13.11.2026. Aktuelle Version im Modul-Hub: **0.2.1**. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Mit **Vibe** beschreibst du eine App, statt sie von Hand zusammenzubauen. ✨ Ein eigener Agent arbeitet im abgeschotteten Container, du siehst rechts die Live-Vorschau und kannst zu einer gespeicherten Version zurückgehen.

## Was es kann
- **Projekt anlegen:** Name und Modell wählen, loslegen.
- **Agenten-Chat:** Sag, was die App tun oder wie sie aussehen soll.
- **Live-Vorschau:** Sobald der Agent etwas gebaut hat, öffnest du die Vorschau im Browser.
- **Versionen:** Jeder Agenten-Schritt wird gespeichert; eine frühere Version lässt sich als neue Version wiederherstellen.
- **Selbstheilung:** Bei einem Fehler versucht der Agent die Reparatur automatisch, begrenzt auf drei Versuche.
- **Ruhezustand:** Nach Leerlauf ruht der Container und wacht beim Öffnen wieder auf.

## So startest du
1. Ein Admin installiert **Vibe** unter **Admin → Module**. Auf dem Server muss incus laufen.
2. **Vibe** öffnen, einen Projektnamen eingeben und ein eingerichtetes Modell auswählen.
3. **Los geht’s** wählen. Die Einrichtung dauert etwa ein bis zwei Minuten.
4. Im Chat beschreiben, was gebaut werden soll. Die Vorschau öffnest du rechts, sobald sie bereit ist.
5. Unter **Versionen** einen früheren Stand ansehen oder mit **Hierhin zurück** wiederherstellen.

## 💡 Drei Beispiele

## Der erste Satz
Du legst „Mein Zeiterfasser“ an und schreibst: „Eine Seite mit Start, Pause und Tagesliste.“ Der Agent baut eine erste Fassung; rechts öffnest du die Vorschau.

## Die nächste Runde
Du ergänzt im Chat: „Mach den Hintergrund dunkelblau und zeige die Summe oben.“ Nach dem Zug erscheint eine neue Version. Wenn sie schlechter ist, gehst du zum vorherigen Stand zurück.

## Der kaputte Schritt
Du bittest absichtlich um eine Änderung, die einen Fehler erzeugt. Vibe lässt den Agenten bis zu drei Reparaturversuche machen. Bleibt der Fehler, endet der Lauf mit einer verständlichen Meldung.

## 🧠 Gut zu wissen
- **Abschirmung:** Der Agent arbeitet in einem eigenen, unprivilegierten Container. Server, Heimnetz und Tailscale sind gesperrt; für die Einrichtung und den Bau bleibt Internetzugriff möglich.
- **Vorschau:** Sie läuft auf Port 8444, ist nur aus dem Heimnetz/Tailscale erreichbar und wird über ein kurzlebiges Ticket geöffnet.
- **Platz:** Das Projekt wird vor und nach einem Agentenzug geprüft; bei mehr als 5 GiB stoppt Vibe und nennt die größten Dateien.
- **Modelle:** Ohne nutzbares Standardmodell kannst du kein Projekt einrichten. Das Modell lässt sich danach für das Projekt ändern.
- **Versionen:** `node_modules` und Dateien über 2 MiB gehören nicht in die Versionen. Ein Zurückgehen löscht keine ältere Version.
- **Rechte:** Vibe ist laut Modulmanifest nur für Admins freigegeben.

## 🗺️ Was noch kommt
Vibe 0.1.1 ist der erste abgeschottete App-Bauplatz: Chat, Vorschau und Versionen sind da. Eine spätere Zusammenführung mit weiteren Kern-Arbeitsflächen ist laut Plan eine eigene Aufgabe.

## 🔗 Passt dazu
- [[LLM & Modelle|LLM-und-Modelle]] · [[Werkstatt|Werkstatt-und-Chat]] · [[Game Studio|Netzwerk]]

*Stand: Vibe 0.1.1, 13.11.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
