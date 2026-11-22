# 🎙️ Voice

> ℹ️ **Stand dieses Textes:** HydraHive 2 (Beta), 29.09.2026. Aktuelle Version im Modul-Hub: **0.8.6**. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

*„OK Nabu, wie wird das Wetter morgen?“* 🎙️ **Voice** verbindet einen **Home Assistant Voice PE**, einen kleinen Lautsprecher mit Mikrofon, **direkt mit HydraHive**, ohne Home Assistant dazwischen. Du sprichst mit der Box, und dein **Buddy** antwortet, mit all seinen Werkzeugen und seinem Gedächtnis.

> **Stand der Dinge:** Die **geführte Einrichtung** einer neuen Box (Firmware, WLAN, Koppeln) gibt es **noch nicht**. Die Seite zeigt diese Schritte zwar schon, bedienen lassen sie sich aber noch nicht. Das Modul ist derzeit für Instanzen, auf denen eine Box bereits **von Hand eingerichtet** ist.

## 🧩 So hängt es zusammen
Box → **Voice-Bridge** (ein Dienst auf dem Server) → Spracherkennung (**Whisper**, lokal) → **dein Buddy** → Sprachausgabe (**Piper**, lokal, oder eine Cloud-Stimme) → Box.
Die lokalen Sprachdienste installiert der Admin unter **System → Voice installieren**.

## 🗂 Die Voicebox-Seite
- **Verlauf:** Was du zur Box gesagt hast und was sie geantwortet hat, laufend aktualisiert. Musik-Wünsche sind mit ♪ markiert.
- **Tippen statt sprechen:** Unten kannst du auch schreiben. Die Antwort erscheint dann nur im Verlauf, die Box bleibt still.
- **Status:** Läuft die Bridge? Ist die Box verbunden?
Ist keine Box erreichbar, zeigt die Seite stattdessen die Einrichtungs-Schritte und einen Knopf **Verbindung erneut prüfen**.

Einstellungen und Beispiele stehen unten. 👇

## ⚙️ Einstellungen
- **Gerät:** Lautstärke, Stumm, Wake-Sound (der kurze Ton nach „OK Nabu“), **Wake-Word-Empfindlichkeit** (niedrig, mittel, hoch), **LED-Ring** mit Helligkeit. Alles wirkt sofort auf der Box.
- **Sprachmodell:** Standardmäßig nutzt die Box das Modell deines Buddys. Hier kannst du ihr ein **eigenes Modell** geben, z. B. ein schnelleres, das beim Sprechen kürzere Wartezeiten hat. Das geht erst nach dem ersten Gespräch.
- **Stimme:** **Lokal** (feste deutsche Stimme, offline und schnell) oder **Cloud** mit Modell- und Stimmenauswahl.
- **Spracherkennung:** zeigt das Whisper-Modell an. Ändern kann es nur der Admin auf dem Server.

## 💡 Drei Beispiele

## Die Küche
*„OK Nabu, was steht heute noch auf meiner Aufgabenliste?“* Buddy liest deine Aufgaben vor, genau wie im Chat.

## Das Wohnzimmer
*„OK Nabu, mach das Licht im Wohnzimmer aus.“* Mit dem Modul **Home Assistant** schaltet Buddy direkt.

## Der ruhige Test
Box stumm, Frage im Verlauf eintippen, Antwort lesen. So probierst du Buddy aus, ohne dass jemand geweckt wird.

## 🧠 Gut zu wissen
- Derzeit gibt es **eine Box pro Instanz**, und sie gehört **einem** Nutzer. Dessen Buddy antwortet.
- Der Verlauf ist für **alle angemeldeten Nutzer** sichtbar. Wer die Box teilt, sollte das wissen.
- Wake-Word ist ab Werk „OK Nabu“.
- Der Button **Voice installieren** unter System richtet nur die Sprachdienste ein, nicht die Box selbst.

**🔗 Passt dazu:** Buddy · Home Assistant · Kommunikation · LLM & Modelle

*Stand: HydraHive 2 (Beta), 29.09.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
