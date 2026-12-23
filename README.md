# Clyft — Zero-Latency 32-Band Spectral Unmasker (VST3 / AU)

**Clyft** is a freeware, zero-latency psychoacoustic spectral unmasker and dynamic frequency carver for Windows (64-bit VST3) and macOS (Universal VST3 & Audio Unit), engineered by **Yan Siniauski** at **BorealSound**.

Instead of broadband sidechain compression that pumps the entire mix, Clyft analyzes an incoming sidechain signal (vocals, kick, snare, or lead) across **32 Bark-spaced psychoacoustic bands** and dynamically carves space in the competing track—leaving untouched frequencies completely intact.

![Clyft 32-Band Spectral Unmasker Interface](preview.png)

## Direct Downloads (v1.0.0 — Freeware)

No accounts, installers, or registration walls:
* **Windows (64-bit VST3):** Download `Clyft_Windows_VST3.zip` from the [Releases](../../releases/tag/v1.0.0) section
* **macOS (Universal VST3 & AU):** Download `Clyft_macOS_VST3_AU.zip` from the [Releases](../../releases/tag/v1.0.0) section
* **Official Product Showcase & Interactive Audio Demo:** https://github.io

## Key Features & DSP Architecture

* **32-Band Psychoacoustic IIR Filterbank (Zero Latency):** Real-time envelope detectors and dynamic peaking EQ filters spaced logarithmically from `32 Hz` to `17.5 kHz`—delivering surgical clarity without FFT windowing latency or phase pre-ringing.
* **Interactive Spectral Display:** Drag the **Low Bound** and **High Bound** handles—or slide the entire active frequency window—directly on the 60 FPS spectral monitor.
* **Auto Makeup Gain:** Continuously measures carved spectral energy and smoothly compensates remaining clean frequencies so the track steps aside without losing perceived loudness.
* **Mid / Side Carving Balance (`-100%` to `+100%`):** Carve space strictly in the center (`Mid`) for vocals and bass while keeping stereo edges (`Side`) wide and lush.
* **Delta Listen (`DELTA LISTEN`):** Solo the exact spectral difference being removed from the signal in real time.
* **6 Built-In Studio Presets:** *Vocal Pocket*, *Kick vs Bass*, *Lead Space (M/S)*, *Snare Punch*, *Guitar Unmask*, and *Full Spectrum Carve*.

## BorealSound Freeware Lineup

* **[Clyft](../Clyft/)** — Zero-Latency 32-Band Spectral Unmasker (`VST3 / AU`)
* **[Larfert](../Larfert/)** — 24-Voice Granular Reverb & Ambient Buffer Freeze (`VST3 / AU`)
* **[Velvet](../Velvet/)** — Stereo Tape Degradation & Stochastic Dropouts (`VST3 / AU`)
* **[SLOAM](../SLOAM/)** — Real-Time Tape Inertia & Variable Speed (`VST3`)

---

Engineered by **Yan Siniauski** (https://theyatree.github.io/) · **BorealSound** (https://borealsound.github.io/)
