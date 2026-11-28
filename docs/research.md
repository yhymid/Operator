# Research backlog

Open questions to research later, not scheduled work. Pick them up together with the next
round of dependency updates (Lavalink, youtube-source, LavaSrc, twilight, yt-dlp), when the
stack is touched anyway. Each item says what we measured, what is unknown and how to split the
research between two agents.

## 1. Silence between tracks (~1 s)

**Measured (diagnostics, 2026-11-21 to 2026-11-28, 648 YouTube tracks):**

- Lavalink reported missing frames only around track changes: 613 minutes, median 1.0 s and
  mean 1.3 s of silence per minute with a change, worst 8 s (a minute with many skips).
- In the middle of tracks: 10 minutes, 20 ms each (one frame). No real stutter.
- `lavalink.track_gap` (TrackEnd to TrackStart) is 9 ms at the median: the bot hands the next
  track over at once. The silence happens after TrackStart, while Lavalink opens the YouTube
  stream of the next track. `track_gap` therefore does not show it; `lavalink.frames_lost`
  with `op=track_change` does.

**Unknown:**

- Whether the Lavalink / lavaplayer version in use, or a newer one, can load the next track
  ahead of time (gapless playback, preloading, crossfade) and what that costs.
- Whether the order of youtube-source clients (`TV`, `TVHTML5_SIMPLY`, `IOS`, `ANDROID_VR`,
  `WEB`, ...) or the remote cipher changes the time to the first audio frame.
- Whether other Lavalink-compatible servers (e.g. NodeLink) handle this better.

**Two agents:**

1. *Server side:* read the current Lavalink, lavaplayer and youtube-source code, issues and
   release notes for preloading / gapless options and for what decides the time to first
   audio; check alternatives. Output: options with versions, config keys and risks.
2. *Measurement:* design a `lavalink.first_audio` measurement (time from TrackStart until the
   player position starts moving, from `playerUpdate`) and a summary line with the real
   silence per track change, so any change from agent 1 can be compared before and after.

Status: deferred. Playback is fresh and stable; nothing to change now.
