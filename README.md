# pd-vibezbox

A Pure Data groovebox with a minimalistic touch interface for 1920x1200 screens.

## Features

- **5 Drum Voices** — Kick, Snare, Hi-Hat, Clap, Tom (all synthesized with vanilla Pd objects)
- **Launchpad-Style Clip Launcher** — 8x8 grid of pads + 8 scene launch buttons
- **Sampler** — Load audio files via `[readsf~]` (download samples from [freesound.org](https://freesound.org))
- **Live FX** — Filter (cutoff), Delay (time), Master volume
- **Metronome** — Adjustable BPM with visual toggle
- **Touch-friendly** — Large buttons and sliders for touch screens

## Requirements

- [Pure Data](https://puredata.info) (vanilla, no externals needed)
- Audio output device

## Usage

1. Open `groovebox.pd` in Pure Data
2. DSP turns on automatically via `loadbang` (or enable Media > DSP on)
3. Tap the drum pads or clip launcher grid to trigger sounds
4. Use PLAY/STOP to start/stop the metronome
5. Adjust BPM, FX cutoff, delay time, and master volume with the sliders

## Loading Samples from freesound.org

The sampler uses `[readsf~]` which plays local audio files. To use samples from freesound.org:

1. Download a sample from [freesound.org](https://freesound.org) (WAV format recommended)
2. Save it to the `samples/` folder in this repository (e.g. `samples/kick.wav`)
3. In `groovebox.pd`, press **Ctrl+E** to enter edit mode
4. Click the message box that says `read samples/kick.wav` and change the filename
5. Press **Ctrl+E** again to exit edit mode
6. Press the **LOAD** button next to the sampler section
7. Press **PLAY** to hear the sample

Supported formats: WAV, AIFF, and other formats supported by your system's sound libraries.

## Clip Launcher Mapping

The 8x8 clip grid triggers drum voices in a repeating pattern:

| Column | Drum  |
| ------ | ----- |
| 0      | Kick  |
| 1      | Snare |
| 2      | Hi-Hat|
| 3      | Clap  |
| 4      | Tom   |
| 5      | Kick  |
| 6      | Snare |
| 7      | Hi-Hat|

Scene buttons (right column) trigger all 5 drum voices simultaneously.

## License

See [LICENSE](LICENSE).
