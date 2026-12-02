# Gratis for Android TV and Fire TV

This repo is parked. Android work starts after the Apple apps ship.

## What exists today

The Gratis Android TV app already runs on several televisions. It is a build of `jellyfin/jellyfin-androidtv` release `v0.19.10` with a series of Gratis patches on top, installed by hand over adb. The patches and the release builds are kept on Daylin's own computer and have not been imported here.

The patches cover the Gratis theme and artwork, the app's own identifier, readable watched badges, a Skip button that returns on any remote press, a screensaver fix, home rows drawn from the server, a home banner of spotlight cards, and muted banner trailers.

App identifier `com.daylinrockwood.gratis`.

## If you are Claude Code

- Do not start work here until Daylin asks for it.
- When work starts, import the upstream release as the base and apply the existing patches as commits. Do not rewrite the app.
- This repo is public. Never commit the release keystore, its password, a server address or a private IP. The installed apps only accept updates signed with the existing key, so that key must never be regenerated, replaced or published.
- Never open a pull request or an issue against any `jellyfin` repo.
- The plan and the brand rules are in the hub repo `daylinrockgto/gratis`.

## Store notes for later

- Google Play needs its own developer account and review.
- Fire TV devices use the Amazon Appstore and have no Google Play. A Play listing reaches Google TV and Android TV sets only.
- The current builds are sideloaded. A store build needs a decision about the signing key before the first upload, because a store listing fixes the key for the life of the app.
