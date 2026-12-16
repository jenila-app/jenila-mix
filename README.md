# Jenila Mix

Free, offline-first DJ and mix preparation software for **macOS (Apple Silicon)**. Two decks, real-time on-device AI stems, harmonic Automix, and 100 built-in MIDI controller mappings. No account, no ads, no tracking. Funded by [voluntary donations](https://www.jenila.com/donate.html).

**Website:** https://www.jenila.com

## Download

**[Download Jenila Mix](https://github.com/jenila-app/jenila-mix/releases/latest)**
· [All releases](https://github.com/jenila-app/jenila-mix/releases)

- **macOS:** macOS 14 or later on Apple Silicon (M1 or later).

See the [macOS guide](INSTALL-macOS.md) to install it.

## Key Features (1.0.0)

### Two-Deck Engine, Mixer & Layouts
- **Layouts:** Desktop **Studio** mode (two full decks, central mixer, Sound Color FX and dual jogs) and **Performance** mode (**Wide** and **Split** waveforms with toggleable jog platters).
- **Transport & Beat Matching:** Play/cue, beat sync (start on next beat, bar, or phrase), tempo fader, pitch bend, key lock, formant-preserving key shift, harmonic key-match indicator, slip mode, reverse/censor, vinyl/scratch, pre-roll, deck clone, beat jump, editable beat grids, 16 hot cues per deck (including Hold/Slip and stem cues), auto/manual/roll/saved loops, and Point Link.
- **Mixer & Recording:** 3-band EQ, filter, Sound Color FX, crossfader curves, headphone cue, master limiter, per-track remembered gain, and master recording in **24-bit WAV**, **FLAC**, or **AAC (`.m4a`)** with automatic CUE/tracklist export.
- **8-Bank Performance Pads (with Page 2 via `SHIFT + PARAM`):** `HOT CUE`, `LOOP` (Roll + Saved Loops), `STEMS` (club FX, 4-stem isolation, 1-click presets, `SWAP`, `SCENES`, `SLIP`), `FX` (8 Pad FX + `XY FX` multi-pad barycenter), `KEY PLAY` (2 pages + `STEM SLIP`), `JUMP` (Beat Jump + Sections), `MIX` (Transitions + Stem Swap), and `JOG PLAY` (tempo-locked Scratch routines, Backspin, Brake, Rewind, Chop, Passe-Passe).

### On-Device AI Analysis, Stems & Automix
- **On-Device AI (No Cloud):** Neural beat/tempo-map detection (*Explore This*) and musical key detection (*SKey*) with instant offline DSP fallback, adaptive phrase lines, 14-type song section labeling, and configurable tempo-range detection.
- **Real-Time 4-Stem Separation:** HTDemucs separation (Core ML / Apple Neural Engine on macOS) scheduled turn-by-turn from each deck's playhead, driving stem-reactive waveforms, **DJ Edit** (automatic intro/outro creation), and optional vocal-stem lyrics transcription with a clean-lyrics filter.
- **Harmonic Automix:** Beat-matched, key-safe transitions with phrase alignment, early breakdown exit, 16–32 bar blends, drop bass swaps, and vocal-aware handovers.
- **Models Downloaded on Demand:** Verified by SHA-256 from redundant public mirrors (no account required).

### Library, Continuity & Live Extras
- **Library & Imports:** SQLite catalog with audio-identity tracking (metadata/analysis stays linked if files move or tags change), rekordbox XML / Serato / M3U import, atomic ID3/tag write-back, duplicate detection, missing-file relocation, next-track suggestions, set readiness checks, and portable set packages.
- **Local Network & Live Tools:** Pair Jenila Mix devices over local Wi-Fi to browse and transfer tracks, analyses, and stems; host local QR guest song-request pages and an OBS now-playing overlay.
- **Languages:** English, French, Spanish, German, and Italian.

### MIDI Controllers & Hardware
- **100 Built-In Controller Mappings:** Pioneer DJ / AlphaTheta, Denon DJ, Numark, Hercules, Reloop, Native Instruments, Roland, Vestax, Behringer, Allen & Heath, Akai, DJ TechTools, Novation, Korg, Stanton, and Mixvibes, plus MIDI Learn, custom mapping copies, raw MIDI monitor, controller PIN lock, and CoreMIDI Clock output.

## MIDI Controllers

Community MIDI controller mappings (CC0 1.0) live in
[jenila-midi-mappings](https://github.com/jenila-app/jenila-midi-mappings)
and can be refreshed directly from **Settings → MIDI**.

## Report a problem

[Open an issue](https://github.com/jenila-app/jenila-mix/issues/new/choose)
and include your macOS version, Mac model, Jenila Mix version and, if possible,
an exported diagnostic.

## Support the project

Jenila Mix is free for everyone. Voluntary donations fund Apple code-signing
certificates, test DJ controllers and hosting: https://www.jenila.com/donate.html.

## About this repository

This repository distributes Jenila Mix releases, installation guides and public
issue tracking. The application's source code is not published here.

- [Terms of use](TERMS.md)
- [Third-party notices](THIRD_PARTY_NOTICES.md)
