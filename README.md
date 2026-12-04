# games.jfunk42.com

Historical compiled snapshot of the Science Adventure game.

- [Red Planet Expedition](https://games.jfunk42.com/science_adventure/)

**The live hostname now uses Cloudflare Workers Static Assets**, deployed
directly from the private `jfunk42/science_adenture` source repository.
This repository is not the live origin, and GitHub Pages is disabled.

For live updates, run `npm run deploy:games` in the source checkout using its
external Cloudflare credentials and authorized VPN. Setup, validation and
rollback are documented in the source repository's `DEPLOYMENT.md`.

Cloudflare manages `games.jfunk42.com` DNS and HTTPS through the
`science-adventure-games` Worker Custom Domain. Do not point the hostname at
GitHub Pages or install the superseded local Pages workflow draft.

The files under `science_adventure/` are retained as a historical snapshot.
They do not automatically follow live Workers deployments. Browser saves on
the Games hostname remain independent of jamesfunk.com.
