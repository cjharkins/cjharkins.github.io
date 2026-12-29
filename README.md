# Junkyard Journey website

Public pages for the game, served by GitHub Pages at https://garbagecardgame.com/ (custom domain set by the `CNAME` file; https://cjharkins.github.io/ redirects there):

- `index.html`: the game's page (App Store marketing / developer website)
- `support.html`: support URL for App Store Connect
- `privacy.html`: privacy policy URL for App Store Connect and AdMob
- `join/`: the multiplayer invite page (`/join/?code=XXXX`), shown to friends who don't have the app yet
- `.well-known/apple-app-site-association`: makes `/join/` links open the Junkyard Journey app (Universal Links); `.nojekyll` lets GitHub Pages serve this dot-folder
- `app-ads.txt`: authorizes Google AdMob to sell ads in the app (must stay at the site root)

The game's code lives in a separate private repository.
