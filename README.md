# discollector-site

Landing page e informativa sulla privacy di [Discollector](https://discollector.com). HTML e CSS statici, nessun build.

- Pubblicato su Vercel (progetto `discollector-site`, team indigoautomation) a ogni push su `main`, con il dominio
  `discollector.com` (`www` rediretto). GitHub Pages resta attivo dallo stesso `main` solo per reindirizzare i vecchi URL
  a `discollector.com` tramite `redirect.js`, inclusa la privacy aperta dalle app già installate.
- `https://discollector.com/privacy.html` è l'URL della privacy policy. Il testo inglese traduce `docs/PRIVACY.md` nella repo
  dell'app: se cambia il contenuto di uno, aggiorna l'altro.
- `index.html` + `landing.css` + `landing.js`: landing nel tema notte dell'app con telefoni che si muovono scorrendo (`landing.js` scrive
  l'avanzamento `--p` di ogni sezione e cambia le schermate del racconto; con "riduci movimento" i telefoni restano fermi).
  `style.css` ha i token comuni e serve anche alla privacy.
- `dig.html` + `dig.css`: presentazione di DiscoDigger (Pro), riusa telefoni, computer e `landing.js` della landing; la landing ha la
  sezione `.dd` che ci porta. `img/dd/*.jpg` sono catture della web app con dati inventati (script in project-files
  `design/canva/sorgente/render-dd.js`, a 2x); `img/dd/og.jpg` è l'anteprima per i link condivisi.
- Colori e font sono gli stessi di `src/components/theme.ts` dell'app (Plus Jakarta Sans in `fonts/`, licenza OFL).
- `icon.png` e `favicon.png` vengono da `assets/icon.png` dell'app (logo borsa). `img/*.jpg` sono catture dell'app;
  `img/qr-app-store.svg` porta a https://apps.apple.com/app/id6830593741 (rigenerabile con `segno`).
- `vercel.json`: `discollector.com/discodigger` inoltra (riscrittura, l'indirizzo resta quello) al progetto Vercel `discodigger`, la web app
  Pro che vive nella repo privata dell'app in `web/discodigger`. Login, cookie e ritorno da Discogs restano così su `discollector.com`.
