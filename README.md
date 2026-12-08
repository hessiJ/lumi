# Lumi

**Ein ruhiger Begleiter für Kinder: Musik, Hörspiele, Wetter und Kalender, ohne Smartphone und Tablet.**

Lumi ist ein kleines Bediengerät mit e-Paper-Display auf Basis eines ESP32-S3. Kinder steuern es per Joystick oder Sprache. Die Wiedergabe läuft über einen HomePod mini. Lumi zeigt nur, was gerade gebraucht wird, hat keine App-Vielfalt, keinen endlosen Feed und kein grelles Display.

Entstanden als Bastelprojekt für meine Tochter. Gedacht als Vorlage für andere Eltern, die etwas Ähnliches bauen wollen.

> **Status:** Frühe Planungsphase. Noch nichts davon ist lauffähig.

## Warum der Name?

- **lumen** (lat.) = Licht: Lumi bringt Licht ins Dunkel, mit Wetter, Terminen und Geschichten.
- **lumi** (finn.) = Schnee: weiß und ruhig wie das e-Paper-Display.

## Ziele

- **Wenig Ablenkung:** wenige, klare Funktionen statt unendlicher Auswahl.
- **Altersgerecht und mit Spaß:** große Symbole, eine freundliche Figur, einfache Bedienung.
- **Neugier wecken:** Kinder sollen spielerisch erleben, wie Technik und KI funktionieren, und dürfen später selbst mitbasteln.
- **Eltern behalten die Kontrolle:** Die Auswahl an Hörspielen und Musik legen die Eltern fest.
- **Privatsphäre:** so viel wie möglich lokal, keine unnötigen Cloud-Dienste.

## Funktionen (geplant)

| Funktion | Beschreibung |
|---|---|
| Hörspiele & Musik | Kuratierte Auswahl als Kacheln, Wiedergabe auf dem HomePod mini |
| Wiedergabesteuerung | Play/Pause, weiter, lauter/leiser (mit Obergrenze) |
| Wetter | Heute und morgen als einfache Symbole |
| Kalender | Was steht heute an? (Kita/Schule, Termine, Geburtstage) |
| Sprache | „Lumi, spiel …“ – einfache Sprachbefehle |
| Joystick | Navigation durch die Kacheln, Auswahl per Druck |

## Aufbau

```
┌─────────────────┐        WLAN        ┌──────────────────────┐   AirPlay   ┌──────────────┐
│  Lumi-Gerät     │ ◄────────────────► │  Bridge              │ ──────────► │ HomePod mini │
│  ESP32-S3       │                    │  (z. B. Raspberry Pi,│             └──────────────┘
│  e-Paper 3,97"  │                    │   Home Assistant     │
│  Joystick, Mic  │                    │   oder Mac)          │ ──► Wetter, Kalender,
│  Akku           │                    └──────────────────────┘     Spracherkennung
└─────────────────┘
```

Details: [docs/architektur.md](docs/architektur.md)

## Repository-Struktur

```
firmware/   Firmware für das ESP32-S3-Gerät (PlatformIO)
bridge/     Dienst, der zwischen Lumi, HomePod und Online-Diensten vermittelt
docs/       Architektur, Hardware, offene Fragen
assets/     Symbole, Figur, Schriften für das e-Paper
```

## Konfiguration und Geheimnisse

In diesem Repository liegen **keine** echten Zugangsdaten. Es gibt nur Beispieldateien mit Platzhaltern, zum Beispiel [`firmware/include/config.example.h`](firmware/include/config.example.h). Kopiere sie nach `config.h` und trage deine eigenen Werte ein. `config.h` wird von Git ignoriert.

## Lizenz

- **Code:** [MIT](LICENSE)
- **Dokumentation, Grafiken, Gehäusedateien:** [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de)

Abhängigkeiten haben eigene Lizenzen. Einige e-Paper-Bibliotheken stehen zum Beispiel unter GPL-3.0. Siehe [docs/lizenzen.md](docs/lizenzen.md).

## Mitmachen

Ideen, Erfahrungen und Anpassungen für andere Boards sind willkommen, gerne als Issue oder Pull Request.
