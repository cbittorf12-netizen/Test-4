# ARCADE / ARENA

Statische Spiele-Website für GitHub Pages.

## Spiele
- **CITY DASH:** Stadt-Runner mit tiefer Straßenperspektive, Hindernissen, Sprung und Ducken.
- **PONG ARENA:** Pong gegen vier Bot-Stufen. Bewegung mit W/S, Pfeiltasten oder Maus/Touch.
- **PIXEL DUEL:** Online-1v1 mit fünfstelligem Raumcode, Charakter-Looks, drei wechselnden Arenen und Power-ups (Heilung, Schild, Schnellfeuer). Auf Touch-Geräten gibt es einen linken Bewegungs-Joystick und rechts ein Ziel-/Feuer-Pad mit gepunkteter Zielhilfe.

## Veröffentlichung
1. Alle Dateien dieses Ordners in dein GitHub-Repository hochladen.
2. In GitHub unter **Settings → Pages** die Veröffentlichung über den Branch `main` und den Ordner `/root` aktivieren.
3. Die angezeigte Pages-Adresse öffnen.

## Multiplayer
Beide Spieler öffnen dieselbe Website, wählen **PIXEL DUEL**, geben denselben fünfstelligen Zahlencode ein und klicken auf **MIT CODE VERBINDEN**. Der erste erstellt den Raum, der zweite tritt automatisch bei.

Für die Vermittlung nutzt das Spiel PeerJS über dessen öffentlichen PeerServer sowie eine direkte Peer-to-Peer-Verbindung. Eine Internetverbindung ist nötig. Verfügbarkeit und Verbindungsaufbau hängen vom öffentlichen Dienst und den Netzwerkeinstellungen ab; es gibt keinen eigenen Server und keine Garantie, dass jedes Schul-/Mobilfunknetz direkte Verbindungen zulässt.

## Hinweise
- Die Website wird über GitHub Pages statisch ausgeliefert.
- PeerJS wird beim Laden von `index.html` über ein CDN eingebunden.
- Vollbild über die Schaltfläche **Vollbild** im Spielbereich.
- Die Spiellogik ist ein Arcade-Prototyp; Multiplayer wurde nicht mit zwei realen Browsern end-to-end getestet.
