# Bingo Musical

Bingo de cançons per jugar amb amics. El presentador tria estils de música, afegeix cançons i la mida del tauler (3×3, 4×4 o 5×5), i obre una sala amb un codi QR. Els jugadors escanegen el QR, posen el nom i reben un cartó únic.

## Com jugar

1. Obre la pàgina i prem **Crea una partida**.
2. Configura estils, cançons, mida del tauler i el canvi automàtic de cançó (40 s per defecte).
3. Prem **Obre la sala** i ensenya el QR. Mantén la pàgina oberta: el teu navegador fa de servidor.
4. Prem **Comença i reparteix cartons** i després **Següent cançó**. Posa-la al teu altaveu (hi ha enllaços a Spotify i YouTube).
5. Quan algú canti línia o bingo, comprova el cartó amb el nom i el número que surt a la seva pantalla.

## Publicar a GitHub Pages

Settings → Pages → *Deploy from a branch* → `main` / `/ (root)`. En un minut el joc és a `https://<usuari>.github.io/<repositori>/`.

## Com funciona

- Una sola pàgina estàtica (`index.html`), sense compilació.
- Fora de claude.ai, els jugadors es connecten directament al navegador del presentador amb [PeerJS](https://peerjs.com/) (`peerjs.min.js`, MIT). Per trobar-se fan servir el servidor públic gratuït de PeerJS.
- Dins de claude.ai fa servir la base de dades i la sala de l'artefacte.
- QR generat amb [qrcode-generator](https://github.com/kazuhikoarase/qrcode-generator) (`qrcode.js`, MIT).
- Els cartons es generen a partir del codi de la partida, el nom del jugador i el número de cartó, així el presentador els pot comprovar sense que ningú els enviï.
