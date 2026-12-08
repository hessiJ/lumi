# Architektur

## Komponenten

### 1. Lumi-Gerät (ESP32-S3)

- Zeigt Kacheln, Wetter und Termine auf dem e-Paper-Display an.
- Liest Joystick-Eingaben.
- Nimmt Sprache auf: Das Aktivierungswort wird lokal erkannt, die eigentliche Erkennung läuft auf der Bridge.
- Spricht per WLAN mit der Bridge (z. B. HTTP oder MQTT).
- Läuft mit Akku und schläft, wann immer möglich (e-Paper braucht im Ruhezustand keinen Strom).

### 2. Bridge

Ein kleiner Dienst im Heimnetz, zum Beispiel auf einem Raspberry Pi, als Home-Assistant-Add-on oder auf einem Mac. Er übernimmt alles, was für den ESP32 zu schwer ist:

- **HomePod-Steuerung** über AirPlay (siehe [homepod.md](homepod.md))
- **Wetter**, z. B. über [Open-Meteo](https://open-meteo.com/) (ohne API-Key)
- **Kalender** über einen ICS-Link
- **Spracherkennung**, idealerweise lokal (z. B. Whisper)
- **Inhaltsliste:** die von den Eltern gepflegte Auswahl an Hörspielen und Musik

### 3. HomePod mini

Spielt die Inhalte ab. Lumi selbst hat keinen eigenen Lautsprecher für Musik.

## Ablauf: „Hörspiel starten“

1. Kind wählt eine Kachel per Joystick oder sagt „Lumi, spiel …“.
2. Lumi schickt die Auswahl an die Bridge.
3. Die Bridge startet die Wiedergabe auf dem HomePod.
4. Die Bridge meldet den aktuellen Titel zurück, und Lumi zeigt ihn an.

## Offene Entscheidungen

- [ ] Wie startet man gezielt Inhalte aus Apple Music auf dem HomePod? → [homepod.md](homepod.md)
- [ ] Plattform für die Bridge (Raspberry Pi, Home Assistant oder Mac)
- [ ] Protokoll zwischen Gerät und Bridge (HTTP oder MQTT)
- [ ] Aktivierungswort lokal auf dem ESP32-S3 (z. B. ESP-SR) oder per Taste
- [ ] Spracherkennung lokal oder in der Cloud
