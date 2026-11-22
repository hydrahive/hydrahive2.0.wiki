# ✒️ Storyteller

> ℹ️ **Stand dieses Textes:** HydraHive 2 (Beta), Storyteller 0.14.0, 08.10.2026. Aktuelle Version im Modul-Hub: **0.21.0**. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Ein Roman, an dem du seit Jahren knabberst. Die Familiengeschichte, die Oma erzählt hat. Ein Lernbuch für deinen Kurs: ✒️ **Storyteller** ist deine Schreibwerkstatt für **Bücher und Geschichten**. Die KI hilft beim Schreiben, aber sie **macht nur Vorschläge**. Du entscheidest, was ins Buch kommt.

> **Wichtig:** Ein Buch gehört immer zu einem **Projekt** und liegt dort unter `storyteller/books/`. Mitglieder können es lesen, wer Schreibrechte hat, auch bearbeiten. Das Modul ist anfangs **nur für Admins** freigeschaltet, weitere Nutzer gibt der Admin im **Admin-Cockpit → Freigaben** frei.

## 📖 Ein Buch anlegen
**Neues Buch** → Titel, Art (**Roman, Geschichte, Sachbuch, Lernbuch**), Sprache (Deutsch oder Englisch), Zielgruppe, optional eine Idee. Dann **Wohin?**: ein **eigenes Projekt mit Schreib-Team** (empfohlen, siehe unten) oder ins aktuelle Projekt. Das Buch öffnet sich mit Teil 1 → Kapitel 1 → Szene 1. Bei Sach- und Lernbüchern heißt es „Abschnitt“ statt „Szene“. Zum Ausprobieren: **Beispielbuch laden** („Die Verwandlung“ von Kafka). **Weiterschreiben** auf der Startseite öffnet das zuletzt bearbeitete Buch an der Stelle, wo du aufgehört hast.

## 🖥️ Der Arbeitsplatz
- **Links, Navigator:** Gliederung aus Teilen, Kapiteln und Szenen. Szenen ziehst du mit der Maus oder mit **Alt+↑/↓**, umbenennen mit **F2**. Darunter die Steckbriefe.
- **Mitte, Editor:** immer **eine Szene**, in ruhiger Lesebreite. Deutsche Anführungszeichen „…“ und der Gedankenstrich setzen sich beim Tippen selbst. **Ganzes Kapitel lesen** zeigt alle Szenen am Stück.
- **Rechts, fünf Reiter:** **Szene** (Titel, Zusammenfassung, Perspektive, Stand, Schnappschüsse), **Steckbrief**, **KI**, **Team**, **Notizen**.
- **Unten:** Speicherstand, Wörter (Szene, Kapitel, Buch) und **KI-Anteil**.

Gespeichert wird **automatisch**. **Strg+B**/**Strg+J** blenden die Spalten aus, **Strg+Shift+F** ist der Fokusmodus, **Strg+Shift+K** öffnet den **Chat** neben dem Editor.

Weiter geht's unten. 👇

## 🧑‍🤝‍🧑 Steckbriefe
Für jede **Figur**, jeden **Ort** und jeden **Gegenstand** ein Steckbrief: Name, **Spitznamen**, Beschreibung und freie Eigenschaften (*„Augenfarbe: grün“*). Bei Sach- und Lernbüchern heißen die Gruppen **Begriffe, Personen, Quellen**. Der Reiter **Szene** zeigt, welche Steckbriefe in der Szene vorkommen. Die KI bekommt genau diese mit, wenn der Name oder ein Spitzname im Text steht.
> **Gut zu wissen:** Die KI **hält sich an die Steckbriefe**, auch an falsche. Steht dort „Schwester Gerda“, heißt sie im Text Gerda. Gute Steckbriefe = stimmige Texte.

## 🛡️ Nichts geht verloren
- **Schnappschüsse:** Vor jedem übernommenen KI-Text und vor jedem Wiederherstellen wird die Szene automatisch gesichert, bis zu 50 je Szene. Du kannst jederzeit einen von Hand anlegen und alte Stände zurückholen.
- **Gleichzeitig bearbeiten:** Ändert jemand anderes (oder ein Agent) dieselbe Szene, kommt **„Inzwischen geändert“** mit der Wahl **Neu laden** oder **Meine Fassung behalten**. Die Fassung, die du nicht nimmst, landet als Schnappschuss. Nichts wird still überschrieben.
- **Speichern schlägt fehl?** Die Statusleiste wird rot, der Text bleibt im Fenster.
- **Gelöschte Bücher und Szenen** wandern in den Papierkorb des Projekts (`storyteller/trash`), Szenen samt Schnappschüssen.

## ✨ Die KI: fünf Modi
Im Reiter **KI** wählst du oben den Modus. Die Buchart wählt vor: Roman und Geschichte starten mit **Szene schreiben**, Sach- und Lernbuch mit **Interview**.

**1. Bearbeiten:** Text markieren → **Umschreiben, Ausbauen, Kürzen** oder **Weiterschreiben**. Ohne Markierung schreibt die KI ab dem Cursor weiter. Der Vorschlag erscheint rechts, **Annehmen** mit Strg+Enter, **Ablehnen** mit Esc, oder **Nochmal**. Mit geschickt werden die Szene, die Zusammenfassungen der zwei Szenen davor, die passenden Steckbriefe und Art, Sprache und Zielgruppe des Buchs. Nicht das ganze Buch.

**2. Szene schreiben:** Für eine Szene mit **Zusammenfassung**. Du wählst die Länge (**kurz ~800, mittel ~1.500, lang ~2.500 Wörter** oder frei) und eine **Stilangabe** für das Buch (*„Präteritum, nüchtern, wenig Dialog“*). Die KI schreibt in bis zu 4 Abschnitten, du siehst den Text **live entstehen**. Vorher zeigt sie eine Schätzung der Tokens. Hat die Szene schon Text, kommt das Ergebnis nur als Vorschlag. Nach dem Übernehmen schreibt die KI eine kurze Zusammenfassung, wenn das Feld leer war. Eine eigene bleibt immer stehen.

**3. Kapitel/Buch:** Die KI schreibt **viele Szenen nacheinander im Hintergrund**. Umfang: **dieses Kapitel**, **ab dieser Szene** oder **ganzes Buch**. Du kannst weiterarbeiten oder das Buch schließen, der Fortschritt läuft mit (*„3 von 12 · Gerade: Die Nacht“*). **Abbrechen** geht jederzeit, fertige Szenen bleiben.
- Geschrieben werden nur Szenen **mit Zusammenfassung**. **Leere** Szenen füllt die KI direkt, Szenen mit Text überspringt sie (abschaltbar, dann gibt es einen **Vorschlag an der Szene**).
- **Gliederung aus Idee:** Du gibst Idee, Kapitelzahl und Szenen je Kapitel vor, die KI schlägt Kapitel, Szenen mit Zusammenfassung und neue Steckbriefe vor. Du änderst oder streichst, dann **Übernehmen**. Vorher wird nichts gespeichert.
- **Kosten:** Vor dem Start siehst du eine Schätzung in Tokens (und in Cent, wenn der Tarif bekannt ist) und musst bestätigen. Je Buch lässt sich eine **Kostengrenze** setzen. Wird sie erreicht, endet der Lauf, das Geschriebene bleibt. Pro Buch läuft immer nur ein Lauf.

**4. Interview:** Für Erinnerungen, Sachbuch und Ratgeber. Die KI stellt **Fragen zum Kapitel** (bis 20, du kannst sie ändern und ergänzen). Du antwortest **getippt oder diktiert** 🎤, Stichworte reichen. Dann **Kapitel aus den Antworten schreiben**: Die KI schreibt in **deiner Stimme** und hat die klare Anweisung, **nichts dazuzuerfinden**. Lücken bleiben Lücken.

**5. Im Chat:** Du arbeitest mit einem Agenten am Buch, direkt im Storyteller. Er liest das Buch und legt Text, Szenen-Infos, Steckbriefe oder neue Kapitel als **Vorschlag** ab, mehr dazu unten.

## 📝 Vorschläge
Wo die KI nicht direkt schreiben darf, liegt ein **Vorschlag bereit**, an Szenen und Steckbriefen mit **gelbem Punkt**.
- **Text:** Hinweis über dem Editor → **Ansehen**, **Übernehmen** (vorher ein Schnappschuss) oder **Verwerfen**. Dein Text bleibt, bis du übernimmst. Ist der Vorschlag viel kürzer als die Szene, steht eine **Warnung** dabei.
- **Titel, Zusammenfassung, Perspektive:** im Reiter **Szene** als alt → neu. Du hakst an, was du willst, und klickst **Ausgewählte übernehmen**.
- **Steckbriefe:** neue als Eintrag „Vorschlag“ in der Liste, Änderungen mit gelbem Punkt am Steckbrief. **Anlegen** bzw. **Änderung übernehmen** oder **Verwerfen**.
- **Neue Kapitel:** im Modus **Kapitel/Buch** als Gliederung zum Bearbeiten. **Übernehmen** hängt sie hinten an.

## 🏷️ Herkunft und KI-Anteil
Jede Szene weiß, woher ihr Text kommt: von dir, **KI-Entwurf** oder **KI-Entwurf, bearbeitet**. Die Statusleiste zeigt den **KI-Anteil** des Buchs.

## 🤖 Welches Modell?
Fest eingebaut ist **keins**, sonst gilt das HydraHive-Standardmodell. Je Buch wählbar: **Modell** und **Ghostwriter-Modell**, auch lokale. Erfahrung: **Große Modelle** halten sich besser an Vorgaben, **kleine** schreiben kürzer und erfinden eher.

## 🔧 Werkzeuge der Agenten
`storyteller_books`, `storyteller_outline` (Gliederung, Steckbriefe, offene Hinweise), `storyteller_read` (Szenen, lange in Abschnitten, auch Interviews) und `storyteller_notes` zum Lesen. Zum Vorschlagen: `storyteller_propose_text` (Szenentext), `…_scene_info` (Titel, Zusammenfassung, Perspektive), `…_entity` (Steckbrief), `…_outline` (neue Kapitel). Dazu `storyteller_note` für Hinweise und Notizen. **Direkt ändern kann kein Agent etwas.**

## 👥 Das Schreib-Team
Mit **Neues Buch → Eigenes Projekt mit Schreib-Team** bekommt das Buch ein eigenes Projekt mit Namen des Buchs. Darin arbeiten:
- **Autor:** dein Chat-Partner. Er schreibt mit dir, plant und gibt den Helfern Aufträge, die im Hintergrund laufen. Danach fasst er dir die Ergebnisse zusammen.
- **Sieben Helfer:** **Plausibilität** (Widersprüche zu Steckbriefen und Zeitlinie), **Recherche** (Sachfragen mit Quellen, im Netz), **Lektor** (Stil, Wiederholungen, KI-Floskeln), **Kritiker** (Logiklücken, Spannung), **Kreativ** (Wendungen, Alternativen), **Struktur** (Aufbau, Tempo) und **Steckbrief-Pfleger** (neue Fakten in die Steckbriefe).

Alle nutzen das Modell des Buchs, sonst das HydraHive-Standardmodell. Das Team hat **keine Shell, keine Dateien, kein Git**, es schreibt nur und ändert nichts direkt. Löschst du das Buch, bleiben Projekt und Team, die löschst du im Projekt-Cockpit.
> **Freigabe:** Anfangs nur für Admins, für andere gibt es **„Storyteller: Buch als eigenes Projekt mit Schreib-Team anlegen“**.

## 📌 Reiter „Team“: Hinweise und Notizen
Die Helfer legen ihre Ergebnisse hier ab: **Hinweise** (ein Befund an einer Stelle, z. B. ein Widerspruch) und **Notizen** (Wissen, z. B. Recherche mit Quellen). Anzeigen für **Szene, Kapitel oder Buch**, aufklappen, **Erledigt**, **Verwerfen** oder **Zur Szene**. Im Navigator zeigt eine **Zahl** an der Szene, wie viele Hinweise offen sind.

## 🖱️ Team-Knöpfe: Helfer ohne Chat losschicken
Oben im Reiter **Team**: **Szene prüfen** (Plausibilität), **Lektorat** (Lektor, mit Überarbeitungs-Vorschlag), **Steckbriefe pflegen** (je für die Szene), **Kritisch lesen** und **Aufbau prüfen** (je fürs Kapitel). Vorher siehst du die **Kosten-Schätzung**, dann **Starten**. Während er läuft: **Stoppen**. Danach Status, echte Kosten und Link zum Verlauf. Höchstens 3 Aufträge je Buch gleichzeitig, jeder höchstens 15 Minuten.

## 💬 So startest du den Chat
**Sprechblase** 💬 oben rechts (nur mit Schreibrecht) oder **Strg+Shift+K**: Der Chat öffnet sich **rechts neben dem Editor**, die Breite lässt sich ziehen. Jedes Buch hat seinen eigenen Chat, der Verlauf bleibt. Wer lieber im großen Fenster arbeitet: **KI → Im Chat → Im neuen Tab öffnen**. Neue Vorschläge erscheinen von selbst, geprüft wird alle 10 Sekunden.
> **Buch im bestehenden Projekt?** Dann antwortet dessen Projekt-Agent. Er braucht die Storyteller-Werkzeuge, fehlen sie, schaltet ein Admin sie per Knopf **Werkzeuge zuschalten** dazu. Besser: In der Bücherliste **In eigenes Projekt umziehen** (gleiche Freigabe wie oben). Szenen, Schnappschüsse, Vorschläge, Interviews und Hinweise ziehen mit, erst nach geprüfter Kopie. Im alten Projekt bleibt eine Sicherung im Papierkorb.

## 💡 Drei Beispiele

## Der Krimi
Neues Buch mit Schreib-Team, Idee eintragen → **Gliederung aus Idee** mit 8 Kapiteln → durchsehen, übernehmen. Dann **Kapitel/Buch** für Kapitel 1. Danach im Reiter **Team** auf **Szene prüfen** und **Kritisch lesen** klicken und die Hinweise abarbeiten.

## Omas Geschichte
Sachbuch anlegen, Kapitel „Kindheit auf dem Hof“. Im **Interview** diktiert Oma ihre Antworten, die KI schreibt daraus das Kapitel in ihren Worten, ohne etwas zu erfinden.

## Der Lektor im Chat
*„Lies Szene 3 und mach den Dialog zwischen Anna und dem Kommissar knapper, ohne den Inhalt zu ändern.“* Der Autor liest, legt einen Vorschlag mit Notiz ab, du vergleichst und entscheidest.

## 🧠 Gut zu wissen
- Bücher sind ganz normale **Markdown- und JSON-Dateien im Projekt**. Du kannst sie mit dem Projekt sichern und versionieren, und Agenten können sie lesen.
- Grenzen: 200 KB je Szene, 2.000 Szenen je Buch, 200 Szenen je Hintergrund-Lauf, 500 offene Hinweise je Buch.
- Token-Zahlen sind **geschätzt** (darum „ca.“). Bei Abo-Login gibt es keine Euro-Angabe, aber dein Nutzungslimit zählt mit. Aufträge an die Helfer kosten ebenfalls.
- Die KI soll **eigenständig formulieren** und keine bekannten Texte anderer Autoren abschreiben. Prüfen kann sie das gegen fremde Werke nicht.

**🔗 Passt dazu:** Projekte · Agenten · LLM & Modelle · Voice · Atelier

*Stand: HydraHive 2 (Beta), Storyteller 0.14.0, 08.10.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
