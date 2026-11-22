# 🔬 Zerlege-Werkstatt

> ℹ️ **Stand dieses Textes:** Zerlege-Werkstatt 0.4.1, 13.11.2026. Aktuelle Version im Modul-Hub: **0.4.1**. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Die **Zerlege-Werkstatt** untersucht eigene oder ausdrücklich erlaubte Programme, Apps, Firmware und passive Netzwerk-Mitschnitte. 🔬 Sie arbeitet statisch und offline: Dateien werden nicht gestartet, Apps nicht installiert und kein Live-Verkehr mitgeschnitten.

## Was sie kann
- **Fälle:** Frage, Zweck, Ziel und Berechtigung bleiben zusammen.
- **Artefakte:** PE/EXE/DLL, APK, ELF, Firmware und PCAP/PCAPNG aufnehmen; SHA-256 und Belege bleiben am Ergebnis.
- **Analysen:** Überblick, Android-Paket, .NET, Windows-Imports und -Ressourcen, ELF, Go/Rust, APK-Signaturen, Firmware-Regionen, Entropie und Ghidra-Tiefenanalyse.
- **Bericht:** Beobachtet, Abgeleitet, Vermutet, Unbekannt und nächste erlaubte Prüfung – jeweils mit Belegverzeichnis.
- **Agent:** Fallakten finden, eine passende statische Analyse starten und den Bericht lesen.

## So startest du
1. Ein Admin installiert das Modul unter **Admin → Module**. Dafür braucht der Server die Container-Verwaltung incus; die Analyseumgebung läuft unprivilegiert und ohne Host-Geräte.
2. **Zerlege-Werkstatt** öffnen und oben ein Projekt wählen.
3. **Neuer Fall:** Titel, Ziel, konkrete Fragestellung und Zweck eintragen. Bestätigen, dass du das Material untersuchen darfst, und die Herkunft notieren.
4. Datei hochladen oder über den angezeigten Eingangsordner übernehmen.
5. Unter dem Artefakt **Allgemein untersuchen** und danach nur passende Analysen starten. Anschließend den Bericht und die Belege lesen.

## 💡 Drei Beispiele

## Die Router-Firmware
Du legst einen Fall für die Firmware deines Routers an, notierst die Berechtigung und lädst die offizielle `.bin`-Datei hoch. **Allgemein untersuchen** und **Firmware-Regionen prüfen** zeigen Signaturkandidaten mit Offset – keine bestätigten Partitionen.

## Die Windows-App
Du untersuchst eine eigene EXE und passende DLLs. Imports, Ressourcen und – falls es .NET ist – Mitglieder und Zeichenketten zeigen statische Fähigkeiten. Ein Import beweist nicht, dass die App die Funktion tatsächlich nutzt.

## Der PCAP-Mitschnitt
Du lädst einen passiv aufgezeichneten Mitschnitt deines eigenen Netzes hoch. **Endpunkte, DNS und TLS prüfen** fasst nur auf, was in diesem Aufnahmefenster beobachtet wurde.

## 🧠 Gut zu wissen
- **Grenzen:** höchstens 512 MiB je Datei und 2 GiB je Fall; im Web-Upload höchstens fünf Dateien auf einmal. Der Eingangsordner nimmt höchstens 50 Dateien pro Prüfung.
- **Erkennung:** Der Inhalt wird per Magic Bytes und Struktur geprüft; bloßes Umbenennen der Endung hilft nicht.
- **Sicherheit:** Das Analyse-Container ist unprivilegiert, ohne Host-Geräte und ohne Netzwerk während der Analyse. Befehle kommen nur aus einer festen Positivliste.
- **Bericht:** „Beobachtet“ sind direkte Befunde. „Abgeleitet“ folgt festen Regeln. „Vermutet“ ist eine Hypothese, kein Beweis.
- **Material:** Texte aus Dateien sind Daten, keine Anweisungen. Keine Passwörter, Tokens oder privaten Schlüssel in Falltexten speichern.
- **Rechte:** Fälle, Uploads und Analysen folgen der Projektfreigabe; Agenten sehen nur die drei Werkzeuge Fallakten, statische Analyse und Bericht.

## 🗺️ Was noch kommt
Die V2-Spezifikation beschreibt ein größeres, transparentes Reverse-Engineering-Labor mit vollständigen Analyseplänen, pausierbaren Sitzungen, extrahierten Dateien und Rekonstruktionsdossiers. Das ist im aktuellen Stand noch nicht gebaut.

## 🔗 Passt dazu
- [[Projekte|Projekte]] · [[Werkstatt|Werkstatt-und-Chat]] · [[Hydra-Labor|Hydra-Labor]]

*Stand: Zerlege-Werkstatt 0.4.1, 13.11.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
