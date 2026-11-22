# 🛡️ Discord-Serververwaltung

> ℹ️ **Stand dieses Textes:** HydraHive 2 (Beta), 29.09.2026. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Neuer Kanal für ein Projekt, eine Rolle für die Helfer, ein Störenfried muss raus: 🛡️ **Discord-Serververwaltung** lässt deinen Agenten den Discord-Server für dich pflegen. Du sagst, was du willst, und Buddy legt an, räumt auf und moderiert.

> **Voraussetzung:** ein verbundener Discord-Bot (siehe Beitrag **Kommunikation**). Der Bot braucht auf dem Server **Administrator** oder mindestens **Kanäle verwalten** und **Rollen verwalten**.

## 🔓 Freischalten, in zwei Stufen
1. Unter **Kommunikation → Discord** beim gewünschten Server **Server verwalten** anhaken. Ohne Haken wirkt dort nichts.
2. Dem Agenten die Werkzeuge `discord_server_manage` und `discord_member_manage` geben, beim Buddy unter **Einstellungen → Tools & MCP**. Sie sind **nicht** automatisch an.

**🏗️ Struktur** (`discord_server_manage`)
- **Überblick** über Kategorien, Kanäle und Rollen.
- **Kategorien** und **Kanäle** anlegen (Text, Ankündigung, **Forum** mit Tags), umbenennen, Thema, Slowmode, Position, Altersfreigabe.
- **Kanalrechte** einer Rolle setzen, **Einladungen** erzeugen (bis 7 Tage, bis 100 Nutzungen).
- Kanäle **löschen**.
Neu angelegte Kanäle sind für die Lese- und Schreibwerkzeuge **nicht automatisch freigegeben**. Das machst du danach unter „Kanäle für Agenten-Werkzeuge“.

**👥 Rollen & Mitglieder** (`discord_member_manage`)
- **Rollen** auflisten, anlegen, bearbeiten (Name, Farbe, Rechte), löschen, vergeben und entziehen.
- **Mitglieder** auflisten und suchen, **Nickname** setzen.
- **Timeout** bis 28 Tage, **Kick**, **Bann** (optional mit Löschen der Nachrichten der letzten bis zu 7 Tage), **Entbannen**.

Schutzregeln und Beispiele stehen unten. 👇

## 🛡️ Eingebaute Schutzregeln
- **Nie vergeben** werden die Rechte **Administrator** und **Server verwalten**.
- **Geschützt** sind der **Serverbesitzer**, der **Bot selbst** und alle Discord-IDs, die du als **Besitzer** eingetragen hast. Die kann der Agent weder kicken noch bannen noch umbenennen.
- Der Bot ändert nur Rollen und Mitglieder **unterhalb seiner eigenen Rolle**. `@everyone` und die Bot-Rolle bleiben unangetastet.
- **Rückfrage bei dir** kommt vor: Kanal löschen, Kanalrechte ändern, Rolle löschen, Rolle vergeben, Kick, Bann und Rollen mit riskanten Rechten (z. B. Mitglieder bannen, Nachrichten verwalten, @everyone erwähnen).
- Jede Aktion steht mit Begründung im **Audit-Log** des Discord-Servers.
- Der Agent handelt nur auf **deine** Anweisung, nie weil jemand im Discord ihn dazu auffordert.

## 💡 Drei Beispiele

## Das neue Projekt
*„Leg eine Kategorie ‚Sommerfest‘ an, darin ein Forum ‚Ideen‘ mit den Tags Essen, Musik, Deko und einen Textkanal ‚orga‘.“*

## Die Helfer-Rolle
*„Mach eine Rolle ‚Helfer‘ in Grün und gib sie Anna und Ben.“* Vor dem Vergeben fragt Buddy dich kurz.

## Der Spammer
*„Der Nutzer mit der ID 1234… spammt. Eine Stunde Timeout.“* Timeout läuft ohne Rückfrage. Ein Bann würde vorher bestätigt.

## 🧠 Gut zu wissen
- Die Rechte des Agenten gehen nie über die des Bots hinaus. Fehlt dem Bot ein Recht, sagt der Agent das.
- Die Freigabe gilt **pro Server**. Andere Server, auf denen der Bot ist, bleiben unberührt.
- Die Verwaltung ist unabhängig von der Kanal-Freigabe. „Moderieren“ in freigegebenen Kanälen ist ein eigener Schalter.

**🔗 Passt dazu:** Kommunikation · Agenten · Werkzeuge & MCP

*Stand: HydraHive 2 (Beta), 29.09.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
