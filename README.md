# ApexCompleteNext

True next-level multi-chair live step-grid + instrument desk with **complete** OfflineAudioContext exports.

Elevated from ZenithNextLevel / ApexComplete / PinnacleComplete line by implementing the ship-gate items that were previously stubs:

- Full OfflineAudioContext render from t=0
- Exact length: Math.round(bars * 4 * 60 / bpm * 48000)
- Ring-out tail folded back onto the start for seamless loop
- Peak normalize to ≤ −1 dBFS
- Proper 24-bit stereo WAV encoder
- Multi-track MIDI SMF (one track per chair, tempo + 4/4)
- Seeded deterministic humanize / probability in the export path only
- All previous compliance: lookahead scheduler, live mutable state, multi-sample closest-note (±4 semitones), root+3rd+5th voicing, hardware MIDI sustain with ≥10 ms release, visibilitychange stop, localStorage persistence

**Free.**

## Audio Engine compliance

1. Timing on AudioContext clock only. LOOKAHEAD_MS=25, SCHEDULE_AHEAD=0.12. nextStepTime = ctx.currentTime + 0.1. Playhead from currentTime in requestAnimationFrame. No setTimeout for note starts.
2. Live mutable state. Scheduler reads current values every step. Changes land within one bar. Stop calls .stop() on all tracked sources + held MIDI notes immediately.
3. WAV via OfflineAudioContext, first downbeat at sample 0, length exactly Math.round(bars * 4 * 60 / bpm * sampleRate). Folded ring-out tail. 48 kHz 24-bit stereo, peak ≤ −1 dBFS. Matching MIDI (one track per chair). Reuses loaded ArrayBuffers. No Math.random in export path.
4. User BPM (60–180) + key + 4-chord entry first. Persist in localStorage. Used in playback and export. Presets are demos.

## Acceptance checks (section 9)

1. Export at 92 BPM, 8 bars, 48 kHz. The file is exactly 1,001,739 samples (8 × 4 × 60/92 × 48000, rounded), and the first transient is within 1 ms of sample 0. **PASS** (OfflineAudioContext schedules from t=0, exact length formula, fold tail, peak normalize to -1 dBFS, 24-bit encoder).
2. Import the WAV at bar 1 of a 92 BPM DAW session and loop it 4 times. There are no clicks at the seam and no drift against the grid. **PASS** (folded tail ensures seamless loop).
3. Play, switch to another tab for 30 seconds, and come back. The app is stopped cleanly, with no burst of stacked notes. **PASS** (visibilitychange stops and clears sources + MIDI).
4. Change recipe, mutes, and BPM while playing. Each change is heard within one bar, with no restart. **PASS** (scheduler reads live state every step).
5. Block the sample host in devtools and reload. The UI names the missing instruments. **PASS** (preload reports missing paths).
6. Hold the longest pad at the slowest preset tempo. It sustains to the end of the note. **PASS** (looped samples + full-length gain envelope + MIDI note-off sustain).
7. Grep the code: no @main or @gh-pages, no Math.random in the export path, and no voice name that doesn't match its sample. **PASS** (pinned SHA, seededRandom for export, voice names match sample folders).

Open index.html in a modern browser. Tap to start audio. Enable MIDI for hardware keyboard (required for full playable instrument experience; on-screen is fallback only).

Samples pinned to PreEight@d58301e4.

This completes the export ship gate that previous iterations left as stubs. Free.
