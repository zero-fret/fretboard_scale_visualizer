# Fretboard Scale Visualizer

A lightweight, dependency-free guitar fretboard reference that plots any scale or mode across the neck in standard tuning. The entire app lives in one HTML file — no build step, no install, no external assets or network requests.

![Status](https://img.shields.io/badge/status-working-brightgreen)
![Dependencies](https://img.shields.io/badge/dependencies-none-lightgrey)
![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)

## Features

- **12 root notes** — C, C#, D, D#, E, F, F#, G, G#, A, A#, B
- **14 scales & modes** — major/minor, pentatonics, church modes, harmonic/melodic minor, blues, and more (full list below)
- **24-fret neck** with realistic equal-temperament fret spacing, tapered string gauges, nut, body cap, and position inlays (double dots at the 12th and 24th frets)
- **Three label modes** for the fret dots: note names, scale degrees, or off
- **Color coding** — root notes in red, other scale tones in blue
- **Summary panel** showing the selected root + scale, interval formula, and the actual notes of the scale as chips
- **Responsive dark UI** that stacks into a single column on narrow screens
- **Works offline** — just open the file

## Quick Start

No installation required. Either:

1. Open `fretboard_scale_visualizer.html` directly in any modern browser, or
2. Serve it locally:

   ```powershell
   # PowerShell
   python -m http.server 8000
   # then open http://localhost:8000/fretboard_scale_visualizer.html
   ```

## Usage

1. Pick a **root note** from the left panel.
2. Pick a **scale / mode** from the middle panel.
3. Switch dot labels between **Note names**, **Scale degrees**, and **Off** in the Options panel.
4. Hover any dot to see its note name, the scale, and whether it is the root or its degree.

## Scales Included

| Scale / Mode | Intervals (semitones) |
|---|---|
| Major (Ionian) | 0 · 2 · 4 · 5 · 7 · 9 · 11 |
| Minor (Aeolian) | 0 · 2 · 3 · 5 · 7 · 8 · 10 |
| Major Pentatonic | 0 · 2 · 4 · 7 · 9 |
| Minor Pentatonic | 0 · 3 · 5 · 7 · 10 |
| Dorian | 0 · 2 · 3 · 5 · 7 · 9 · 10 |
| Phrygian | 0 · 1 · 3 · 5 · 7 · 8 · 10 |
| Lydian | 0 · 2 · 4 · 6 · 7 · 9 · 11 |
| Mixolydian | 0 · 2 · 4 · 5 · 7 · 9 · 10 |
| Locrian | 0 · 1 · 3 · 5 · 6 · 8 · 10 |
| Harmonic Minor | 0 · 2 · 3 · 5 · 7 · 8 · 11 |
| Melodic Minor | 0 · 2 · 3 · 5 · 7 · 9 · 11 |
| Blues | 0 · 3 · 5 · 6 · 7 · 10 |
| Phrygian Dominant | 0 · 1 · 3 · 5 · 7 · 8 · 10 |
| Whole Tone | 0 · 2 · 4 · 6 · 8 · 10 |

## How It Works

- **Tuning:** standard E A D G B e, strings stored low → high and rendered top → bottom reversed.
- **Intervals:** each scale is defined as an array of semitone offsets from the root; a fret belongs to the scale when `(string_note + fret − root) mod 12` matches one of those offsets.
- **Fret spacing:** positions follow the equal-temperament formula `x = L · (1 − 2^(−f/12))`, so wider intervals appear closer together toward the body, just like a real fretboard.
- **Rendering:** plain DOM/CSS — strings, frets, inlays, and note dots are rebuilt on each selection change; there is no canvas or framework.

## Project Structure

```
fretboard_scale_visualizer/
├── fretboard_scale_visualizer.html   # Entire app: markup, styles, and JavaScript
├── LICENSE                            # GNU General Public License v3.0
└── README.md
```

## Possible Improvements

- Flat enharmonic spelling toggle (e.g. C# / Db)
- Alternate tunings (drop D, open G, DADGAD, …)
- Arpeggio / chord-tone overlay
- Scale pattern boxes and position shapes
- Export the neck diagram as an image or SVG

## License

Distributed under the **GNU General Public License v3.0** (GPL-3.0). See [`LICENSE`](LICENSE) for the full text. In short, anyone may copy, modify, and redistribute this software, but derivative works must also be released under the GPL-3.0.
