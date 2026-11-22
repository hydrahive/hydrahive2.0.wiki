# 🔒 Vault

> ℹ️ **Stand dieses Textes:** HydraHive 2 (Beta), 23.10.2026. Neuere Funktionen fehlen hier eventuell. Die Seite wird nach und nach auf den aktuellen Stand gebracht.

Deine Arztbefunde, dein Krypto-Depot und deine API-Schlüssel gehen niemanden etwas an. Auch nicht die Person, die kurz an deinem Rechner sitzt, während du eingeloggt bist. 🔒 Dafür gibt es den **Vault**: eine eigene **PIN**, die sensible Bereiche zusätzlich zum Login absperrt.

## 🗂️ Was hinter der PIN liegt
- **Meine Akte** (Patientenakte)
- **Cryptoboard**
- **Haushaltsbuch**
- **Recht**
- **Zugangsdaten** (Credentials)
Die Module sind nur gesperrt, wenn sie installiert sind.

## 📍 Wo?
Im **Vault-Cockpit** findest du Akte, Cryptoboard, Haushaltsbuch und Zugangsdaten an einem Ort. Recht ist genauso gesperrt, steht aber nicht im Cockpit. Beim ersten Öffnen eines Bereichs fragt HydraHive nach der PIN.

## 🔑 PIN festlegen
6 bis 12 Ziffern. Zur Sicherheit gibst du dabei einmal dein Login-Passwort ein. Die PIN gehört nur dir, auch der Admin kennt sie nicht.

## ⏱️ Wie lange bleibt der Vault offen?
- Nach **15 Minuten ohne Nutzung** sperrt er wieder von selbst.
- Spätestens nach **8 Stunden** ist er zu, auch wenn du die ganze Zeit darin arbeitest.
- Oben in der Kopfleiste steht **„Entsperrt · noch X min“**. Mit **„Jetzt sperren“** schließt du ihn sofort, etwa bevor du den Platz verlässt.

Was bei falscher PIN passiert und was die PIN *nicht* schützt, steht in den Antworten. 👇

## 🚫 Falsche PIN
Nach **5 Fehlversuchen in 15 Minuten** nimmt HydraHive 15 Minuten lang keine PIN mehr an.

## 🤔 PIN vergessen?
Klick auf **„PIN vergessen?“**, gib dein Login-Passwort ein und lege eine neue PIN fest. Deine Daten bleiben dabei erhalten.
Weißt du auch das Passwort nicht mehr, kann der Admin in der **Benutzer**-Verwaltung **„Vault-PIN zurücksetzen“** wählen. Er erfährt deine PIN dabei nie und kann auch keine für dich setzen. Beim nächsten Öffnen legst du selbst eine neue fest.

## 🧠 Ehrlich gesagt: das schützt die PIN NICHT
- Die PIN schützt das **Ansehen in der Oberfläche**. Dein **Buddy** kann mit seinen Werkzeugen auch bei gesperrtem Vault in Akte und Finanzen lesen. Das ist Absicht, damit er dir Fragen dazu beantworten kann.
- Zugriffe mit **API-Schlüssel** (Hintergrund-Dienste) brauchen keine PIN.

## 🛡️ Was zusätzlich schützt
- Projekt-Agenten und Spezialisten kommen standardmäßig nicht an Gesundheits- und Privatdaten.
- Agenten mit Außenwirkung (Mail, Discord, Shell …) kommen **nie** an Gesundheits- oder Privatdaten.
- Zugangsdaten benutzen Agenten, ohne sie im Klartext zu sehen.

## 🔮 Geplant (noch nicht da)
Ein Protokoll, wer wann die Akte geöffnet hat. Buddy-Zugriffe darin sichtbar. Ein Vault-Chat, der lesen, aber nichts nach außen schicken kann. Befunde als PDF oder Foto hochladen.

**🔗 Passt dazu:** Credentials · Datamining · Gedächtnis

*Stand: HydraHive 2 (Beta), 23.10.2026*

---
*Quelle: HydraHive-Handbuch im Discord. Stand siehe oben; einzelne Details können sich seitdem geändert haben.*
