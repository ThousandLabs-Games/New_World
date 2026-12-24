# Carte du code — New World

| Sujet | Repère dans index.html |
|---|---|
| Nom, prix, version | `const APP =` |
| Textes FR / EN | `const I =` |
| Cartes Action ou Vérité | `const CARDS` |
| Licence, Pass, code maître | `const LIC` |
| Accueil, réglages, activation | `SCREENS.home`, `SCREENS.settings`, `SCREENS.lock` |
| Autres jeux ouverts dans l'appli | `const HUB`, `hubOpen`, `hubShut` |
| Actions des boutons | `const ACT` |
| Site de secours : adresses, clés reprises, transfert | `secours.js` › `CLES`, `LIC`, `TLSEC` ; page d'arrivée `secours.html` |

À chaque changement visible : `version` dans `APP`, `newsT` et `newsP`, README, `CACHE` dans `sw.js`.
Pièges : Showdown et Full Moon vivent dans le dépôt du site (`../showdown/`, `../full-moon/`) et s'affichent dans un cadre. Ils appellent `parent.TGHUB.close()` et exposent `tgAccueil()`. Ne jamais renommer les clés `nw_*` et `tg_*`.
Mise en ligne : GitHub Pages, branche `main`.
Copie de secours : https://thousandlabs-games.pages.dev/ (site, New World, Showdown, Full Moon), refaite toute seule après chaque envoi par le programme « miroir » du compte Cloudflare.
