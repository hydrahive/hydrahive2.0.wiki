# 🎮 Game Studio

> ℹ️ **Stand dieses Textes:** Game Studio 0.5.1, 13.11.2026. Aktuelle Version im Modul-Hub: **0.6.0**. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Das **Game Studio** macht aus einer Spielidee einen eigenen Projekt-Workspace. 🎮 Du beschreibst das Spiel, wählst Godot, Unreal Engine oder Unity und öffnest die Dateien anschließend über Samba in deiner Engine.

## Was es kann
- **Drei Einstiege:** Neues Spiel, bestehendes Projekt übernehmen oder ein Archiv erst untersuchen.
- **Vier Schritte:** Projekt, Details, Spielinhalt und Öffnen.
- **Projekt-Workspace:** Idee, Genre, Zielplattform, Kernaktion und sichtbares Erfolgsziel werden im Workspace gespeichert.
- **Spieldesign:** Markdown-Dokumente anlegen, lesen und gemeinsam mit dem Projektagenten weiterplanen.
- **Unreal:** Für Unreal kann ein echtes Starterprojekt mit `.uproject`, C++-Modul, Spielfigur, Boden und Ziel erzeugt werden.
- **Samba:** Jedes Projekt bekommt eine eigene Freigabe; der Mount-Befehl wird für Linux angezeigt.

## So startest du
1. Ein Admin installiert **Game Studio** unter **Admin → Module** und sorgt dafür, dass Samba bereit ist.
2. **Game Studio** öffnen und **Neues Spiel**, **Projekt übernehmen** oder **Archiv untersuchen** wählen.
3. Engine, optional Unreal-Version, Arbeitstitel und Idee eintragen.
4. Genre und Zielplattform wählen, danach Kernaktion und sichtbares Erfolgsziel beschreiben.
5. Speichern und weiter. Im letzten Schritt die Samba-Freigabe einbinden und den Workspace in der gewählten Engine öffnen.

## 💡 Drei Beispiele

## Der kleine Prototyp
Du wählst **Neues Spiel**, trägst „Leuchtturm im Sturm“ ein und beschreibst: Figur bewegen, Tür erreichen, „Ziel erreicht“ anzeigen. So bleibt der erste spielbare Stand klein und prüfbar.

## Das vorhandene Projekt
Du wählst **Projekt übernehmen**, beschreibst, was bereits existiert und was keinesfalls überschrieben werden darf. Game Studio erfasst den Workspace, ohne vorhandene Arbeit absichtlich zu ersetzen.

## Der Unreal-Start
Nach den vier Schritten erzeugst du das Unreal-Projekt. Danach bindest du die Samba-Freigabe ein, öffnest die `.uproject`-Datei und bestätigst beim ersten Start den Modulbau in Unreal.

## 🧠 Gut zu wissen
- **Zugriff:** Ein Admin legt ein Game-Studio-Projekt an. Lesen und Schreiben richten sich danach nach der Projektfreigabe.
- **Konflikte:** Änderungen speichern mit Versionsnummer. Wurde ein Dokument inzwischen etwa vom Agenten geändert, wird deine Fassung nicht blind überschrieben.
- **Agent:** Der Projektagent ist im Workspace eingebettet und lässt sich über den Agent-Chat öffnen. Ohne Agent gibt es keinen Chat.
- **Dateien:** Spieldesign-Dokumente liegen als Markdown im Projekt-Workspace. Die Freigabe ist projektbezogen.
- **Engines:** Godot, Unreal Engine und Unity sind auswählbar. Automatisch erzeugt wird im aktuellen Stand nur das Unreal-Starterprojekt.
- **Keine Demo-Daten:** Wenn Game Studio nicht laden kann, zeigt es keine erfundenen Beispieldaten.

## 🗺️ Was noch kommt
Game Studio ist aktuell die Arbeitsfläche für Workspace, kurze Spielplanung, Spieldesign-Dokumente und den Projektagenten. Engine-spezifische Generatoren für Godot und Unity sowie weitere Arbeitsläufe sind nicht als fertige Funktion belegt.

## 🔗 Passt dazu
- [[Projekte|Projekte]] · [[Werkstatt|Werkstatt-und-Chat]] · [[Vibe|HydraVR]]

*Stand: Game Studio 0.5.1, 13.11.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
