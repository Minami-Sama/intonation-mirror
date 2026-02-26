# Intonation Mirror

A real-time intonation practice tool for string instruments. Not a tuner — a mirror for your pitch.

**[Launch Intonation Mirror](https://minami-sama.github.io/VN001/tuner009.html)**

## What is this?

Intonation Mirror gives you continuous visual feedback on your pitch accuracy while you play. The entire screen changes color based on how far you are from the correct pitch — green when you're in tune, shifting toward red (sharp) or blue (flat) as you deviate.

Unlike a tuner, which tells you whether a note is correct *after* you play it, Intonation Mirror shows you *while* you play — so you can adjust in real time and build muscle memory for correct finger placement.

## Key Feature: FLIP Mode

**This is the feature that changes everything for string players.**

In standard mode, the pitch spectrum runs high (top) to low (bottom), which is musically intuitive. But when you're playing violin, your fingers move *toward you* to raise pitch and *away* to lower it.

FLIP mode reverses the vertical axis so that the on-screen indicator moves in the same direction as your fingers. Instead of mentally translating "the arrow is high, so I need to move my finger... which way?", you simply move your finger toward the green zone. The correction becomes analog and instinctive rather than binary.

This eliminates the cognitive translation step between seeing the deviation and knowing what to do with your hand.

## Features

- **Full-screen color feedback** — Peripheral vision picks up the color without looking directly at the screen. Green = in tune (±10 cents), red = sharp, blue = flat.
- **Spectrum bar + indicator** — Vertical spectrum on the left edge with a triangle marker showing your exact position. A reference you can glance at when needed.
- **Pitch trail** — A scrolling waveform showing your pitch history (5–30 seconds configurable). See your vibrato width, consistency, and whether you tend sharp or flat. The trail freezes when you stop playing so you can review.
- **Long-tone average** — Rolling 10-second average of your cent deviation, displayed subtly. Reveals systematic tendencies you can't hear in the moment.
- **Haptic feedback** — On mobile, a short vibration pulse when you enter the "just" zone (±10 cents). Know you've hit the target without looking.
- **Adjustable A4** — Set your reference pitch (default 442 Hz).

## How to Use

1. Open the link on any device with a microphone (PC, phone, tablet)
2. Click **START** and allow microphone access
3. Play your instrument
4. Try **FLIP** mode — especially recommended for violin, viola, and cello
5. Adjust trail duration to match your practice focus (short phrases → 5s, long passages → 30s)

No installation required. Works in any modern browser.

## What This Is Good For

- **Intonation calibration** — Systematically correcting finger placement by connecting visual feedback to muscle memory
- **Vibrato analysis** — The pitch trail reveals whether your vibrato is centered, even, and consistent
- **Long-tone practice** — The rolling average shows if you're maintaining steady pitch over sustained notes
- **Identifying habits** — Discover if you consistently play sharp or flat on certain notes

## Technical Details

- YIN algorithm for robust pitch detection (handles violin harmonics well)
- Web Audio API with 48kHz sampling, 8192-sample buffer
- Median filter smoothing (3-frame) to reduce jitter
- No data leaves your device — all processing is local

## Background

This tool was born from a simple observation: existing tuners judge your pitch *after the fact*, but what string players actually need is a mirror that reflects their intonation *in real time* during practice. The FLIP feature was discovered through actual practice — it turned out that the "musically correct" orientation (high notes on top) creates cognitive friction for players whose fingers move in the opposite direction.

## License

MIT

---

*Built with curiosity and a lot of iteration.*
