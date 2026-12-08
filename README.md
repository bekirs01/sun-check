# Sun Check site

Static legal site for the iOS app "Plant Light Meter: Sun Check" (privacy policy and support page), served by GitHub Pages at https://bekirs01.github.io/sun-check/.

- `/` landing, `/privacy/`, `/support/`
- English is written in the HTML (works without JavaScript); `assets/i18n.js` swaps in tr, en, es, de, fr, pt, it, ru, ja, zh.
- Language: `?lang=xx`, otherwise the browser language, otherwise English.
- No external fonts, CDNs, cookies or trackers. `.nojekyll` disables Jekyll.

Publish: push this folder to the `sun-check` repository on GitHub and enable Pages (branch `main`, root).
