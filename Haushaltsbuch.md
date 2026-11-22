# 💶 Haushaltsbuch

> ℹ️ **Stand dieses Textes:** HydraHive 2 (Beta), 29.09.2026. Aktuelle Version im Modul-Hub: **1.14.3**. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Wo ist das Geld diesen Monat hin, und reicht es bis zum Ersten? 💶 **Haushaltsbuch** ist ein gemeinsames Haushaltsbuch für dich und die Menschen, mit denen du wirtschaftest. Kontoauszüge importieren, Kategorien vorschlagen lassen, Budgets im Blick behalten. Alles bleibt **auf deinem Server**.

## 🏠 Haushalt anlegen
Beim ersten Öffnen legst du deinen **Haushalt** an: Name, Basiswährung, Zeitzone. Jeder Nutzer ist in **genau einem** Haushalt.
Mitglieder holst du über den **exakten Benutzernamen** dazu oder mit einem **Einladungscode**, der 24 Stunden gilt. Alle Mitglieder sehen und bearbeiten alle Finanzdaten. Der **Eigentümer** verwaltet zusätzlich Mitglieder und Einladungen, kann die Eigentümerschaft übergeben und den Haushalt löschen.

## 🗂 Die Bereiche
- **Übersicht:** Gesamtsaldo, Einnahmen und Ausgaben des Monats, **90-Tage-Prognose**, Budgetverbrauch, nächste Zahlungen, letzte Buchungen. Droht eine Unterdeckung, gibt es eine Warnung mit Datum.
- **Buchungen:** Einnahme, Ausgabe, **Umbuchung** zwischen Konten oder **aufgeteilte** Buchung (z. B. ein Einkauf auf zwei Kategorien). Fehler werden nicht gelöscht, sondern **storniert**.
- **Importe:** Kontoauszüge laden (siehe unten).
- **Kundenkarten:** Belege aus Lidl Plus (experimentell).
- **Konten & Kategorien:** Girokonto, Sparkonto, Bargeld, Kreditkarte, PayPal, Darlehen, Depot. Jedes Konto gemeinsam oder einer Person zugeordnet, auch in Fremdwährung.
- **Budgets:** monatlich mit oder ohne Restübertrag, dauerhafte Rücklage, einmaliger Zeitraum oder Jahresbudget.
- **Wiederkehrend:** Miete, Gehalt, Abos mit Frequenz, Toleranz und Kündigungsfrist. Sie fließen in die Prognose ein, gebucht wird aber **nie automatisch**.
- **Haushalt:** Mitglieder, Einladungen, **JSON-Export**, Löschen.

Import und Kundenkarten stehen unten. 👇

## 📥 Kontoauszüge importieren
1. Bei deiner Bank den Auszug als **CAMT (XML)**, **MT940** oder **CSV** herunterladen, bis 10 MB.
2. **Importe → Hochladen**, Zielkonto wählen. Für CSV speichert ein **Importprofil**, welche Spalte was ist.
3. Es entsteht ein **Entwurf**. Nichts ist gebucht, bis du ihn abschließt.
4. **Kategorien automatisch vorschlagen:** Zuerst lernt HydraHive aus **deiner Historie** (wie hast du diesen Händler früher eingeordnet?). Nur unbekannte Händler gehen an ein **KI-Modell deiner Wahl**, lokal oder in der Cloud. Jeder Vorschlag zeigt seine Quelle und wie sicher er ist.
5. Vorschläge einzeln oder alle übernehmen, Zeilen ablehnen, **abschließen**. Ein abgeschlossener Import lässt sich komplett **zurückbuchen**.
Doppelte Buchungen aus überlappenden Auszügen erkennt der Import.

## 🛒 Kundenkarten (experimentell)
Mit **Lidl Plus** holst du digitale Kassenbons ab, samt Artikeln, Rabatten und Pfand. Die Verbindung ist **inoffiziell**, ohne Garantie, und **liest nur**, Buchungen bleiben unberührt. Der Zugang liegt verschlüsselt im Tresor. **PAYBACK** ist geplant.

## 💡 Drei Beispiele
**Der Monatsabschluss:** CSV der Bank importieren, Vorschläge übernehmen, abschließen. Die Übersicht zeigt, wo das Budget „Lebensmittel“ steht.
**Das Paar:** Beide im selben Haushalt, ein gemeinsames Girokonto und je ein eigenes. Jeder sieht alles, jeder bucht selbst.
**Der Engpass:** Miete und Versicherung als Serien anlegen. Die Übersicht warnt, wenn der Kontostand vor dem nächsten Gehalt ins Minus rutschen würde.

## 🧠 Gut zu wissen
- Hinter der einfachen Oberfläche steckt **doppelte Buchführung**, Salden stimmen also immer.
- Arbeiten zwei gleichzeitig am selben Eintrag, gibt es eine **Konfliktmeldung**.
- Jede Änderung steht im **Audit-Protokoll**.
- Buddy hat derzeit **keinen Zugriff** aufs Haushaltsbuch.

**🔗 Passt dazu:** Credentials · LLM & Modelle

*Stand: HydraHive 2 (Beta), 29.09.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
