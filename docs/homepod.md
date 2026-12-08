# HomePod mini ansteuern

## Das Problem

Apple bietet keine offizielle Schnittstelle, mit der ein Fremdgerät gezielt einen bestimmten Titel oder ein Album aus Apple Music auf einem HomePod starten kann.

## Was einfach geht

Mit [pyatv](https://pyatv.dev/) (Python) kann die Bridge per AirPlay:

- Play/Pause, vor/zurück
- Lautstärke setzen
- „Was läuft gerade?“ abfragen

## Wege zum gezielten Starten von Inhalten (zu prüfen)

| Weg | Idee | Einschätzung |
|---|---|---|
| Kurzbefehle auf Mac/iPhone | Die Bridge löst einen Kurzbefehl aus, der „Album X auf HomePod abspielen“ ausführt | Vielversprechend, braucht ein Apple-Gerät, das immer an ist |
| Home Assistant | Apple-TV-/HomePod-Integration (basiert auf pyatv) | Gut für die Steuerung, gezieltes Starten eingeschränkt |
| AirPlay-Streaming von der Bridge | Die Bridge streamt eigene Audiodateien (z. B. gekaufte Hörspiele) per AirPlay an den HomePod | Unabhängig von Apple Music, Inhalte müssen lokal vorliegen |

## Nächster Schritt

Einen kleinen Versuchsaufbau mit pyatv und einem Kurzbefehl machen, um zu prüfen, welcher Weg zuverlässig funktioniert.
