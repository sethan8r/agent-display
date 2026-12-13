# agent-display

**English** | [Русский](README.ru.md)

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
![Board](https://img.shields.io/badge/board-ESP32--2432S028%20(CYD)-yellow)
![Claude Code](https://img.shields.io/badge/Claude%20Code-plugin-d97757)

A tiny touch screen on your desk that shows, at a glance, what every running
[Claude Code](https://code.claude.com/docs) session on your computer is doing —
so you don't have to jump between windows when a dozen agents are busy at once.

<p align="center">
  <img src="docs/img/demo-en.gif" width="320" alt="Animated screen: sessions with colored frames, one blinking yellow because it waits for permission; a tap opens its details, then settings switch the layout and the theme">
</p>
<p align="center"><sub>Mockup, drawn from the same JSON the board receives. Photos of the real board are coming.</sub></p>

Built on the cheap ESP32-2432S028 "Cheap Yellow Display" (2.8", 240×320, portrait). Interface in English or Russian.

## What it shows

For every open session:

| | |
|---|---|
| **Status** (frame colour) | working · done · **waiting for you** (blinks, visible across the room) · waiting for subagents |
| **Name** | `/rename` name or AI title, falls back to the project folder |
| **Now** | current action (`✎ Edit auth.ts`) or what it waits for (`⚠ Bash: npm run build`) |
| **Time** | "4 min" of work / "12 min ago" once done |
| **Context** | % of the context window used |

At the bottom — your plan limits (5-hour and weekly) with reset time.
Tap a session for details: subagents and their tasks, model, project folder, `84k / 200k` tokens.

<p align="center">
  <img src="docs/img/screens-en.png" alt="Five screens: session list, session details, settings, compact list in the light theme, hub not connected">
</p>

## Screen guide

Click a topic to expand it.

<details>
<summary><b>Status colours</b></summary>
<br>

| Colour | Status | Meaning |
|---|---|---|
| 🟦 blue | Working | busy with your task |
| 🟨 yellow, **blinking** | Waiting for you | needs you: a permission, a question or a plan to approve (see below) |
| 🟪 purple | Waiting for subagents | Claude finished its part and waits for its background subagents |
| 🟩 green | Done | finished, waiting for your next prompt |
| ⬜ grey | Waiting for a task | the session is open and idle: nothing asked yet, or you stopped Claude (denied a prompt, pressed Esc) |
| 🟥 red | API error | the last request to Claude failed and the session stopped |

"Done" and "Waiting for a task" have dimmer frames, so busy sessions stand out.

"Waiting for you" comes in three kinds:

| Icon | Kind | The line under the name shows |
|---|---|---|
| ⚠ | Asks permission | the command or file, e.g. `Bash: git push origin main` |
| ? | Asked a question | the question |
| 📋 | Waits for plan approval | the plan summary |

</details>

<details>
<summary><b>Main screen, piece by piece</b></summary>
<br>

- **Header**: number of sessions; yellow **⚠ N** — how many wait for you; clock (taken from the PC);
  gear — settings.
- **Session card**:
  - name — from `/rename` or Claude's own title, otherwise the project folder. Always one line: a long name
    scrolls like a ticker (stands 3 s, slides to the end, jumps back);
  - time — how long the current task runs, or how long ago it finished;
  - second line — what it does right now (icon + tool + file or command), or what it waits for;
  - **%** and the thin bar — context window usage. The bar turns yellow at 70 %, red at 90 %,
    and is dashed when unknown (start of a session, right after `/compact`);
  - a third line, with the biggest text (16): the full question or command for a session waiting for you,
    what was done for a finished one, **quiet N min** for a working one that hasn't done anything for a while,
    the first subagent's task, otherwise the project folder and model.
- **Order** — by start time, new sessions at the end. Rows never jump: a waiting session is not moved
  to the top, it blinks where it is.
- **▲ ▼** — appear when sessions don't fit. A blinking yellow **⚠** on an arrow tells you that someone
  waiting for you is on that side.
- **Footer** — plan limits: 5-hour window and week, % used, reset time. "reset" — the window
  has already reset. Grey — no fresh data from the PC.
- Tap a session — details.

</details>

<details>
<summary><b>Layouts</b></summary>
<br>

| Layout | Fits | Shows |
|---|---|---|
| Large | 4 per page | name, time, current action, context % and bar |
| Compact | 7–9 rows (6–7 with large text) | name, status icon, time, a small vertical context bar |
| Grid | 2 × 4 | short name, status, time, context bar |

Pick one in the settings — each board remembers its own.

</details>

<details>
<summary><b>Details screen</b></summary>
<br>

- full name, status and time;
- context in tokens (`84k / 200k`) and %;
- what it does or asks — up to 2 lines;
- subagents: type and task, up to 4, then "+N more";
- project folder, model, how long the session has been open.

Goes back by **Back** or by itself after 30 s without touches (the thin line under the header counts down).

</details>

<details>
<summary><b>Settings</b></summary>
<br>

| Setting | Options |
|---|---|
| Theme | dark / light |
| Language | RU / EN — every text on the screen |
| Text size | 13 / 14 / 16 px for names (14 by default), the rest of the text scales with it |
| Brightness | slider. The light sensor on this board gives no usable readings, so there is no auto mode; the backlight never dims by itself |
| Layout | Large / Compact / Grid |
| Recalibrate touch | tap the tip of the arrow in each corner, a stylus works best |

Everything is stored on the board and survives a reboot. The bottom line shows the firmware version.

</details>

<details>
<summary><b>Messages on the screen</b></summary>
<br>

| Screen | Means | What to do |
|---|---|---|
| A joke + "No agents" | the PC is connected, no Claude Code sessions | start one |
| Hub not connected | no data from the PC for 6 s | turn on the PC, start Claude Code with the plugin, check the USB cable |
| Plugin is newer than firmware | the board needs an update | flash the new firmware (see [Install](#install)) |
| Firmware is newer than plugin | the plugin needs an update | in Claude Code: `/plugin update agent-display` |
| Touch calibration | first start, or "Recalibrate" in settings | tap the tip of the arrow in each corner |

</details>

<details>
<summary><b>Icons</b></summary>
<br>

Status:

| Icon | Means |
|---|---|
| ✓ | done |
| ⚠ | asks permission |
| ? | asked a question |
| 📋 | waits for plan approval |
| 👥 | waits for subagents |
| ✕ | API error |
| • | idle: nothing asked yet, or stopped by you |

Current action:

| Icon | Means |
|---|---|
| ✎ | edits a file (Edit, Write) |
| `>_` | runs a command (Bash, PowerShell) |
| 📄 | reads a file |
| 🔍 | searches (Grep, Glob) |
| 🌐 | web (WebFetch, WebSearch) |
| 👥 | runs a subagent |
| ⋯ | anything else |

</details>

## How it works

```mermaid
flowchart LR
    S1[Claude Code session 1] -- hooks --> H
    S2[Claude Code session 2] -- hooks --> H
    S3[Claude Code session N] -- hooks --> H
    SL[status line wrapper] -- context & limits --> H
    H[hub<br/>background Python] -- "USB serial, JSON Lines<br/>full snapshot every ~1 s" --> B[CYD board]
```

- **Plugin hooks** send events (prompt submitted, tool used, permission asked, stopped, subagents…) to a local hub.
- **The hub** is the only owner of the COM port. It remembers all sessions, notices closed windows,
  and sends the board a full snapshot every second. It starts on its own with the first session and
  exits when there are none left.
- **The board** just draws the snapshot (LVGL). No Wi-Fi, no passwords — it is plugged into your PC anyway.
- The plugin must never slow down or break Claude Code: hooks are short and fail silently.

Format of the data: [docs/protocol.md](docs/protocol.md).

## Install

You need: Windows 10/11 with [Python 3](https://www.python.org/downloads/) and Git for Windows (Claude Code uses
its Git Bash), and a USB cable that carries data (some cables only charge). macOS and Linux should work but
haven't been tested. Nothing else: no PlatformIO, no Arduino IDE.

**1. Plug the board in** by either port, micro-USB or USB-C. Windows installs the USB driver (CH340) by itself.

**2. Install the plugin.** In Claude Code:

```
/plugin marketplace add sethan8r/agent-display
/plugin install agent-display@agent-display
```

**3. Flash the board:** `/agent-display:update-firmware`. Claude finds the board, asks before flashing and writes the
firmware that comes with the plugin; it takes about a minute. If something goes wrong, Claude reads the error and
helps right there in the chat. Reflashing is always safe.

**4. Calibrate the touch screen.** On the first start the board shows arrows: tap the tip of the arrow in each
corner. New Claude Code sessions show up on the board right away.

**5. Connect the status line** (once): `/agent-display:setup`. It puts a small wrapper in front of your status line,
so the board also gets the context and plan limits. Your status line stays exactly as it is;
`/agent-display:setup remove` undoes it.

Building the firmware yourself instead: `cd firmware`, `pio run -e main -t upload` with
[PlatformIO](https://platformio.org/) (close Claude Code first: its hub holds the board's port).

## Update

**Plugin.** In a terminal:

```
claude plugin marketplace update agent-display
claude plugin update agent-display@agent-display
```

The new version loads in the next Claude Code session (or right away after `/reload-plugins`).

**Firmware.** When the board says *"Plugin is newer than firmware"* (or shows an update notice), run
`/agent-display:update-firmware` again. Only the app is rewritten: settings and touch calibration stay.

## Uninstall

```
/agent-display:setup remove
/plugin uninstall agent-display@agent-display
```

The first command puts your own status line back; do it before uninstalling.

## The stand

A 3D-printed desk stand, so the board sits like a real device instead of lying on the table. Everything is in
[`enclosure/`](enclosure/): print files, drawings and an assembly guide.

<p align="center">
  <img src="enclosure/assembly/img_en/00_cover.png" width="640" alt="The assembled stand: a tilting frame with the board in it, tilt buttons on the sides">
</p>

- **Tilts from 90° to 45°** in 9° steps (90 / 81 / 72 / 63 / 54 / 45°). Press the two buttons on the sides, tilt the
  screen, let go: it locks. A toothed clutch holds it, no friction and no screws.
- **The board lives in a swappable module.** The board is screwed into its own small tray with a cover, and the
  module is held in the stand by magnets. To change the display, the colour or the look, you pull the module out
  (take the back panel off, pull it back) and push another one in. The stand stays as it is.
- **Closed and tidy.** The USB-C cable goes into the board from below, through the tilt axis, and leaves at the back.
- **Weighted and non-slip**: weights inside the base, rubber feet.
- Printed in PETG on an ordinary printer; each part can be a different colour.

<p align="center">
  <img src="enclosure/assembly/img_en/view_back.png" width="420" alt="Back view: the back panel on magnets and the cable exit">
  <img src="enclosure/assembly/img_en/04_how_clutch_works.png" width="420" alt="The tilt lock: a toothed button in a toothed cheek">
</p>

**What to buy** (besides the plastic):

| What | How many |
|---|---|
| Neodymium magnets Ø5 × 2 mm | **28** (22 in the stand, 6 in the module tray) |
| Stainless steel rod Ø2 mm (AISI 304) | ~125 mm: 10 pins of 12 mm |
| Compression spring, wire 0.4, Ø5, 30 mm long | 2 |
| Rubber cylinder damper 10 × 3.5 mm | 4 |
| Adhesive-backed weight 19.35 × 9.61 × 4.8 mm, 5 g | 6 |
| Cyanoacrylate glue, a Ø2 mm drill bit, the USB-C cable that came with the board | 1 each |

No bearings are needed: the tilt lock is printed plastic teeth plus the steel pins.

Step-by-step assembly, print settings and a troubleshooting table are in
[`enclosure/assembly/ASSEMBLY.md`](enclosure/assembly/ASSEMBLY.md) (Russian) and in the picture booklet
[`agent-display-stand_assembly_guide.pdf`](enclosure/assembly/agent-display-stand_assembly_guide.pdf).
The text is in Russian; the same pictures with English labels are in
[`enclosure/assembly/img_en/`](enclosure/assembly/img_en/). More in [`enclosure/README.md`](enclosure/README.md).

## Hardware

- ESP32-2432S028 "Cheap Yellow Display", two-port version (micro-USB + USB-C).
  Either port works; if the board doesn't show up, try another cable.
- Resistive touch — a stylus or fingernail works best.
- Stand: see [The stand](#the-stand).

## Repository layout

```
.claude-plugin/marketplace.json   marketplace entry for /plugin marketplace add
plugin/                           the Claude Code plugin: hooks, hub, status line wrapper, ready firmware
firmware/                         board firmware (PlatformIO + Arduino + LVGL 9 + LovyanGFX)
design/                           interactive mockup of the screens — open index.html in a browser
docs/protocol.md                  JSON format hub → board
enclosure/                        3D-printable stand: models, drawings, assembly guide
```

## License

[MIT](LICENSE). The plugin bundles [pyserial](https://github.com/pyserial/pyserial) (BSD),
[esptool](https://github.com/espressif/esptool) (GPL-2.0, run as a separate program) and intelhex (BSD), each with
its license in `plugin/vendor/`.
