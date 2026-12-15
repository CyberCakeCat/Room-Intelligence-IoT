# 🌙 Room Intelligence: why did I sleep badly?

**A small sensor on the bedside table, an iPhone app, and your sleep tracker on one timeline.
Your tracker knows how you slept. Room Intelligence shows what the bedroom was doing at the same minutes, and gives you one thing to try tonight.**

[![Code: MIT](https://img.shields.io/badge/code-MIT-green.svg)](LICENSE)
[![Hardware: CERN-OHL-S-2.0](https://img.shields.io/badge/hardware-CERN--OHL--S--2.0-blue.svg)](hardware/LICENSE)
· Started at the **Nebius × NVIDIA Global AI Hackathon** (Oct 2026) · made by [Solder & Sugar](https://cybercakecat.github.io/solder-sugar/)

<p align="center">
  <img src="images/rev-c/pebble.jpg" width="49%" alt="Room Intelligence rev C in its pebble case">
  <img src="images/rev-c/see-inside.jpg" width="49%" alt="See-through view: the board and modules inside the case">
</p>

---

## What's new (December 2026)

- **Our own board, rev C.** A 34 × 47 mm black board for a Seeed XIAO ESP32-C3 and four sensor modules, all hand-solderable. Ordered from PCBWay. Schematic, gerbers and the KiCad project are in [`hardware/`](hardware/).
- **A pebble case**, 46 × 59 × 28 mm, two screws, air in from below and out at the back. STL files in [`hardware/rev-c/case/`](hardware/rev-c/case/).
- **An iPhone app** instead of a Telegram message. It reads your night from Apple Health (Apple Watch, or an Oura ring through Health) and puts it next to the room.

---

## The app

<p align="center">
  <img src="images/app/1-night.jpg" width="32%" alt="The night: sleep stages, temperature, CO2, humidity and noise on one time axis">
  <img src="images/app/2-wake-up.jpg" width="32%" alt="One wake-up: pulse around that minute, HRV before it, and what the room was doing">
  <img src="images/app/3-tonight.jpg" width="32%" alt="Wake-ups of the night, body and room together, and one thing to try tonight">
</p>
<p align="center"><sub>Screens from the app in testing, shown with a sample night (not real data).</sub></p>

1. **The night.** Sleep stages from your tracker and the room on the same time axis: temperature with your comfort band, CO₂ with the 1,000 ppm line, humidity, noise.
2. **Each wake-up.** Your pulse around that minute, HRV before it, which stage you woke from, and what the room was doing right then. The app says how strong the hint is ("weak hint", "clear hint"), and never says "caused".
3. **Tonight, try one thing.** One action for this evening, picked from your own best nights.

The app is in private testing on my own iPhone. Its code and the analysis behind it are not open source for now. This repository holds the hardware and the open part of the story: the hackathon prototype with its full code and evals.

---

## Plans for 2027

- **Fully local, for privacy.** I want Room Intelligence to work with no cloud at all: the sensor talks to the phone, the analysis runs on the iPhone, and your nights stay on your own device.
- **Help for research.** I'd like the device and the app to be useful for scientific projects about sleep and the bedroom environment, working together with researchers.
- **Perimenopause.** Hot flashes and night sweats wake many women up, and the bedroom's temperature and air are part of that night. I plan to study this topic and how Room Intelligence could help with it.

---

## How it works

```
sensor (XIAO ESP32-C3)  ──every 1–2 min──▶  cloud  ──▶  iPhone app
  CO₂, temperature, humidity,                              ▲
  light, sound, window open/closed                         │
                                     Apple Health (Apple Watch / Oura): sleep stages, pulse, HRV
```

The same rules as in the prototype:

- **Code computes every number.** Text only explains numbers that are already calculated.
- **One night is a hint, not proof.** Patterns need many nights, and the app says so.
- **The window has a real sensor.** A reed switch tells the app whether the window was open, so it never has to guess.
- **Not medical advice.** It is an n-of-1 tool for looking at your own room.

---

## Hardware

| | rev C (now) |
|---|---|
| Brain | Seeed XIAO ESP32-C3, Wi-Fi 2.4 GHz, powered by USB-C |
| Air | SCD41: CO₂, temperature, humidity |
| Light | BH1750 (GY-302) |
| Sound | INMP441 I²S microphone |
| Window | reed switch + magnet |
| Status | 5 mm LED |
| Board | 34 × 47 mm, 2 layers, black, every pin labelled in white |

<p align="center">
  <img src="images/rev-c/kicad-top-bottom.jpg" width="80%" alt="rev C board, bottom and top, from KiCad">
</p>

### Schematic

[![rev C schematic](images/rev-c/schematic.png)](hardware/rev-c/schematic.pdf)

<sub>Click for the full PDF. KiCad checks: ERC 0 errors, DRC 0 violations, 0 unconnected.</sub>

### Pin map (XIAO ESP32-C3)

| XIAO pin | Goes to |
|---|---|
| D1 | Window reed switch (to GND, internal pull-up) |
| D2 | Status LED (220 Ω) |
| D3 / D10 / D7 | Microphone SCK / WS / SD (L/R to GND) |
| D4 / D5 | I²C SDA / SCL: SCD41 at 0x62, BH1750 at 0x23 |
| D9 | BOOT button for Wi-Fi setup (pin hole in the base) |
| D0, D6, D8, 5V | free, on pads |

<p align="center">
  <img src="images/rev-c/take-apart.jpg" width="49%" alt="Case taken apart: lid, board with modules, base">
  <img src="images/rev-c/board-under.jpg" width="49%" alt="Underside: XIAO ESP32-C3 on its headers and the short sensor wires">
</p>

Gerbers, KiCad files, BOM and case STL: **[hardware/README.md](hardware/README.md)**.

---

## How it started: the hackathon prototype (Oct 2026)

Version 1 was a breadboard, a Google Sheet, the Oura API and NVIDIA Nemotron on Nebius Token Factory writing a morning report to Telegram. All of that code is open and stays here. The full write-up with setup steps is in **[docs/HACKATHON.md](docs/HACKATHON.md)**, and there is a 🎬 [3-minute demo video](https://youtu.be/0IP8RZXr5tk).

![Report pipeline of the prototype](docs/diagrams/report-pipeline_en.png)

1. **ESP32 in the bedroom** reads CO₂, temperature, humidity, noise, light and a **reed switch on the window**, a row every 2 minutes plus an instant row when the window opens or closes.
2. **Google Apps Script** stores each row in a Google Sheet.
3. In the morning it waits for Oura to finish the night, then **code computes everything**: the night window, room statistics, every 5-minute point of heart rate, HRV and sleep stage joined with the room in the same minutes, and a comparison with my own usual nights.
4. Code writes a correct draft. **Nemotron** rewrites it for a person, and **code checks every field** (numbers must come from the input, no "caused", no contradictions, length, language). A failed field falls back to the code's own text.
5. **Telegram** gets a short report and a night chart.

<details><summary><b>The whole process as BPMN 2.0</b>, drawn from the code</summary>

[![BPMN: the full report process](docs/diagrams/room-intelligence-report-process_v4_en.png)](docs/diagrams/room-intelligence-report-process_v4_en.png)
</details>

### What 7 nights of ring × room showed

| Room | My HRV | My pulse |
|---|---|---|
| 20–21 °C (6 nights) | 43 ms | 60 bpm |
| 22 °C (6 nights) | 40 ms | 60 bpm |
| 23 °C (4 nights) | 34 ms | 66 bpm |
| 24 °C (1 night) | 29 ms | 72 bpm |

On the hottest night (23.1 °C) my HRV was **32 vs 42 ms** on my other nights, lower in every sleep stage, and my pulse **69 vs 60 bpm**. Seven nights and one hot night carry most of this, so it is a hint, not a rule. `fusionBacktest()` recomputes 34 of these numbers and checks them against an independent calculation (all match).

### Evals: the model lost to a template, then we fixed it

![Judges' verdicts v1 vs v2](docs/diagrams/eval-v1-v2_en.png)

26 cases × 3 runs, two judge models from different families, every pair judged in both orders.

| | v1 | v2 |
|---|---|---|
| Nemotron-3-Ultra judge: Nemotron / template better | 27 % / 46 % | **42 % / 4 %** |
| Qwen3.5-397B judge: Nemotron / template better | 35 % / 54 % | **38 % / 8 %** |
| Nemotron's first answer passes all hard checks | 63 % | **77 %** |
| Errors that reached the user | 0 | **0** |

In v1 the model wrote from the facts and picked the tip itself, and it kept saying "open the window", even in a 14.8 °C room. In v2 the code picks the links and the action, and the model only rewrites. Method and every finding: [docs/EVALS.md](docs/EVALS.md).

### Breadboard hardware

![Breadboard schematic](docs/diagrams/schematic-breadboard_en.png)

| Part | What it measures | Pins (ESP32) |
|---|---|---|
| Freenove ESP32-WROVER CAM | brain + Wi-Fi; the camera is used **only as a light meter** | — |
| Sensirion SCD41 | CO₂ (ppm) | SDA **GPIO13**, SCL **GPIO14** |
| DHT22 | temperature, humidity | DATA **GPIO2** |
| KY-038 | noise (analog) | AO **GPIO32** |
| Reed switch + magnet | window open / closed | **GPIO15** → GND |

Wiring diagram: [docs/diagrams/wiring-sensors-esp32_en.png](docs/diagrams/wiring-sensors-esp32_en.png)

### Code of the prototype

- [`apps-script/`](apps-script/): Google Apps Script (sensor intake, Oura, ring × room, report, Telegram commands, evals)
- [`esp32/room_intelligence_v2/`](esp32/room_intelligence_v2/): breadboard firmware
- [docs/HOW_THE_CODE_WORKS.md](docs/HOW_THE_CODE_WORKS.md), [docs/EVALS.md](docs/EVALS.md), [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md)

---

## Repository structure

```
hardware/      rev C: schematic, gerbers, KiCad project, BOM, case STL, 3D model
images/        renders of rev C and app screens
apps-script/   hackathon prototype: Google Apps Script
esp32/         hackathon prototype: ESP32-WROVER firmware, secrets.h.example
docs/          HACKATHON.md, how the code works, evals, troubleshooting, diagrams
```

## Privacy

- The rev C sensor has no camera. It is designed to send numbers only: the microphone gives a loudness level, never audio.
- Wi-Fi passwords and keys live in a git-ignored `secrets.h`, never in this repository.

## License

Code: [MIT](LICENSE). Hardware files in `hardware/`: [CERN-OHL-S-2.0](hardware/LICENSE). © 2026 Julia · Solder & Sugar
