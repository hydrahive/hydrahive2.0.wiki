# 🎬 Mediacenter

> ℹ️ **Stand dieses Textes:** HydraHive 2 (Beta), 29.09.2026. Aktuelle Version im Modul-Hub: **0.8.5**. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Film gesucht, Hörbuch für die Autofahrt, das neue Album: 🎬 **Mediacenter** durchsucht deinen Usenet-Indexer, sortiert die Treffer nach klaren Regeln und schickt deine Auswahl an **SABnzbd** zum Download. Auf Wunsch gehen Filme und Serien stattdessen an **Radarr** bzw. **Sonarr**.

> **Voraussetzung:** Du brauchst einen Zugang beim Indexer **Treasure Maps** und ein laufendes **SABnzbd**. Radarr und Sonarr sind optional.

## 🔌 Einrichten (jeder Nutzer für sich)
Im **Credential-Store** legst du je Dienst einen Eintrag an. Die **Adresse** gehört ins Feld URL/Muster, der **API-Schlüssel** ins Wertfeld. Die Namen müssen genau so lauten:
- `tresuere_token`: Treasure Maps (ja, mit dieser Schreibweise)
- `sabnzb_token`: SABnzbd
- `radarr_token` / `sonarr_token`: optional
Unter **Einstellungen** im Mediacenter siehst du, ob alles erreichbar ist, samt Versionsnummer. Eintragen kannst du dort nichts, der Knopf führt zu den Zugangsdaten.

## 🔎 Suchen
1. Medientyp wählen: **Filme, Serien, Bücher, Hörbücher, Hörspiele, Musik**.
2. Einfach tippen, z. B. *„Matrix von 1999“* oder *„Tatort S12E03“*. Jahr, Staffel und Folge erkennt die Suche selbst und zeigt sie als **Chips**. Mit **Rückgängig** holst du deine Originaleingabe zurück. Das Mikrofon erlaubt Sprachsuche (je nach Browser).
3. Unter **Optionale Filter** gibt es Alter, Mindest- und Maximalgröße, Autor, Künstler und Album.

Die Treffer siehst du als **Kacheln oder Liste**, gruppiert nach Titel, mit Cover, Handlung und allen gefundenen **Fassungen**. Ein Klick auf **An SABnzbd übergeben** startet den Download. Treffer gelten **15 Minuten**, danach neu suchen. Wie die Regeln aussehen, steht unten. 👇

## 📏 Die Regeln (Profile)
Jede Fassung wird geprüft. Freigegebene bekommen den Knopf, abgelehnte bleiben sichtbar, mit Begründung:
- **Filme/Serien:** Deutsch muss bestätigt sein, mindestens **1080p**. Kinomitschnitte (CAM, Telesync, Screener) fallen raus.
- **Bücher:** Deutsch, als **EPUB** oder **PDF**.
- **Hörbücher/Hörspiele:** Deutsch, **MP3** oder **M4B**, keine Hörproben oder unvollständigen Fassungen.
- **Musik:** **FLAC** oder **MP3**, jede Sprache.
Gibt es 1080p **und** 4K (bzw. FLAC **und** MP3), wählst du die Fassung direkt aus.

## 📋 Warteschlange & Verlauf
Hier siehst du **nur deine eigenen** Aufträge, die übers Mediacenter liefen. Die Warteschlange aktualisiert sich alle 10 Sekunden. Abbrechen oder Löschen geht nur direkt in SABnzbd.

## 🤖 Was deine Agenten damit tun können
Jeder Buddy bzw. Hauptagent bekommt `mediacenter_search`, `mediacenter_enqueue`, `mediacenter_enqueue_batch`, `mediacenter_queue` und `mediacenter_history`.
Die Sicherung sitzt **auf dem Server**: Der Agent darf nur herunterladen, wenn **deine aktuelle Nachricht** es verlangt und den Titel nennt. „Such mal Dune“ lädt nichts. *„Lade Dune Part Two herunter“* schon. Einen Sammel-Download gibt es nur mit „alle“ und dem Namen, z. B. *„Lad alle Alben von Kraftklub runter“*. Übernommen wird nur, was den Namen im Titel trägt.

## 💡 Drei Beispiele
**Der Filmabend:** *„Gibt es Dune Part Two in 4K?“* Der Agent sucht und zeigt die Fassungen. Erst dein *„Lade Dune Part Two in 4K herunter“* startet den Download.
**Die Autofahrt:** Hörbücher wählen, Titel eingeben, übergeben. Ob's fertig ist, zeigt der Verlauf.
**Die Sammlung:** *„Lad alle Alben von Kraftklub als FLAC runter.“*

## 🧠 Gut zu wissen
- Zugangsdaten und Aufträge gehören **dir**, andere Nutzer sehen sie nicht.
- Doppelt übergeben geht nicht, derselbe Treffer landet nur einmal in SABnzbd.

**🔗 Passt dazu:** Credentials · Buddy · Werkzeuge & MCP

*Stand: HydraHive 2 (Beta), 29.09.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
