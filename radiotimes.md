# radiotimes (Fire TV)

[radiotimes](https://github.com/issinoho/radiotimes) is tvdinner for an
Amazon Fire TV Stick: the same engine, behind a remote-friendly TV
interface. It's built for people who already use tvdinner and
[tvtimes](tvtimes) -- the natural split being *tvtimes is where you
plan, tvdinner is where you watch on a computer, radiotimes is where you
watch on the TV*.

## What it does

- **Live TV from tvtimes** -- your whole merged line-up with logos,
  groups and now/next, from the same `tvtimes://host?token=...` link
  tvdinner takes.
- **A guide over the picture** -- ☰ opens a channels × time grid while
  the channel keeps playing in the corner. OK previews a channel; OK
  again shows the programme's full details.
- **HDHomeRun** channels via tvtimes, including UK DVB (audio
  description tracks are skipped, MPEG Layer II audio is decoded).
- **Plex** -- any number of servers: search, On Deck, libraries, shows →
  seasons → episodes, a details page with Resume / Play from the start,
  skip intro / credits, next episode, audio and subtitle tracks, and
  progress reported back to Plex.

## How it relates to tvdinner

radiotimes embeds tvdinner's engine modules (`m3u`, `epg`, `tvtimes`,
`plex`, ...) **unmodified**, pinned to a tvdinner release, in an
embedded Python on the TV. Playlist loading, XMLTV parsing and caching,
now/next and the Plex client are tvdinner's own code; radiotimes adds
the TV interface and plays streams with Android's own player
(Media3/ExoPlayer) instead of mpv.

## Install

1. On the Fire TV: *Settings → My Fire TV → Developer options* → allow
   **Install unknown apps** for Downloader (on Fire OS 8, tap *About →
   Fire TV Stick* seven times first).
2. Install **Downloader** (AFTVnews) from the Amazon Appstore.
3. In Downloader, enter the code **8716486** (it fetches
   `https://github.com/issinoho/radiotimes/releases/latest/download/radiotimes.apk`,
   always the latest release) and install.

Not supported: Fire TV devices on Vega OS (e.g. Fire TV Stick 4K
Select), which don't run Android apps.

## Set-up without typing tokens

The first screen offers three ways in:

- **Scan the QR code with your phone** -- it opens a page served by the
  TV itself on your home network. Paste your tvtimes link (in tvtimes:
  *Settings → Export feeds*) and any `plex://` links from your tvdinner
  bookmarks, press Send, and the TV sets itself up. The page only exists
  while the set-up screen is open and only accepts the one-time code
  shown in the QR.
- **Link Plex account** -- enter the 4-character code at plex.tv/link;
  every server on the account is added, no tokens to find.
- Type the links with the remote, or send them with `adb` (see the
  [radiotimes README](https://github.com/issinoho/radiotimes#readme)).
