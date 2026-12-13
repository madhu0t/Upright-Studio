# Upright Studio

A multitrack audio editor for Android that you hold upright, in portrait.
Time runs up the screen like a road in a racing game: the playhead stays fixed near the bottom, the song
flows down onto it, and each track is a vertical lane.

## Version 1

- Up to 6 tracks, each with mute, solo, volume, pan and a name
- Import MP3, M4A, WAV, OGG or FLAC at the playhead
- Record from the mic onto the selected track while the other tracks play
- Clip editing: move (drag along the lane, or sideways to another track), trim either end, split at the playhead, copy, delete
- Undo and redo, pinch to zoom, drag the road to move through the song
- Fades on every clip, shaped by hand: each clip has two round handles on its right edge
  (fade-in near the start, fade-out near the end)
  - Tap a handle to add a 0.5 s fade
  - Drag up/down to set the length, and sideways in the same motion to bend the curve:
    right = fuller, left = thinner, the middle snaps to linear
  - A live label shows the curve (ease in, linear, ease out) and the length; playback and export follow the curve
- Saves the project on the phone automatically
- Exports the mix as a WAV to Downloads › Upright Studio

## Build

Every push to `main` makes GitHub Actions build the APK and publish it under **Releases** (Upright-Studio.apk).
