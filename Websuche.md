# 🔎 Websuche

> ℹ️ **Stand dieses Textes:** HydraHive 2 (Beta), 23.10.2026. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Wenn dein Agent im Netz sucht, kostet das nichts. 🔎 HydraHive bringt mit **SearXNG** eine eigene Suchmaschine mit, die auf deinem Server läuft und die Anfragen an große Suchanbieter weiterreicht. Kein Konto, kein Abo.

## 📰 Nachrichten und Zeitraum
Das Werkzeug `web_search` kann mehr als nur „suche X“:
- **Nachrichten:** Für Aktuelles sucht der Agent gezielt in Nachrichten statt im ganzen Web.
- **Zeitraum:** nur Treffer vom letzten Tag, der letzten Woche, dem letzten Monat oder dem letzten Jahr.
- **Datum:** Ist bekannt, wann ein Treffer erschienen ist, steht es dabei. So erkennt der Agent, ob eine Meldung von heute oder von 2019 ist.
Du musst dafür nichts einstellen. Fragst du *„Was gibt es Neues zu …?“*, nimmt ein guter Agent das von selbst.

## 🎯 Bessere Treffer bei Fachfragen
Bing lieferte bei Fachfragen oft nur Treffer zum ersten Wort. Bei „FLUX.2 klein ComfyUI“ kamen ein Radiosender und eine Pumpenfirma. Darum ist Bing für die allgemeine Suche jetzt aus, dort sucht Yandex. Für Nachrichten bleibt Bing an. Bestehende Installationen bekommen das beim Update. Hast du selbst etwas umgestellt, bleibt deine Wahl.

## 🛟 Tavily als Reserve (optional)
Tavily ist ein Suchdienst mit **1.000 kostenlosen Suchen im Monat**, ohne Kreditkarte (app.tavily.com). Trägst du den Schlüssel ein, springt Tavily ein, wenn
- SearXNG ausfällt oder alle Anbieter sperren, oder
- eine allgemeine Suche weniger als 3 Treffer bringt. Dann ergänzt Tavily die Liste.
Eingetragen wird er unter **Admin → System-Settings → Websuche**.

## 🧠 Gut zu wissen
- Der Agent kann Tavily **nicht** gezielt wählen. Das ist Absicht, damit das Kontingent nicht für Routinesuchen draufgeht.
- Ab **950 Aufrufen im Monat** fragt HydraHive Tavily von selbst nicht mehr, damit das Gratis-Kontingent nie überschritten wird. Zum Monatswechsel geht der Zähler auf 0.
- Der Schlüssel bleibt auf dem Server. Er erscheint nie im Ergebnis und nie im Log.
- Ohne Schlüssel funktioniert alles wie vorher, nur eben ohne Reserve.
- `fetch_url` hat jetzt einen **Text-Modus**: Von einer Webseite kommt dann nur der lesbare Artikeltext beim Agenten an statt des ganzen HTML. Das spart viel Kontext.

## 💡 Zwei Beispiele

## Die Morgenzeitung
*„Was gab es diese Woche Neues zu Ubuntu 26.04?“* Der Agent sucht in den Nachrichten der letzten Woche und nennt zu jedem Treffer das Datum.

## Die Fachfrage
*„Wie viel VRAM braucht Wan 2.2 TI2V 5B?“* Yandex liefert passende Treffer. Kommen zu wenige, ergänzt Tavily die Liste, sofern ein Schlüssel eingetragen ist.

**🔗 Passt dazu:** Werkzeuge & MCP · Deep Research · Credentials

*Stand: HydraHive 2 (Beta), 23.10.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
