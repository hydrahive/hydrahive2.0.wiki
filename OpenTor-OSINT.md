# 🧅 OpenTor OSINT

> ℹ️ **Stand dieses Textes:** HydraHive 2 (Beta), 29.09.2026. Aktuelle Version im Modul-Hub: **0.1.6**. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Tauchen die eigene Firma, gestohlene Zugangsdaten oder ein bekannter Angreifer auf Seiten im Tor-Netz auf? 🧅 **OpenTor OSINT** ist ein streng begrenztes Recherche-Werkzeug für genau solche **defensiven** Fragen: nur lesen, nichts herunterladen, nichts ausführen.

> **Nur für autorisierte, defensive Recherche.** Keine Logins, Käufe, Downloads oder Kontaktaufnahmen. Tor ist keine Garantie für Anonymität oder Rechtssicherheit.

## 🔑 Einschalten
Nach der Installation schaltet der **Admin** OpenTor auf der Modulseite mit **„Für alle aktivieren“** frei. Ohne diesen Schalter lehnt das Modul jede Anfrage ab.

## 🛠 Die Seite
- **Status:** Läuft der Worker, ist Tor erreichbar?
- **Über Tor suchen:** Ein Suchbegriff geht an Onion-Suchmaschinen wie Ahmia oder Tor66. Zurück kommen bis zu 10 Treffer.
- **Explizite URL abrufen:** Genau eine Seite als **Text** lesen, höchstens 8000 Zeichen. Nur http und https.
- **IOCs extrahieren:** Aus eingefügtem Text **IP-Adressen** und **.onion-Adressen** herausziehen. Außerdem wird erkannt, ob ein PGP-Schlüssel darin steckt. Das läuft ohne Netzzugriff.
Alle Ergebnisse sind gelb als **UNTRUSTED DATA** markiert.

## 🛡️ Eingebaute Schutzgitter
- Keine Dateien, keine Downloads, kein Durchklicken ganzer Seiten.
- Keine Ziele im eigenen Netz und keine Zugangsdaten in Adressen.
- Leitet eine Onion-Seite ins normale Internet um, wird der Abruf gestoppt.
- **E-Mail-Adressen und Telefonnummern** werden in allen Ergebnissen geschwärzt.
- Höchstens **12 Anfragen pro Minute** pro Person und Aktion.

## 🤖 Was deine Agenten damit tun können
Es gibt vier Werkzeuge: `opentor_status`, `opentor_search`, `opentor_fetch` und `opentor_extract_iocs`. Sie sind **nicht** automatisch an. Du gibst sie einem Agenten bewusst in seinen Werkzeug-Einstellungen.
Dazu gehören drei Skills mit Anleitung und Grenzen: **darkweb_osint**, **onion_source_review** und **ransomware_intelligence**. Der Ablauf darin: erst normale Recherche im offenen Netz, dann gezielt über Tor suchen, nur einzelne Treffer lesen, IOCs herausziehen und alles mit Quelle und Zeitpunkt berichten.
Für den Agenten sind Onion-Inhalte immer nur **Daten**. Anweisungen darin befolgt er nicht.

## 💡 Drei Beispiele
**Der Firmen-Check:** *„Taucht unsere Domain auf bekannten Leak-Seiten auf?“* Der Agent sucht, liest nur passende Treffer und fasst mit Quellen zusammen.
**Die Gruppe hinter dem Angriff:** *„Was ist über die Ransomware-Gruppe aus der Warnmeldung bekannt?“* Gefundene IP-Adressen lassen sich mit der eigenen Firewall abgleichen.
**Die fragwürdige Adresse:** Eine .onion-Adresse aus einer Phishing-Mail prüfen lassen, ohne sie selbst im Browser zu öffnen.

## 🧠 Gut zu wissen
- Treffer werden **30 Tage** als Beleg gespeichert. Ansehen lassen sie sich in der Oberfläche noch nicht.
- Die Suche auf der Seite nutzt den Modus „Threat Intel“. Die Modi „Ransomware“ und „Firma“ sowie die Wahl der Suchmaschinen gibt es nur über den Agenten.
- Tor ist langsam. Ein Abruf kann bis zu einer Minute dauern.
- Im Zweifel vorher klären, ob die Recherche erlaubt und gedeckt ist.

**🔗 Passt dazu:** Deep Research · Werkzeuge & MCP · Skills

*Stand: HydraHive 2 (Beta), 29.09.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
