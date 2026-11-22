# ☎️ VoIP

> ℹ️ **Stand dieses Textes:** HydraHive 2 (Beta), 29.09.2026. Aktuelle Version im Modul-Hub: **0.13.0**. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Ein Telefonassistent, der Anrufe annimmt, Aufträge erledigt und Gespräche archiviert. ☎️ Das ist das Ziel des Moduls **VoIP**. Heute steht davon die **Grundlage**, telefonieren kann es noch nicht. Hier ehrlich der Stand.

## ✅ Was heute da ist
- Die Seite **VoIP** mit ihren Bereichen: Übersicht, Telefonaufträge, Gespräche, Archiv, Telefon-Agent, Einstellungen, Mitglieder. Außer Übersicht und Einstellungen zeigen sie noch den Hinweis „wird schrittweise ergänzt“.
- Unter **Einstellungen** gibt es einen **Verbindungstest zur FRITZ!Box**:
 - **Verbindung testen:** Meldet sich eine IP-Telefon-Nebenstelle an der FRITZ!Box an? Ergebnis „Registrierung erfolgreich“ oder ein klarer Fehlergrund.
 - **Eingehenden Anruf testen:** Du rufst innerhalb von 45 Sekunden die Nummer der Nebenstelle an. Der Test nimmt ab, spielt vier Sekunden einen Testton und legt auf. Danach bestätigst du: **Ton gehört** oder **kein Ton**.
- Benutzername und Passwort werden dabei **nicht gespeichert**. Das Passwort verschwindet nach jedem Versuch aus dem Formular.
- Die Adresse der FRITZ!Box ist fest vorgegeben. Getestet werden kann nur gegen diese eine Box im eigenen Netz.

## 🗺️ Geplanter Ausbau
- Ein **eigenes Projekt** pro VoIP-Zugang, mit einem spezialisierten **Telefon-Agenten**.
- **Eingehende Anrufe** und **freigegebene ausgehende Anrufe**.
- Ein **verschlüsseltes Gesprächsarchiv**.
- Eine geführte Einrichtung für FRITZ!Box- und SIP-Zugänge.

## 🧠 Gut zu wissen
- Der Test braucht einen eigenen Telefonie-Testdienst auf dem Server. Läuft der nicht, meldet der Test „Test-Runtime nicht verfügbar“.
- Nebenstellen-Benutzername mindestens 8, Passwort mindestens 12 Zeichen.
- Agenten-Werkzeuge gibt es noch keine.

**🔗 Passt dazu:** Voice · Kommunikation · Projekte

*Stand: HydraHive 2 (Beta), 29.09.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
