# ARCADE / ARENA — GitHub Pages

Enthält drei kleine Arcade-Spiele:
- **City Dash:** Solo-Endlos-Runner mit drei Spuren, Hindernissen, Springen, Ducken und lokal gespeichertem Bestwert.
- **Pong Arena:** Pong gegen vier Bot-Schwierigkeiten.
- **Pixel Duel:** abstraktes, nicht-grafisches 1v1-Energy-Duell über WebRTC DataChannels.

## Veröffentlichung
1. Dateien `index.html`, `style.css`, `app.js` in ein GitHub-Repository laden.
2. Repository → **Settings → Pages**.
3. **Deploy from a branch** auswählen, Branch `main`, Ordner `/ (root)`.
4. Speichern und die angezeigte GitHub-Pages-Adresse öffnen.

## Pixel Duel: Verbindung ohne eigenen Server
Beide Spieler öffnen dieselbe HTTPS-GitHub-Pages-Seite.

1. Spieler 1 wählt **Pixel Duel → Spiel einladen** und sendet seinen Verbindungscode.
2. Spieler 2 fügt den Code ein und klickt **Einladung annehmen**.
3. Spieler 2 sendet den Antwortcode zurück.
4. Spieler 1 fügt den Antwortcode ein und klickt **Code übernehmen**.
5. Sobald **CONNECTED** erscheint, startet Spieler 1 das Match.

Die Verbindungscodes enthalten Netzwerk-Verbindungsdaten. Nur direkt mit dem Mitspieler austauschen.

## Grenzen
- Die Seite und alle Spiele liegen auf GitHub Pages; es gibt keinen eigenen Backend-Server.
- WebRTC nutzt einen öffentlichen STUN-Endpunkt, um direkte Verbindungen zu versuchen. Es wird kein Konto benötigt.
- Ohne TURN-Relay können manche Router, Firewalls oder Mobilfunknetze direkte Verbindungen verhindern. Dann klappt das Online-Spiel zwischen diesen Netzwerken nicht.
- Das 1v1-Duell ist ein einfacher Arcade-Prototyp und kein kompetitives Anti-Cheat-System.
