# tvtimes

[tvtimes](https://github.com/issinoho/tvtimes) is the companion
self-hosted TV-guide web app. It aggregates several IPTV/tuner sources
(M3U, Xtream, Stalker, HDHomeRun) into **one** de-duplicated line-up and
**one** XMLTV guide whose times are already corrected per channel, then
publishes both behind a single rotatable token.

Point tvdinner at it and you get that whole merged line-up, guide
included, as one source — the natural split being *tvtimes is where you
plan, tvdinner is where you watch*.

## The URL

```
tvtimes://host[:port]?token=...
```

Use `tvtimess://` if the server is served over https — the usual case
behind a reverse proxy. A base path is kept if tvtimes sits under a
sub-path on your proxy:

```
tvtimess://example.com/tv?token=...
```

## Getting the URL

In tvtimes: **Settings → Export feeds → Generate feed links**. Alongside
the M3U and XMLTV URLs there's an **Open in tvdinner** row carrying the
`tvtimes://` URL ready-made.

- **Click it** — after `tvdinner default-handler` (see the
  [README](https://github.com/issinoho/tvdinner#desktop-integration-linux)),
  the browser hands `tvtimes:`/`tvtimess:` links straight to tvdinner,
  same as it already does for the `tvdinner:` Play links.
- **Or copy it** and run `tvdinner 'tvtimess://…'`, or save it as a
  [bookmark](Backup-Restore-and-Bookmarks) so it's one keystroke next
  time.

The token is shown **once**. Rotating it in tvtimes invalidates the old
one, so a saved bookmark needs updating after a rotate.

## What it actually does

This is sugar, not a new protocol. The URL expands to that account's two
export feeds:

```
<base>/api/exports/playlist.m3u?token=...
<base>/api/exports/epg.xml?token=...
```

and from there it's an ordinary [M3U playlist](M3U-Playlists) with an
XMLTV guide — so the [program guide](Program-Guide-and-Favorites),
favorites, [recording and scheduling](Recording-and-Scheduling),
bookmarks and the EPG cache all behave exactly as they do for any other
M3U + XMLTV pair. There is no tvtimes-specific code past the URL
expansion.

Two details worth knowing:

- **The guide URL comes from the host you typed**, not from the
  `url-tvg=` header inside the playlist. tvtimes builds that header from
  its own configured public origin, which needn't be the address *this*
  machine reaches it on (a LAN IP vs the proxied hostname). An explicit
  `--epg` still overrides both.
- **Per-channel clock shifts are already applied server-side.** tvtimes
  writes corrected times into its XMLTV, so you shouldn't need
  `--time-shift`/`--epg-shifts` on a tvtimes source — if a channel still
  looks off, fix it in tvtimes so every downstream player benefits.

## Recording from the tvtimes watchlist

Add `--record-watchlist` and tvdinner polls the account's watchlist every
15 minutes, scheduling a recording for each upcoming airing anyone on it
has flagged:

```
tvdinner 'tvtimess://tv.example.com?token=...' --record-watchlist
```

Press **Remind me** (or **Watch this title**) in the tvtimes web app —
from your phone, on the bus — and the box at home records it. Its
[scheduled-recording engine](Recording-and-Scheduling) does the actual
work; this just feeds it.

- The watchlist is **per user** but the export token is **per account**,
  so a shared household account records what *anyone* on it flagged,
  de-duplicated per broadcast.
- Entries created this way are tagged in `schedule.json` and reconciled
  on every poll — un-watchlist something in tvtimes and its pending
  recording disappears too.
- **Recordings you scheduled by hand from the guide are never touched**,
  and if one already covers an airing the watchlist also wants, no
  duplicate is added beside it.
- Times arrive already clock-shift corrected, so they line up with the
  guide rather than with raw feed time.
- The usual caveat: there's no background service, so tvdinner has to
  still be running when the recording's time comes.

A failed poll (server down, box off the network) is logged and retried
on the next tick — it never drops recordings already scheduled.

## Playing a single channel instead

tvtimes' **Play** button on a programme emits a `tvdinner:` link that
carries just that one channel (plus its own guide). That's a different,
lighter hand-off — see the
[README](https://github.com/issinoho/tvdinner#desktop-integration-linux).
Use `tvtimes://` when you want the whole line-up; use Play when you just
want to watch the thing you're looking at.

## Credentials

Like the [Xtream](Xtream-Codes)/[Stalker](Stalker-Portal)/[Plex](Plex-Media-Server)
cases, a `tvtimes://` URL's token is stored as plain text wherever the
source URL itself is stored (`bookmarks.json`, backup archives), and is
redacted before it reaches the log file. Anyone holding it can read your
line-up and stream through it — treat it as a password.
