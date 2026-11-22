# 🗄️ Archiv & Sicherung

> ℹ️ **Stand dieses Textes:** HydraHive 2 (Beta), 23.10.2026. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Früher war „Agent löschen“ endgültig: Gedächtnis, Arbeitsordner, Chats, alles weg. Jetzt fragt HydraHive vorher nach, und der vorausgewählte Weg heißt **„Ins Archiv“**. 🗄️ So geht nichts mehr aus Versehen verloren, auch ganz ohne NAS.

## 🗑️ Der Lösch-Dialog
Beim Löschen eines **Agenten**, **Projekts** oder **Nutzers** hast du zwei Wege:
- **Ins Archiv (empfohlen):** HydraHive packt alles in ein Paket, prüft es per Prüfsumme und löscht **erst danach**.
- **Unwiderruflich löschen:** ohne Sicherung. Dafür musst du den Namen genau eintippen.

Der Dialog zeigt vorher, was betroffen ist: Größe, mitgelöschte Projekte und Agenten, Anzahl der Chats und den freien Platz im Archiv. Reicht der Platz nicht, ist „Ins Archiv“ gesperrt und der Dialog nennt den Grund.
- **Eingehängte Laufwerke** werden ausgehängt, aber nie mit gepackt.
- **VMs, Container und SMB-Verbindungen** bleiben bestehen.
- Beim Löschen eines Nutzers gehen seine Agenten in **fremden** Projekten an den Ersteller des jeweiligen Projekts.

Große Projekte packen eine Weile. Das läuft im Hintergrund, du kannst das Fenster schließen. Der Stand steht unter **Admin → Archiv & Sicherung**.

## 📍 Wo?
**Admin → Archiv & Sicherung.** Dort siehst du Speicherort, Belegung, die Netzwerk-Freigabe und alle archivierten Elemente.

Wo das Archiv liegt und wie es aufs NAS kommt, steht in den Antworten. 👇

## 💾 Speicherort
Standardmäßig liegt das Archiv bei den Projektdaten auf derselben Platte. HydraHive richtet Ordner und Freigabe selbst ein, ganz ohne Terminal.
Mit **„Ort wechseln“** wählst du eine andere Platte (mit Anzeige des freien Platzes). Alles zieht im Hintergrund um und wird geprüft, erst dann wird umgestellt. Darf HydraHive auf der neuen Platte nicht schreiben, hilft der Knopf **„Platte für HydraHive einrichten“**.

## 🌐 Netzwerk-Freigabe
Das Archiv ist als Freigabe **HydraHive_Archiv** im Windows-Explorer oder Finder erreichbar, zum **Lesen und Schreiben**. Adresse, Benutzer und Passwort stehen zum Kopieren im Admin-Fenster.
Was du über das Netz löschst, landet im **Papierkorb** und bleibt dort, bis du ihn im Admin-Fenster leerst. Dafür musst du ein Bestätigungswort eintippen. Die Freigabe lässt sich auch ausschalten.

## 🖥️ Kopie auf einen externen Server (NAS)
Unter **Externer Server (NAS)** trägst du einen SMB-Server ein. Nach **„Verbindung testen“** schaltest du die Kopie ein. Dann wird jedes Paket zusätzlich dorthin kopiert, zurückgelesen und verglichen.
Ist das NAS einmal weg, geht Löschen trotzdem. Die Kopie holt HydraHive von selbst nach: nach 1, 5 und 30 Minuten, danach stündlich.
Liegt ein Paket sicher auf dem Server, kannst du die **lokale Kopie löschen** und so Platz sparen.

## 💡 Drei Beispiele

## Der Ausgemusterte
Dein alter Test-Agent stört nur noch in der Liste. Du löschst ihn **ins Archiv**. Sein Gedächtnis und sein Arbeitsordner liegen danach als Paket in der Freigabe. Brauchst du doch noch etwas daraus, holst du es dir per Explorer.

## Das fertige Projekt
Das Garten-Projekt ist abgeschlossen. Du löschst es ins Archiv, und das NAS im Keller bekommt automatisch eine geprüfte Kopie. Auf dem Server gibt **„Lokale Kopie löschen“** den Platz wieder frei.

## Der Frühjahrsputz
Unter **Waisen** zeigt HydraHive Arbeitsordner ohne Agenten und Agenten ohne Projekt. **„Aufräumen“** entfernt leere Ordner. Alles mit Inhalt kommt vorher ins Archiv.

## 🧠 Gut zu wissen
- Neben jedem Paket liegt eine `.json` mit Name, Art, Besitzer, Datum, Grund, Größe und Prüfsumme. Die lässt sich auch im Explorer lesen.
- Das Archiv ist **nicht** Teil des System-Backups, sonst stünde jedes Mal das ganze Archiv im Backup.
- Chats im Datamining bleiben nach dem Löschen erhalten.
- Agenten haben kein Werkzeug zum Löschen von Agenten oder Projekten.
- **Wiederherstellen per Knopf kommt noch.** Bis dahin liegen die Pakete als Dateien in der Freigabe.

**🔗 Passt dazu:** Projekte · Agenten · Datamining

*Stand: HydraHive 2 (Beta), 23.10.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
