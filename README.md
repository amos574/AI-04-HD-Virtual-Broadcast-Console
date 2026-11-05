# AI-04 HD Live Event Mixing Console 🎛️⚡

A lightweight, zero-latency digital live audio mixing console designed specifically for the **Audio Array AI-04 HD USB Audio Interface**. Built entirely using vanilla Web Audio API and modern browser standards with no external dependencies.

This console serves as the primary live sound and Front-of-House (FOH) mixing desk for our upcoming **Vacation Bible School (VBS)**, the **VBS Grand Finale**, and all regular church services and events.

---

## 🌟 Key Features

### 1. 4-Channel Dedicated Architecture
* **Ch 1 – Vocal / Preacher (Electric Blue):** Discrete hardware routing for Microphone Input 1 (Left). Equipped with an 80Hz Low-Cut (HPF), 3-band parametric EQ, optical-style dynamics compressor, pan, and church reverb send.
* **Ch 2 – Instrument / Keyboard (Amber):** Discrete hardware routing for Instrument/Line Input 2 (Right). Includes full tone shaping, compressor, and independent reverb send.
* **Ch 3 – Media / Backing Tracks (Purple):** Integrated audio file player for worship tracks, sermon background pads, and prelude music. Features transport controls (Play, Pause, Scrub, Loop) and toggleable **Auto-Ducking** (music automatically lowers when speech is detected on Ch 1).
* **Master Bus (Crimson):** Stereo summing strip with master fader, dual L/R peak meters, and a transparent safety brickwall peak limiter to prevent digital clipping and speaker blowout.

### 2. Live Operator Controls
* **Global FX Bypass:** A single master button (`ALL FX BYPASS`) that flattens all channel EQs, filters, and reverbs instantly for dry speech during announcements or prayer, while leaving the safety brickwall limiter active.
* **Hardware Device Routing:** Explicit `INPUT` and `OUTPUT` device selectors leveraging the `setSinkId()` API to lock playback directly to the Audio Array interface and bypass Windows system defaults.
* **Real-time Observability:** High-performance 60 FPS HTML5 Canvas LED VU meters (-48 dB to +6 dB) across all individual channels and the master bus.
* **Persistent Presets:** Permanent browser `localStorage` memory for saving, updating, and recalling scene setups (`Sunday Worship`, `Sermon / Preach`, `Full Band`).
* **Zero-Scroll Viewport:** Strict 100vh responsive layout engineered to keep all channel faders and controls visible on one desktop screen without vertical scrolling.

---

## 🔌 Hardware Setup & Signal Flow
[Mics & Instruments] ──► [Audio Array AI-04 Soundcard]
│ (USB)
▼
[Chrome: AI-04 Live Console]
(DSP, FX, Reverb, Media)
│ (USB Main Mix via setSinkId)
▼
[Audio Array AI-04 Soundcard]
│ (1/4" Main Outs)
▼
[Church PA / House Sound System]
### Pre-Event Connection Checklist:
1. Connect the **Audio Array AI-04** soundcard to the mixing laptop via USB.
2. Turn the physical **MIX** knob on the front panel fully clockwise to **DAW** (100% right) to mute raw analog passthrough and monitor only processed console audio.
3. Connect standard 1/4" TRS cables from the rear **MAIN OUT (L/R)** to the church amplifier or active speakers.

---

## 🚀 Quick Start & Operation

1. Open the console via **Google Chrome** (or launch it as an installed PWA).
2. Ensure the top bar devices match your hardware:
   * **INPUT:** `Audio Array AI-04` (or USB Audio Device)
   * **OUTPUT:** `Audio Array AI-04` (or USB Audio Device Speakers)
3. Click the blue **START AUDIO / LIVE** button (turns glowing red to indicate active processing).
4. Select the desired preset from the **PRESET** dropdown (e.g., *Sunday Worship*).
5. Load any worship or prelude backing tracks directly into **Ch 3** using the `< Load Audio >` button.

---

## 📦 Deployment & Installation

### Local Offline Execution
Save the `index.html` file locally and double-click to open it in Chrome. The console runs **100% offline without requiring an active internet connection**.

### PWA Desktop Installation
1. Navigate to the deployed GitHub Pages URL in Google Chrome.
2. Click the install icon in the address bar (or click **Menu (⋮)** > **Cast, save, and share** > **Install page as app**).
3. The app will launch in a standalone, frameless window with its own desktop shortcut icon.

---

## 🛠️ Built With
* Pure HTML5, CSS3 (Modern Flexbox/Grid UI)
* Vanilla JavaScript (ES6+)
* Web Audio API (`AudioContext`, `BiquadFilterNode`, `DynamicsCompressorNode`, `StereoPannerNode`, `MediaStreamDestination`)
* HTML5 Canvas API for smooth 60 FPS LED VU metering

---

## 👥 Media & Audio Team
Maintained by the Church Media & Sound Team for worship services, VBS, and live events.
