# AIOStreams templates

Configuration templates for [AIOStreams](https://aiostreams.org).

## Start Here (`default.json`)

The default template, recommended for users. Template ID: `spooked.start-here`.
See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

### What it sets up

- **Debrid only, TorBox required.** TorBox is the only service the template offers.
- **Addons:** Comet, Meteor, StremThru Torz and Torrentio (all using TorBox), plus
  OpenSubtitles V3 Pro for subtitles (English only, AI translations off).
  USA TV Next, for live USA TV channels, is optional and off by default.
- **Matching:** title (exact), year (movies), season and episode, and episode title.
- **Filters:** hides CAM/SCR/TS/TC releases, 3D, AI and upscaled releases, DivX/XviD,
  YTS/YIFY, and releases marked as hardcoded subtitles.
- **Low-resolution fallback:** streams at 576p and below, or with an unknown resolution,
  only appear when fewer than 3 cached streams at 720p or higher are available. This keeps
  older titles watchable without cluttering newer ones.
- **Sorting:** cached results first, then resolution, quality, HDR and audio, and so on.
- **Result limits:** up to 3 results per resolution and 3 per quality.
- **Formatter:** a compact layout showing resolution, cached status, quality, HDR and
  audio tags, size, and language and subtitle flags (up to three, then `+N`).

### Options you choose when importing

- What your screen supports (Dolby Vision and HDR10, HDR10 only, or SDR only)
- Highest resolution you want (4K, 1080p or 720p)
- Preferred languages
- Allow AV1 streams (advanced)
- Surround receiver with eARC, which prefers Atmos and TrueHD (advanced)
- Include USA TV Next

### What you need

- A TorBox account and API key
- A free [TMDB](https://www.themoviedb.org) API token (a TVDB key is optional)

The template contains no credentials. You enter your own when you import it.

## Import

Open your instance's configure page with the template URL:

    https://<your-instance>/stremio/configure?template=https://raw.githubusercontent.com/SpookyRat321/aiostreams-templates/main/default.json

AIOStreams shows a warning when a template comes from a link. Only import templates
from sources you trust.

If you run your own instance, you can add the template for everyone by putting the
raw URL in `TEMPLATE_URLS`, and feature it with `FEATURED_TEMPLATE_IDS=spooked.start-here`.

## Updates

When a new version is released, AIOStreams offers an update the next time you open a
config that used this template.

**Applying an update, or importing the template, overwrites any changes you have made
yourself.** To keep your setup as it is, choose *Skip this version* in the update dialog.

## Notes

- The template is built for TorBox. For another debrid service you would need to
  change the service and addon settings in your own copy.
- The subtitles host used by OpenSubtitles V3 Pro can be slow. If saving your config
  times out, raise the manifest timeouts in your instance's dashboard settings.
