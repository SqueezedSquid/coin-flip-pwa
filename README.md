# Coin Flip
Offline PWA za ročno naključno odločanje. First to Three (prva barva do treh) in Three in a Row (tri zaporedne). En pritisk = en met. Po zmagi je glavni gumb zaklenjen; ločen gumb Nova odločitev samo ponastavi stanje.

## Lokalno
V mapi projekta zaženi `python3 -m http.server 8000` in odpri http://localhost:8000. Testi: `node --test tests/coin.test.cjs` (Node 22+). Brez odvisnosti ali build procesa. Za offline preizkus je potreben localhost ali HTTPS, ne file://.

## GitHub Pages
Ustvari ločen javni repozitorij `coin-flip-pwa` (če že obstaja, najprej preveri njegovo vsebino, ne prepiši dela Codexa). Naloži vse datoteke iz te mape v koren repozitorija. Settings > Pages > Build and deployment > Deploy from a branch > main / (root) > Save. Predvideni URL: https://squeezedsquid.github.io/coin-flip-pwa/.

## iPhone
Safari > Share > Add to Home Screen. Ob prvi uporabi z internetom se namesti service worker. Nato preveri z letalskim načinom. Haptika je odvisna od podpore naprave (iOS običajno ne podpira Vibration API).

## Posodobitve
Pri vsaki izdaji povečaj ime CACHE v sw.js in posodobi seznam datotek, če se spremeni. Aplikacija ponudi ročno osvežitev izven aktivnega odločanja. Ob osvežitvi se trenutno odločanje izbriše. Lokalno se ohranita način in zvok.
