# 🎮 Minigames & Brettspiele

> ℹ️ **Stand dieses Textes:** HydraHive 2 (Beta), 29.09.2026. Aktuelle Version im Modul-Hub: **1.0.5**. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Kurz den Kopf freikriegen, ohne das Fenster zu wechseln. 🎮 HydraHive hat zwei kleine Spiele-Module: **Minigames** für Retro-Spaß und **Brettspiele** mit Schach, auch gegen ein KI-Modell.

> Beide sind **optionale Module**. Der Admin installiert sie unter **Einstellungen → Module**. Danach stehen sie im Menü.

## 🕹️ Minigames
Drei Klassiker: **Snake**, **Space Invaders** und **Frogger**.
- Ein Spiel anklicken, schon geht es los.
- **Steuerung:** Pfeiltasten oder **WASD**. Bei Space Invaders schießt die **Leertaste**.
- Nach dem Ende startet **Leertaste** oder **Enter** neu. **ESC** schließt das Spiel.
- Jede Runde landet in der **Bestenliste**. Gezählt wird pro Person der beste Wert. Schlägst du deinen eigenen Rekord, erscheint „★ Persönlicher Rekord!“.

## ♟️ Brettspiele: Schach
Drei Spielarten:
- **👥 2 Spieler (ein Gerät):** Ihr wechselt euch am selben Bildschirm ab.
- **🤖 Gegen Computer:** Eine eingebaute Schach-Logik rechnet drei Halbzüge voraus. Stark genug für eine lockere Partie.
- **🧠 Gegen ein KI-Modell:** Ein echtes Sprachmodell zieht gegen dich. Das Modell wählst du vorher aus der Liste.
Du spielst **Weiß**, Computer oder KI spielen Schwarz. Figur anklicken, dann das Zielfeld. Rochade und En passant sind dabei. Ein Bauer auf der letzten Reihe wird immer zur Dame.
Oben gibt es **Neue Partie** und **Modus** zum Wechseln.

## 🧠 Wie spielt ein Sprachmodell Schach?
Das Modell bekommt die Stellung und eine **Liste aller erlaubten Züge**. Es darf nur einen davon wählen. Ein unmöglicher Zug kann so nicht passieren.
Liefert das Modell nichts Brauchbares, springt die eingebaute Schach-Logik ein. Unter dem Brett steht dann „**Notzug (Minimax)**“. Die Partie läuft einfach weiter.

## 💡 Drei Beispiele
**Die Kaffeepause:** Eine Runde Snake. Wer knackt heute den Rekord in der Bestenliste?
**Der Modell-Test:** Zwei Modelle nacheinander gegen dich spielen lassen. Wie oft braucht jedes einen Notzug? Das zeigt anschaulich, wie gut ein Modell Regeln einhält.
**Das Duell am Tisch:** Zu zweit am selben Bildschirm Schach spielen, ganz ohne KI.

## 🧠 Gut zu wissen
- Die Spiele laufen komplett **im Browser**. Der Server speichert nur Punkte und Ergebnisse.
- Die **Bestenlisten** sieht jeder Nutzer der Instanz, mit Namen.
- Bei Schach zählt die Bestenliste die **Siege gegen Computer und KI-Modelle**. Partien zu zweit zählen nicht.
- Eine Schachpartie endet mit **Matt oder Patt**. Andere Remis-Regeln (50 Züge, Wiederholung) kennt das Spiel noch nicht. Wenn nichts mehr geht: **Neue Partie**.
- Die Minigames brauchen eine **Tastatur**. Auf dem Handy lassen sie sich noch nicht steuern.
- Jeder Zug eines KI-Modells ist eine kleine Anfrage an das Modell. Bei bezahlten Modellen kostet das ein paar Cent pro Partie.

**🔗 Passt dazu:** LLM & Modelle · Buddy

*Stand: HydraHive 2 (Beta), 29.09.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
