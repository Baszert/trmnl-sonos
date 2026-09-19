# Sonos – Now Playing

See what's playing on your Sonos speakers or headphones: song, artist, source (Spotify, Apple Music, Deezer, line-in…) and track length, per room.

<a href="https://trmnl.com/recipes/261848"><img width="150" alt="Works with TRMNL" src="https://trmnl.com/images/brand/badges/light/works-with-trmnl/trmnl-badge-works-with-light.svg" /></a>

## Setup
Log in with your Sonos account via the OAuth button in the plugin settings. No other settings needed.

No results for a while? Log in again via OAuth.

Data from the Sonos Control API, through a small proxy that handles the token exchange.

### Develop locally

Templates and settings live in [`src/`](src/), ready for [trmnlp](https://github.com/usetrmnl/trmnlp):

```sh
gem install trmnl_preview
trmnlp serve
```

Questions or ideas? trmnl@achtnegen.nl or @Bastronautica on Discord.
