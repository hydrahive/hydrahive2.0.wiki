# 📡 Netzwerk

> ℹ️ **Stand dieses Textes:** Netzwerk 0.2.0, 13.11.2026. Aktuelle Version im Modul-Hub: **0.2.0**. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Das Modul **Netzwerk** zeigt dir, wie es deinem Internet und deinem Heimnetz geht. 📡 Es misst rund um die Uhr selbst und liest eine UniFi Dream Machine und eine FRITZ!Box aus. Wenn etwas nicht läuft, hast du Daten, die das belegen.

## Was es kann
- **Übersicht:** eine Ampel für Zuhause, FRITZ!Box und Internet, der Verlauf der letzten 24 Stunden mit Antwortzeit und Verlust und der letzte Geschwindigkeitstest der Dream Machine im Vergleich zu deinem Tarif.
- **Geräte:** Router, Switches und Access Points mit Status, Firmware, Laufzeit, CPU und Speicher, Anschlüssen und Funk.
- **Clients:** alle bekannten Geräte im Netz. Du suchst nach Name, Hersteller oder IP und filterst nach online, offline, Kabel und WLAN.
- **Netz:** der Aufbau als Baum, dazu Netze, WLANs und Portfreigaben.
- **Verkehr:** die Clients mit dem meisten Verkehr und der Verkehr je Gerät und Anschluss.
- **Störungen:** alle Ausfälle als Liste und die Ausfallzeit je Tag für einen wählbaren Zeitraum.

## So startest du
1. Ein Admin installiert das Modul im Bereich **Admin** unter **Module**.
2. Unter **Credentials** den API-Schlüssel der Dream Machine hinterlegen. Als Typ passt **Bearer Token**, **Custom Header** oder **Query Parameter**.
3. **Netzwerk** öffnen, Reiter **Einrichtung**: Adresse der Dream Machine eintragen, den Schlüssel wählen und **Speichern**.
4. **Fingerabdruck abrufen**, mit dem in der Dream Machine vergleichen und bestätigen. Danach **Verbindung testen**.
5. Wer mag, trägt noch die Adresse der FRITZ!Box und den gebuchten Tarif ein.

## 💡 Drei Beispiele

## Der Abend mit Aussetzern
Das Video stockt immer wieder. In der **Übersicht** siehst du am Verlauf, ob Antwortzeit und Verlust zu dieser Zeit hochgingen. Unter **Störungen** steht, wann das Internet weg war und wie lange.

## Das Gespräch mit dem Anbieter
Die Leitung fällt seit Tagen immer wieder aus. Unter **Störungen** wählst du den Zeitraum und siehst die Ausfallzeit je Tag. Damit hast du Zahlen für die Störungsmeldung.

## Das unbekannte Gerät
Im WLAN taucht ein Name auf, den du nicht kennst. Unter **Clients** suchst du danach und siehst Hersteller, IP und an welchem Access Point es hängt.

## 🧠 Gut zu wissen
- **Nur lesen:** Das Modul ändert an der Dream Machine und an der FRITZ!Box nichts.
- **Messung:** Die eigene Messung läuft jede Minute. Die Dream Machine wird alle 5 Minuten und zusätzlich stündlich abgefragt.
- **Kabel oder Mobilfunk:** Hat die FRITZ!Box einen Mobilfunk-Ersatz, erkennt das Modul, über welchen Weg du gerade im Internet bist. Dafür muss die Adresse der FRITZ!Box eingetragen und dort „Statusinformationen über UPnP übertragen“ eingeschaltet sein.
- **Passwörter:** WLAN-Passwörter und andere Schlüssel aus der Dream Machine werden direkt nach dem Abruf verworfen. Sie erscheinen nirgends.
- **Nur das Heimnetz:** Als Adresse sind nur Geräte im eigenen Heimnetz erlaubt.
- **Dream Machine nicht erreichbar:** Dann zeigt das Modul den letzten Stand mit einem Hinweis.
- **Rechte:** Es gibt zwei Rechte, Netzwerk ansehen und Netzwerk einrichten. Nach der Installation haben beide nur Admins.
- **Vorgeschichte:** Eine früher gesicherte Datei der Dream Machine lässt sich unter **Einrichtung** übernehmen.

## 🗺️ Was noch kommt
Geplant, aber noch nicht gebaut: Geräte und Clients verwalten (sperren, umbenennen, neu starten), jeweils mit Bestätigung, und Werkzeuge für Agenten.

## 🔗 Passt dazu
- [[Home Assistant|Home-Assistant]] · [[Credentials|Credentials]] · [[Freigaben & Gruppen|Freigaben-und-Gruppen]]

*Stand: Netzwerk 0.2.0, 13.11.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
