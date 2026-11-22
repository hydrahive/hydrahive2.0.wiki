# 🛡️ AI-Sicherheit

> ℹ️ **Stand dieses Textes:** HydraHive 2 (Beta), 29.09.2026. Aktuelle Version im Modul-Hub: **0.2.3**. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Lokale KI-Dienste wie Ollama oder ein eigener Modell-Server laufen oft wochenlang, ohne dass jemand prüft, ob sie angreifbar sind. 🛡️ **AI-Sicherheit** verbindet HydraHive mit dem Open-Source-Scanner **AI-Infra-Guard** (Tencent Zhuque Lab) und prüft solche Dienste auf **bekannte Schwachstellen**.

> Ein Werkzeug für **Administratoren**. Nur sie sehen es, im Bereich **Infrastruktur**.

## 🛠 Die Seite
- **Zustand:** Ist der Scanner eingerichtet und erreichbar?
- **Freigegebenes Ziel:** Auswahl aus der Liste der erlaubten Dienste, dann **Scan starten**.
- **Letzte Scans:** Status („Scan läuft…“), danach der **Report**.

## 🔒 Bewusst eng gebaut
- Gescannt werden nur Ziele, die der Admin **ausdrücklich freigibt**, genau mit Adresse und Port. Ohne Freigabe ist nichts scanbar.
- Heute gibt es nur den **Infrastruktur-Scan**. Aktive Angriffe auf Modelle (Jailbreak-Prompts) und das Hochladen von Quellcode sind absichtlich nicht dabei.
- Passwörter, Tokens und API-Schlüssel werden im Report **geschwärzt**, bevor er gespeichert wird.
- Der Scanner läuft **getrennt** von HydraHive. HydraHive startet ihn nicht selbst und gibt ihm keinen Zugriff auf Docker.

## ⚙️ Einrichtung (heute noch für Technikfreunde)
1. AI-Infra-Guard auf dem Server betreiben, **nur lokal erreichbar**. Der Scanner hat von sich aus keinen Login.
2. Adresse und freigegebene Ziele über Umgebungsvariablen setzen, z. B. `HH_AI_SECURITY_AIG_URL=http://127.0.0.1:8088` und `HH_AI_SECURITY_TARGETS=http://127.0.0.1:11434`.
3. HydraHive neu starten, danach erscheinen die Ziele auf der Seite.

## 💡 Drei Beispiele
**Der Ollama-Check:** Nach einem Update von Ollama kurz scannen, ob die Version bekannte Lücken hat.
**Der neue Modell-Server:** Ein frisch aufgesetzter Dienst wird freigegeben und einmal geprüft, bevor andere ihn nutzen.
**Die Routine:** Einmal im Monat alle freigegebenen Dienste durchgehen und die Reports vergleichen.

## 🧠 Gut zu wissen
- Ohne eingerichteten Scanner zeigt die Seite nur „Kein AI-Infra-Guard ist konfiguriert“. Das ist kein Fehler.
- Eine Einstellung dafür in der Oberfläche gibt es noch nicht. Das kommt in einer späteren Version.
- Es gibt keine Agenten-Werkzeuge. Scans startet der Admin selbst.
- Ein Scan findet **bekannte** Schwachstellen. Er ersetzt kein Update und keine Firewall.
- AI-Infra-Guard steht unter der Apache-2.0-Lizenz.

**🔗 Passt dazu:** LLM & Modelle · VMs & Container · OpenTor OSINT

*Stand: HydraHive 2 (Beta), 29.09.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
