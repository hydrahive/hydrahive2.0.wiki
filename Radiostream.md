# 📻 Radiostream

> ℹ️ **Stand dieses Textes:** Radiostream 0.3.0, 13.11.2026. Aktuelle Version im Modul-Hub: **0.3.1**. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Mit **Radiostream** wird die Musiksammlung auf deinem NAS zum eigenen Radiosender. 📻 Das Modul liest die Sammlung ein, spielt daraus ein Programm und stellt eine eigene Seite zum Zuhören bereit.

## Was es kann
- **Bibliothek:** Die Musik bleibt auf dem NAS und wird nur gelesen. Du suchst nach Künstler, Titel oder Album, filterst nach Genre, Jahrzehnt und Format und hörst jeden Titel im Browser vor.
- **Programm:** Es läuft **Alles** (zufällig aus der ganzen Bibliothek), eine **Playlist** oder ein **Mix** nach Regeln, zum Beispiel bestimmte Genres, Interpreten, Jahrzehnte oder Ordner.
- **Als Nächstes:** Titel in der Warteschlange laufen vor dem Programm.
- **Sender:** starten, stoppen, Titel überspringen. Du siehst, was zuletzt lief und wie viele gerade zuhören.
- **Hörer-Seite:** eine schlichte Seite mit Abspielknopf, Lautstärke, „Jetzt läuft“ und „Zuletzt gespielt“. Sie läuft auf einem eigenen Port und braucht keine Anmeldung.

## So startest du
1. Ein Admin installiert das Modul im Bereich **Admin** unter **Module**. Dabei werden die Sendeprogramme Icecast und Liquidsoap eingerichtet. Der Sendebetrieb braucht einen Linux-Server.
2. Unter **Credentials** einen Zugang vom Typ **Basic Auth (user:pass)** für die Musik-Freigabe anlegen. Im Modul steht er dann unter „Zugang aus dem Safe“ zur Wahl.
3. **Radiostream** öffnen, Reiter **Quelle**: Adresse der Freigabe eintragen (beginnt mit `smb://`), Zugang wählen, **Verbindung prüfen**, speichern und **Jetzt einlesen**. Das Einlesen läuft im Hintergrund.
4. Reiter **Sender**: **Sender starten**. Über **Hörer-Seite öffnen** kommst du zum Player.

## 💡 Drei Beispiele

## Das Küchenradio
Du startest den Sender und öffnest die Hörer-Seite auf dem Tablet in der Küche. Läuft **Alles**, spielt der Sender zufällig quer durch die Sammlung.

## Der 80er-Abend
Im Reiter **Programm** legst du einen neuen Mix an und wählst das Jahrzehnt und ein paar Genres. Das Modul zeigt, wie viele Titel passen. Mit **Jetzt spielen** schaltet der Sender nach dem laufenden Titel um.

## Der Wunschtitel
Jemand wünscht sich ein Lied. Du suchst es in der Bibliothek und wählst **Als Nächstes spielen**. Es läuft vor dem Programm, danach geht es normal weiter.

## 🧠 Gut zu wissen
- **Rechte:** Nach der Installation dürfen nur Admins das Modul nutzen. Es gibt drei Rechte: Radiostream nutzen, Sender steuern und Moderieren (Programm, Playlisten, Mixe, Warteschlange). Die Musikquelle richtet immer ein Admin ein.
- **Abwechslung:** Derselbe Künstler kommt frühestens nach 60 Minuten wieder, derselbe Titel frühestens nach 3 Tagen. Beides ist einstellbar.
- **Klang:** Die Titel werden überblendet und auf gleiche Lautheit gebracht. Der Stream ist MP3 mit 192 kbit/s.
- **Hörbücher:** Genres und Ordner lassen sich von **Alles** ausschließen. In Playlisten und Mixen kannst du sie trotzdem spielen.
- **Wer darf zuhören:** alle (auch aus dem Internet), nur Heimnetz und Tailscale oder niemand. Voreingestellt sind alle, Port 8800 und höchstens 50 Hörer gleichzeitig. Den Port im Router gibst du selbst frei, das macht HydraHive nicht.
- **Abgeschottet:** Die Hörer-Seite kennt nur den Player, den Stream und „Jetzt läuft“. Zu HydraHive selbst führt von dort kein Weg.
- **Neue Musik:** Jede Nacht um 4 Uhr liest das Radio neue und geänderte Titel nach.

## 🗺️ Was noch kommt
Geplant, aber noch nicht gebaut: ein Live-Studio mit Mikrofon im Browser und Jingles, das Senden an externe Sender und ein Sendeplan nach Zeitfenstern.

## 🔗 Passt dazu
- [[Musicplayer|Musik]] · [[Credentials|Credentials]] · [[Freigaben & Gruppen|Freigaben-und-Gruppen]]

*Stand: Radiostream 0.3.0, 13.11.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
