# 🌙 Room Intelligence, version 1: the hackathon prototype (Oct 2026)

> This page is the original README from the Nebius × NVIDIA hackathon, kept as it was. For the current device and app, see the [main README](../README.md). Paths to the Apps Script and firmware below are relative to the repository root.

**An ESP32 bedroom sensor + Oura ring + NVIDIA Nemotron on Nebius Token Factory.
Every 5 minutes, my body and my room on one timeline. Code calculates every number. The model explains them. The reed switch keeps everyone honest.**

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](../LICENSE)
· Built for the **Nebius × NVIDIA Global AI Hackathon** — track: **Physical AI**

> 🎬 **Demo video (3 min):** [watch on YouTube](https://youtu.be/0IP8RZXr5tk)<br>
> 🖼️ **Morning report in Telegram:** [what is in it](#what-arrives-in-the-morning)

---

![The v3 morning report: you × your room, a real night (15→16 Oct)](screenshots/morning-report-v3-16oct-frame.png)

<sub>The v3 report for a real night (15→16 Oct): `Code_v3.gs` built it from the real bedroom and Oura data; it is drawn in Telegram's style,
and the text is the code's draft before Nemotron rewrites it. The room stayed at 22.5–23.8 °C all night with the window open;
my HRV was **32 ms vs 42 ms** on my other nights, lower in every sleep stage, and my pulse **69 vs 60 bpm**.</sub>

---

## The problem

A sleep tracker tells you *what* happened: short deep sleep, low HRV, restless night.
It can't tell you *why* — because it has no idea what your bedroom was doing.
Was it too warm? Was the air stale because the window was shut? Was it noisy?

Room Intelligence closes that gap. A small sensor box on the bedside table records the room all night.
In the morning, the system lines up the room with your Oura night and sends a short, honest explanation to Telegram:
what the room did, how your body responded, and **one thing to try tonight**.

It is an **n-of-1 experiment on one person**, not a medical device. One night is a hint, not proof — and the report says so.

---

## Ring × room: every 5 minutes (v3)

Oura keeps three **5-minute series** inside every night: heart rate, HRV and sleep stage. Most apps only show their averages.
Version 3 joins **every 5-minute point of my body with the room readings from the same minutes** (±3 min) and compares
**within the same sleep stage** — HRV is naturally different in deep, light and REM sleep. The morning report now leads with
**YOU × YOUR ROOM** (what the room did, what my HRV and pulse did) and **YOUR MAP** (my HRV and pulse at each room temperature, all nights).

What the first 7 nights with both data streams showed:

| Room | My HRV | My pulse |
|---|---|---|
| 20–21 °C (6 nights) | 43 ms | 60 bpm |
| 22 °C (6 nights) | 40 ms | 60 bpm |
| 23 °C (4 nights) | 34 ms | 66 bpm |
| 24 °C (1 night) | 29 ms | 72 bpm |

- Hottest night (23.1 °C): HRV **32 vs 42 ms** on my other nights, **lower in every sleep stage**; pulse **69 vs 60 bpm**.
- Another night crossed 22.5 °C for **80 minutes** before dawn: HRV **33 vs 39 ms** in the same sleep stages the rest of that night.
- Within a night, small temperature swings showed no link — the room matters as a whole-night setting, so the fix is setting it before bed.

Seven nights and one hot night carry most of this: the report calls it **a hint, not a rule**, until more nights agree.
`fusionBacktest()` recomputes 34 of these numbers from Oura and the sheet and checks them against an independent calculation (all match).
How it is built: [docs/HOW_THE_CODE_WORKS.md, section 4](HOW_THE_CODE_WORKS.md).

---

## What arrives in the morning

Since v3 the message starts with the link between you and the room (the report at the top of this page):

- **🫀 YOU × YOUR ROOM** — the room in the minutes the ring recorded, your HRV and pulse against your other nights,
  and what moved together: warm or stuffy minutes compared with the same sleep stages the rest of the night.
- **🗺 YOUR MAP** — your HRV and pulse at each room temperature, across all nights; it grows every night.
- **✅ Tonight** — one thing to try. **Why?** and **Details** (scores, you vs your usual, bedroom numbers) are folded.
- **The night chart** — CO₂, window and temperature on top, **your HRV** and Oura sleep stages below, on one time axis.
- How sure it is: *"warm minutes went with a worse HRV or pulse on 2 of 3 nights that had them — a hint, not a rule yet."*

<sub>The previous layout as a real Telegram screenshot: [v2 report, 19 Oct](screenshots/morning-report.png).</sub>

---

## How it works

![Report pipeline](diagrams/report-pipeline_en.png)

1. **ESP32 in the bedroom** reads CO₂, temperature, humidity, noise, light and a **reed switch on the window**.
   It sends a row every 2 minutes, plus an instant row whenever the window opens or closes.
2. **Google Apps Script** (`doPost`) appends each row to a Google Sheet.
3. **Every 30 minutes** after 6:00, `morningCheck` asks Oura whether last night is ready
   (or it's past 12:00). Then `sendDailyReport` runs once per day.
4. **Code computes everything:** the night window (from Oura bedtime), room statistics for that window,
   **the ring × room join** (every 5-minute heart rate, HRV and sleep stage with the room in the same minutes; tonight vs your other nights,
   warm and stuffy minutes vs the same sleep stages; your temperature map), comparisons with your own baseline, verdicts, the main suspect, and fallback texts.
5. The code writes a **correct draft** of the four fields (`headline`, `subline`, `why`, `tip`): the links it found and the action for tonight.
   **NVIDIA Nemotron** (via **Nebius Token Factory**) rewrites the draft for a person, adding numbers from the facts.
6. **Code checks every field** before it reaches you (see below). Bad fields are replaced by the code's own text.
7. **Telegram** receives an HTML dashboard led by *YOU × YOUR ROOM* and *YOUR MAP*, and a night chart (CO₂, temperature, window, your HRV and Oura sleep stages).
   A row is written to the `Sleep Report` sheet for history.

<details><summary><b>The full process as BPMN 2.0</b>, drawn from the code (Code_v3.gs 3.0.0 + firmware v2; the ring × room step is green)</summary>

[![BPMN: the full report process](diagrams/room-intelligence-report-process_v4_en.png)](diagrams/room-intelligence-report-process_v4_en.png)

<sub>Click to open full size. Lanes: ESP32 firmware · `doPost` (receiving rows) · `morningCheck → sendDailyReport` (the morning report) · `pollTelegram` (commands).</sub>
</details>

Function-by-function map of the code: [docs/HOW_THE_CODE_WORKS.md](HOW_THE_CODE_WORKS.md).

---

## How we use NVIDIA Nemotron and Nebius Token Factory

| | |
|---|---|
| **Model** | `nvidia/Nemotron-3_5-Lightning` (open model, served by Nebius Token Factory) |
| **API** | OpenAI-compatible `/chat/completions` on Token Factory |
| **Mode** | reasoning off: `chat_template_kwargs: { enable_thinking: false }` — short, fast, no `<think>` |
| **Task** | rewrite the code's correct draft for a person: warmer, clearer, with concrete numbers — strict JSON `headline`, `subline`, `why`, `tip` |
| **Where in the code** | `apps-script/Code_v3.gs` → `nebiusChat_()`, `dashTexts_()` |

![Where Nemotron works](diagrams/nemotron-detail_en.png)

### Why the model can't make things up

The model never sees raw data and never does arithmetic. It gets a short fact sheet that the code already computed,
including **verdicts that it must not contradict**. Then every answer goes through checks:

- **Number whitelist** — every number in `why` must appear in the input, written exactly the same way.
- **No digits** in `headline`, `subline` and `tip`.
- **Length limits** per field.
- **Language** — English only (no Cyrillic), no `<think>` leftovers, no internal words like "code", "facts", "verdicts".
- **No contradiction** — the headline can't call the night fine when two or more sleep metrics were worse, and can't get
  the room direction wrong ("humidity low" at 69 %, "chilly" at 23 °C).
- **No causes on thin data** — no "caused" or "due to" ever, and no room→body links when under 3 hours of sleep were recorded.
- **Valid JSON** — otherwise the model is asked again.

If a check fails, the model gets **one retry** with the list of problems.
After that, **good fields from Nemotron are kept and bad ones are replaced by the code's fallback text**.
If the model is unavailable, the report still goes out — fully from code.
Every report records its AI status (`ok`, `partial`, `rejected`, `fallback`, `api_error`, `no_model`) in the `Sleep Report` sheet.

### Evaluation: we measured it, it lost, we fixed it · [method](EVALS.md)

![Judges' verdicts v1 vs v2](diagrams/eval-v1-v2_en.png)

26 cases (3 real nights, 10 clear situations, 8 broken inputs, 5 traps) × 3 runs. Two judge models from different families,
both on Nebius Token Factory — `nvidia/Nemotron-3-Ultra-550b-a55b` and `Qwen/Qwen3.5-397B-A17B` — compare Nemotron's report
with the code-only template, blind, each pair twice (Nemotron as X, then as Y). Rubric: accuracy, explanation, actionability, clarity, honesty.
The full method, with a diagram of every step: [docs/EVALS.md](EVALS.md).

**v1 — Nemotron wrote from the facts and picked the tip itself.** The template won (46 % and 54 % of cases).
The judges' reasons showed why: the model defaulted to *"open the window"* — even in a 14.8 °C room — and named causes
where the code had found no link. Our own prompt had primed it with example tips.

**v2 — the code writes a correct draft (links and the tip's action), Nemotron rewrites it.**

| | v1 | v2 |
|---|---|---|
| Nemotron-3-Ultra judge: Nemotron / template better | 27 % / 46 % | **42 % / 4 %** |
| Qwen3.5-397B judge: Nemotron / template better | 35 % / 54 % | **38 % / 8 %** |
| Nemotron's first answer passes all hard checks | 63 % | **77 %** |
| Errors that reached the user | 0 | **0** |

In v2 Nemotron scores above the template on accuracy, explanation, clarity and honesty with both judges
(explanation 4.65 vs 4.21 and 4.83 vs 4.37); actionability is level with one judge (4.50 vs 4.52).
The judges agree with each other on 11 of 12 cases with a stable verdict.

**Honest caveats.** Ties grew to 54 %: both versions now say the same thing and differ in wording, so position bias decides more often —
judge self-consistency fell from 81 % to 60 %, which is why every pair is judged in both orders.
Only 3 of 26 cases are real nights so far.

**Human blind review (me, 26 pairs, v2): Nemotron 13 · template 12 · tie 1.** For a person, v2 and the template read almost
the same — v2 keeps the template's meaning by design, so the extra value of the rewrite in a four-line card is small; when the
template was preferred, Nemotron's version was on average longer. So the morning card proves Nemotron can be made **safe**
(as accurate as code, judged slightly better); the next step puts it where a template can't exist at all: answering free questions
about your own nights in Telegram.

**What the evals found along the way** — each became a fix and a test case:

| Finding | Whose error | Fix |
|---|---|---|
| "Your body coped" on an 8-minute night with 5 worse metrics (real report, [INC-001](EVALS.md)) | Nemotron | body-verdict check |
| "Humidity low" at 69 % — **both judges scored it 5/5 for accuracy** | Nemotron (and the judges) | room-direction check |
| "Open window wider" when it was open all night | Nemotron | tip vs window check |
| "Open the window" in a cold room; causes where the code found none | Nemotron (prompt design) | v2: the code chooses the action and the links |
| "Solid night" with two worse metrics; "the room wasn't the problem" with no room data | code template | thresholds and wording fixed |
| No room→sleep link for a cold room, none for a good room | code verdicts | links added |
| Our check rejected "cool room" at 18.4 °C (true) | our check | only strong words count |

---

## Hardware

![Breadboard schematic](diagrams/schematic-breadboard_en.png)

| Part | What it measures | Pins (ESP32) |
|---|---|---|
| Freenove ESP32-WROVER CAM | brain + Wi-Fi; the camera is used **only as a light meter** | — |
| Sensirion SCD41 | CO₂ (ppm) | SDA **GPIO13**, SCL **GPIO14**, 3V3, GND |
| DHT22 (3-pin module) | temperature, humidity | DATA **GPIO2**, 3V3, GND |
| KY-038 | noise (analog) | AO **GPIO32** (ADC1), D0 not used |
| Reed switch + magnet | window open / closed — **ground truth** | **GPIO15** → GND (internal pull-up), ~3 m cable |
| USB 5 V / 2 A or power bank | power | USB |

⚠️ **Before flashing, unplug the DHT22 DATA wire.** GPIO2 is a strapping pin and the module's pull-up blocks upload ("Failed to connect").
I²C is on 13/14 because the camera uses 21/22.

Wiring diagram: [`wiring-sensors-esp32_en.png`](diagrams/wiring-sensors-esp32_en.png)

---

## Setup

You need: the hardware above, an Oura ring, a Google account, a Telegram account and a Nebius Token Factory API key.

### 1. Google Sheet + Apps Script

1. Create a Google Sheet and name the first tab **Sensor Data**. Open **Extensions → Apps Script**.
2. Paste `apps-script/Code_v3.gs`. For evaluation, add a second script file `Evals` with `apps-script/Evals.gs`. Run `fusionBacktest()` once to build the ring × room history (`Fusion 5min` tab).
3. Add the **OAuth2 for Apps Script** library (needed for Oura): Libraries → `+` → script ID
   `1B7FSrk5Zi6L1rSxxTDgDEUsPzlukDsi4KGuTMorsTQHhGBzBkMun4iDF` → Add.
4. **Project Settings → Script Properties** — add:

   | Property | Value |
   |---|---|
   | `OURA_CLIENT_ID`, `OURA_CLIENT_SECRET` | from your Oura developer app |
   | `TELEGRAM_BOT_TOKEN` | from @BotFather |
   | `TELEGRAM_CHAT_ID` | your chat ID |
   | `NEBIUS_API_KEY` | Nebius Token Factory key |
   | `NEBIUS_MODEL` | `nvidia/Nemotron-3_5-Lightning` |
   | `SECRET_KEY` | any long random string — **must match** `SHARED_SECRET` in the firmware |

5. Run `setupSensorHeaders()` once.
6. **Deploy → New deployment → Web app** (execute as you, access: anyone). Copy the web app URL.
7. Run `authorize()` and open the logged link to connect Oura.
8. Run `setupTrigger()` (30-minute `morningCheck`) and `setupCommands()` (Telegram commands).
9. Run `checkSetup()`, then test: `testTelegram()`, `testNemotron()`, `sendDashboardDemo()`.

**Telegram commands:** `/report` recalculates and resends today's report · `/skip` marks a missed night
(no report or reminders today) · `/status` shows what data is available · `/help`.

### 2. Firmware (ESP32)

1. Arduino IDE + **esp32** board package. Board: *ESP32 Wrover Module*, PSRAM **enabled**.
2. Install the libraries this firmware actually includes: **DHT sensor library** by Adafruit (+ its **Adafruit Unified Sensor** dependency) and **Sensirion I2C SCD4x**. `WiFi.h`, `HTTPClient.h`, `Wire.h`, `Preferences.h`, `time.h` and `esp_camera.h` ship with the ESP32 board package — nothing to add for those.
3. Copy `esp32/secrets.h.example` → `esp32/room_intelligence_v2/secrets.h` and fill in
   `WIFI_SSID`, `WIFI_PASSWORD`, `SHEETS_URL` (the web app URL) and `SHARED_SECRET`.
4. **Unplug DHT22 DATA**, upload, plug it back.
5. Open Serial Monitor at **115200**: you should see a sensor line and `Sheets: 200` or `302` every 2 minutes,
   and an instant row when you move the magnet away from the reed switch.

---

## Data

**Sensor Data** (one row every 2 min + one per window event):
`Date · Temp °C · Humidity % · Brightness · (legacy, empty) · Sound · CO₂ ppm · Window Contact (open/closed)`

**Oura Sleep** — one row per night from the Oura API.
**Sleep Report** — one row per morning: room stats, Oura metrics, AI status and the explanation text.
**Run Log** — one row per report and per command: Oura pieces, sleep minutes, night window, AI status and problems.

---

## Privacy and safety

- **No photos leave the device.** The camera is only read as a brightness number.
- All data lives in **your own** Google Sheet. The only external calls are Oura, Nebius Token Factory, QuickChart (chart image) and Telegram.
- Secrets live in Script Properties and in a git-ignored `secrets.h` — never in the repository.
- This is **not medical advice**. Single-night results are presented as hints ("may", "is consistent with"), never as causes.

## Known limitations

- **One person, few nights.** Correlations need weeks of data. The Oura API also limits unapproved apps to 10 users.
- **Light** is the camera's frame brightness with auto-exposure — a rough indicator, not lux.
- **Noise** is the signal swing of a cheap analog microphone; Wi-Fi adds interference. Treat it as relative.
- **CO₂ recalibration** assumes outdoor air ≈ 420 ppm when the window has been open ≥ 15 min; in a city it can be higher.
- Broken sleep arrives from Oura in pieces; they are merged into one night. Under 3 hours of sleep, the report does not link the room to the body.

---

## What changed during the submission period

✅ **Done so far:**
- Connected **NVIDIA Nemotron via Nebius Token Factory** for the morning explanation, with per-field validation, one retry and code fallback.
- Replaced camera-based window detection (it fails in the dark) with a **reed switch as ground truth**.
- Added **CO₂ (SCD41)** and **noise (KY-038)**; firmware v2: rows every 2 minutes + instant rows on window events, on-board CO₂ recalibration.
- New **Telegram dashboard** with a night chart (room + Oura sleep stages).
- **Evaluation harness** (`Evals.gs`): 26 cases × 3 runs, two judge models from different families, both orders, human blind review.
- **v1 → v2 of the Nemotron step**, driven by the evals: the code writes a correct draft, Nemotron rewrites it; new hard checks for the body verdict, room direction, tip action and "no link".
- **Broken-sleep nights** (real incident, 19 Oct): pieces of one night are merged; the early report waits for Oura's sleep score; "no data" is sent once.
- **Telegram commands** `/report`, `/skip`, `/status`, `/help` and a `Run Log` tab.
- **v3 — ring × room every 5 minutes** (28 Oct): Oura's 5-minute heart rate, HRV and sleep stage joined with the room in the same minutes, compared within the same sleep stage; the report leads with *YOU × YOUR ROOM* and *YOUR MAP*; HRV on the night chart; `fusionBacktest()` checks 34 numbers on 7 real nights against an independent calculation. On the 23 constructed eval cases the model input, draft and checks are identical to 2.3.0, so the measured path did not change.

🔄 **In progress:**
- **"Ask your room"** — Nemotron as a Telegram chat bot answering free questions about your own nights (code selects and computes, the model explains, the answer is checked). It is deployed with `Code_v3.gs` 3.0.0 but **not evaluated yet**; the eval numbers in this README were measured on version 2.2.0.

## Feedback on Nebius Token Factory and NVIDIA models

⏳ To be added before the submission deadline.

## Repository structure

```
apps-script/   Code_v3.gs (sensor intake, Oura, ring × room, report, Telegram commands), Code_v2.gs (previous version), Evals.gs
esp32/         room_intelligence_v2/ (firmware), secrets.h.example
docs/          EVALS.md, HOW_THE_CODE_WORKS.md, TROUBLESHOOTING.md, diagrams/, eval-results/, screenshots/
```

## Roadmap

- Make Nemotron a chat bot for the room ("Ask your room"), with its own evals
- Hot-room advice: prefer "turn the radiator down" when the window was closed
- Two weeks of nights → first real room ↔ sleep relationships
- PCB shield and enclosure (pins will change: see this folder)
- Battery + deep sleep
- Small pilot with 5–10 Oura users

## License

[MIT](../LICENSE) © 2026 Julia · Solder & Sugar
