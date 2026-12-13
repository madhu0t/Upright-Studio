# Upright Studio

A multitrack audio editor for Android that you hold upright, in portrait.
Time runs up the screen like a road in a racing game: the playhead stays fixed near the bottom, the song
flows down onto it, and each track is a vertical lane.

## Version 1

- Up to 6 tracks, each with mute, solo, volume, pan and a name
- Import MP3, M4A, WAV, OGG or FLAC at the playhead
- Record from the mic onto the selected track while the other tracks play
- Clip editing: move (drag along the lane, or sideways to another track), trim either end, split at the playhead, copy, delete
- Undo and redo, pinch to zoom
- Markers: tap **Marker** to drop one on the clip under the playhead (works while playing, so you can tap along with
  the music). Markers are yellow dashed lines with a flag on the clip's left edge: drag the flag to move it,
  double-tap the flag to remove it. Markers stay with the audio when the clip is moved, trimmed, split or copied.
- Sections: tap between two markers to select that section (yellow band); tap it again to select the whole clip.
  A yellow bar appears with **Keep only** (trim the clip to the section), **Delete** (leave a gap) and
  **Ripple del** (remove it and pull everything later on that track back). Undo restores any of them.
- Navigation vs. moving: a plain drag ALWAYS scrolls the song, even on top of a clip.
  To move a clip, press and hold it until it lifts (short buzz, dashed glowing outline, "Moving clip" label), then drag
  up/down in time or sideways to another track. Let go to drop it.
- Fades on every clip, shaped by hand: each clip has two round handles on its right edge
  (fade-in near the start, fade-out near the end)
  - Tap a handle to add a 0.5 s fade
  - The handles sit on the clip's centre line. Drag up/down to set the length, and sideways in the same
    motion to bend the curve: right = fuller (bulges out), left = thinner (bulges in), the middle snaps to linear
  - A live label shows the curve (ease in, linear, ease out) and the length; playback and export follow the curve
- Volume
  - Track volume: drag sideways on the bar under M/S in each track header (0–150 %, the line marks 100 %); double-tap resets
  - Clip volume: select a clip, then drag one of its side edges (the small grips) outward for louder or inward for quieter
    (−∞ to +12 dB, snaps to 0 dB); double-tap a grip to reset. The waveform width follows the volume
- Saves the project on the phone automatically
- Project files: ⋯ › "Save project file" writes the whole edit (tracks, clips, fades, volumes) plus all its audio into
  one `.upright` file in Downloads › Upright Studio. "Open project file" loads one back (Undo returns to the project you had open)
- Automation (tap **Auto** in the top bar)
  - A bar appears: **Volume / Pan** picks the line, **Clip / Track** picks who owns it, **Clear** removes it.
    - Clip line: belongs to the selected clip and moves, splits, copies and trims with its audio.
    - Track line: belongs to the track (the one you last tapped) and runs the whole song, whatever clips are on it;
      Ripple delete keeps it in step.
    - Both can exist at once: volume lines multiply, pan lines add.
  - Tap inside the lane to drop a point exactly where you tap (left = quiet / L, right = loud / R; snaps to 100 % and centre).
    Drag a point: up/down = time, sideways = level. Drag the ◆ between two points sideways to curve that stretch.
    Double-tap a point to delete it, a ◆ to straighten it. A live label shows the value.
  - Lines are edited with the song stopped: turning Auto on pauses playback, and while playing the lines just play back.
  - Plain drags still scroll. Outside Auto mode every line stays visible (faint) but can't be touched.
  - Playback, WAV/MP3 export and project files all include the lines; the waveform width follows the volume lines.
- Ducking (sidechain), in track settings (tap a track name twice) › **Duck under**
  - Pick the trigger ("When Drums plays"): this track's volume dips whenever the trigger is loud, like a sidechain
    compressor / FL Studio Peak Controller. Controls: Amount (dB), Threshold, Attack, Release. The header shows ⇣.
  - Works from the trigger's audio, clip/track volume, fades and volume lines; a MUTED trigger still ducks (ghost trigger).
  - The waveform shows the dips; playback and export match exactly.
  - **Bake to line** turns the ducking into ordinary points on the track's volume line (switches the live ducking off)
    so you can edit them in Auto › Track. Undo restores the live ducking.
- Song tempo and track key
  - ⋯ menu › **Song tempo**: one tempo for the whole mix, 50–150 % (−5 / −1 / +1 / +5 / back to 100 %), key unchanged.
    The edit stays in original time (ruler, markers, clips); playback and export run at the new tempo, and the LCD shows
    TEMPO xx %. Recording works at 100 % only.
  - Track settings (tap a track name twice) › **Key**: shift that track −12…+12 semitones without changing its tempo.
    The header shows ▲/▼ and the number.
  - Changes are processed in a few seconds (progress shown), cached, and the original audio is never changed.
- Exports the mix as WAV or MP3 (192 kbps stereo) to Downloads › Upright Studio

## Build

Every push to `main` makes GitHub Actions build the APK and publish it under **Releases** (Upright-Studio.apk).

## Credits

Tempo and key changes use [soundtouchjs](https://github.com/cutterbl/SoundTouchJS) (LGPL-2.1), see
`app/src/main/assets/soundtouch-LICENSE.txt`. MP3 encoding uses [lamejs](https://github.com/zhuker/lamejs) (LGPL-3.0), a JavaScript port of LAME. See `app/src/main/assets/lame-LICENSE.txt`.
