# M3U Playlists

The default, no-frills source: an M3U/M3U8 playlist, either fetched
from a URL or read from a local file.

```
tvdinner https://example.com/playlist.m3u8
tvdinner ~/Downloads/my-playlist.m3u
```

A local file is told apart from a live channel URL by content, not
extension — the first few KB are sniffed for `#EXTM3U`. A bare direct
stream URL (no playlist wrapper at all) works too — tvdinner treats it
as a single-channel playlist:

```
tvdinner https://example.com/stream.m3u8
```

## What tvdinner reads from the playlist

- Each entry's `group-title` becomes that channel's group in the guide
  and in `--list` output.
- `tvg-logo` (if present) is used as the channel's logo; if a channel
  has none, tvdinner can optionally fall back to
  [iptv-org](https://github.com/iptv-org/api)'s community logo
  database (`--no-online-logos` to turn that off).
- The `#EXTM3U` header's own `x-tvg-url`/`url-tvg` attribute, if
  present, is used as the EPG source automatically — no `--epg` needed.
  Pass `--epg URL` to override it (or to supply one when the playlist
  doesn't carry one at all).

## Picking a channel

- `--channel NAME` (or a 1-based index) picks the starting channel;
  otherwise playback starts on the first one.
- `--list` prints every channel (name, group, URL) and exits without
  playing — handy for finding the exact name to pass to `--channel`,
  or a channel's display name for [`--epg-shifts`](Program-Guide-and-Favorites).
- Once playing, use the [program guide](Program-Guide-and-Favorites)
  (`g`) to switch channels without restarting.

## VOD from a group

By default, every entry plays as a live channel in the guide. If part
of your playlist is really on-demand content dumped into one or more
`group-title`s (a common shape for smaller IPTV providers who don't
run a real Xtream/Stalker panel), pull it out into the dedicated VOD
browser instead:

```
tvdinner playlist.m3u --vod-group Movies --vod-group "TV Shows"
```

See [VOD Browsing & Resume](VOD-Browsing-and-Resume) for how the `m`
browser itself works. This is opt-in and repeatable — nothing changes
for an existing playlist unless you name a group.

## Everything else

Once loaded, an M3U playlist behaves exactly like every other
live-channel source (Xtream, Stalker, HDHomeRun) — the program guide,
favorites, recording, and scheduling all work identically regardless
of where the channel list came from:

- [Program Guide, EPG & Favorites](Program-Guide-and-Favorites)
- [Recording & Scheduled Recordings](Recording-and-Scheduling)
- [Keybindings Reference](Keybindings-Reference)

An M3U URL/path also works directly as a [bookmark](Backup-Restore-and-Bookmarks)'s
URL, so you don't have to retype it (or its `--epg`/`--channel`) every
time.
