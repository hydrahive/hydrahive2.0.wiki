# 🎫 Tickets

> ℹ️ **Stand dieses Textes:** HydraHive 2 (Beta), 29.09.2026. Aktuelle Version im Modul-Hub: **0.9.4**. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Der Drucker im Büro spinnt, ein Kunde hat angerufen, das Update muss noch getestet werden: 🎫 **Tickets** ist das interne Ticketsystem für dein Team. Jeder Vorgang bekommt eine Nummer, jemanden, der sich kümmert, und einen Verlauf. Nichts geht mehr im Chat verloren.

> **Intern:** Tickets sind für die Nutzer deiner HydraHive-Instanz gedacht. **Alle** angemeldeten Nutzer können alle Tickets lesen und kommentieren. Kunden sehen nichts, Mail-Eingang gibt es nicht.

## 📥 Posteingang
Oben fünf Kacheln auf einen Blick: **Offen**, **Überfällig**, **Bald fällig**, **Meine Tickets**, **Ohne Zuweisung**. Links die Liste mit Suche und Filtern nach Status und Priorität. Deine Lieblingsfilter speicherst du als **Ansicht**. Mehrere Tickets markieren und die Priorität in einem Rutsch ändern geht auch.

## 🎫 Ein Ticket
- **Titel, Beschreibung, Kategorie**, dazu die **Priorität** Niedrig, Normal, Hoch oder Dringend.
- **Status** mit festem Ablauf: Offen → Triage → In Arbeit → Wartet → Gelöst → Geschlossen, oder Abgebrochen. Übersprungen werden darf nicht alles, z. B. geht nichts direkt von Offen auf Gelöst.
- **Team** und **Zuständige Person**, **interne Kommentare**, **Anhänge** bis 25 MB.
- Ein **Verlauf**, der jede Änderung festhält.
- Verknüpfbar mit **Projekt**, **Aufgabe** oder **Chat-Session**.

## ⏱ Fristen (SLA)
Jede Priorität hat eine Frist für die erste Reaktion und eine für die Lösung. Ab Werk sind das bei **Dringend 4 h / 24 h**, bei **Hoch 8 h / 3 Tage**, bei **Normal 1 / 5 Tage** und bei **Niedrig 3 / 10 Tage**. Der Admin passt das im **SLA-Profil** an. Eine Fälligkeit lässt sich pro Ticket auch von Hand setzen.

GitHub, Agenten und Benachrichtigungen findest du unten. 👇

## 👥 Teams
Der Admin legt Teams an und nimmt Mitglieder auf, als **Mitglied** oder **Lead**. Ein Team-Lead verwaltet danach sein Team selbst. Bearbeiten dürfen ein Ticket: wer es angelegt hat, wem es zugewiesen ist, das Team des Tickets und der Admin. Kommentieren dürfen alle.

## 🔔 Benachrichtigungen
Die **Glocke** zeigt Neues zu deinen Tickets und denen deines Teams, dazu **überfällige** Tickets und **gerissene Fristen**. Nur in HydraHive, nicht per Mail oder Handy.

## 🐙 GitHub-Workbench
Du verbindest ein Projekt mit einem **GitHub-Repository**. Den Zugang liefert der Git-Token des Projekts oder ein eigenes GitHub-Credential. Dann siehst du dort die **Issues** und das **Project-Board**, **importierst** Issues als Tickets und verknüpfst Tickets mit Issues. Der Modus legt fest, was HydraHive darf: **Nur lesen** oder **Push**, also Status und Board-Felder auch auf GitHub ändern. Neues von GitHub holst du mit **Jetzt synchronisieren**.

## 🤖 Was deine Agenten damit tun können
Jeder Buddy bzw. Hauptagent bekommt `ticket_list`, `ticket_read`, `ticket_create`, `ticket_comment`, `ticket_update` und `ticket_create_task`, dazu Lese- und Verknüpfungs-Werkzeuge für GitHub. Er handelt **mit deinen Rechten**, im Verlauf steht „Agent“.

## 💡 Drei Beispiele
**Die Rückmeldung:** *„Mach ein Ticket: Login auf dem Tablet hängt, Priorität hoch, Team Support.“* Buddy legt es an, das Team sieht es in der Glocke.
**Der Wochenrückblick:** *„Welche Tickets sind überfällig, und wem gehören sie?“*
**Vom Ticket zur Arbeit:** *„Mach aus Ticket 42 eine Aufgabe für mich.“* Die Aufgabe ist mit dem Ticket verknüpft.

## 🧠 Gut zu wissen
- Tickets werden nicht gelöscht, sondern **abgebrochen** oder **geschlossen**. Der Verlauf bleibt vollständig.
- Fristen zählen rund um die Uhr, auch am Wochenende.

**🔗 Passt dazu:** Aufgaben · Projekte · Credentials · Buddy

*Stand: HydraHive 2 (Beta), 29.09.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
