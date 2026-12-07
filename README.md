# SPIKE Keyboard Controller + Block Studio

Drive a **LEGO SPIKE Prime** robot from your keyboard, or code it with blocks — without the LEGO app.

Two apps, one hub, no LEGO SDK on the computer. The desktop app and the web pages both talk to the hub over Bluetooth Low Energy, using the LEGO-published SPIKE Prime protocol (COBS framing, CRC, file upload, motor bridge) implemented from scratch here.

## The two apps

| App | What it does | Where it runs |
| --- | --- | --- |
| **Keyboard Controller** | Drive the robot with WASD, with a live log, motor check, speed, 2WD / 4WD and per-motor reverse | Web, and as a Mac desktop app |
| **Block Studio** | Drag-and-drop Blockly coding for the hub — motors, movement, lights, sounds, sensors, loops, logic, variables, plus a keyboard-drive block the LEGO app doesn't have. Save / open `.llsp3` programs and run them live on the hub | Web only |

## Try it in your browser — no install

Web Bluetooth, no download. Chrome / Edge on any OS, and Safari 17+.

- **Landing page:** https://dinoll288.github.io/spike-keyboard-controller-app/
- **Keyboard Controller:** https://dinoll288.github.io/spike-keyboard-controller-app/keyboard.html
- **Block Studio:** https://dinoll288.github.io/spike-keyboard-controller-app/block-studio.html

Click **SCAN**, pick your hub, then drive or run your blocks. The web pages only update while the page is open — if the tab closes, the connection stops.

## Get the Mac desktop app

The desktop app is the Keyboard Controller only. Block Studio is web-only.

On any Mac, open Terminal and paste this one line:

```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/DinoLL288/spike-keyboard-controller-app/main/release/python/install.sh)"
```

It installs to `~/Documents/SPIKE_Apps`. Double-click `SPIKE Keyboard Controller.command` to launch it.

Why one line, and why no macOS warning: browser downloads get a quarantine flag, so macOS 26 blocks even `.command` files. `curl` never stamps files, so nothing is ever checked. First run does a ~1 minute setup (needs internet once); after that it runs offline.

Or clone the repo and run it from source — see [Run from source](#run-from-source) below.

## How driving works

- Press **SCAN**, select your hub, press **CONNECT**, check the **MOTOR CHECK** line — it shows which ports actually have motors attached, so you know they're plugged in before you drive.
- The app uploads a small MicroPython **motor bridge** program into program slot 0. The bridge listens on the hub's module tunnel and runs `motor.run(port, velocity)` for each drive command.
- Your keyboard turns into tank drive: forward, reverse, left / right turn, and diagonal combinations.

### Controls

| Key | Does |
| --- | --- |
| **W** | Forward |
| **S** | Reverse |
| **A / D** | Turn left / right |
| **Space** | Handbrake — toggles stop / release |
| **↑ / ↓** | Speed up / down, in 10% steps |
| **Q** | Quit (desktop app) |

The on-screen WASD pad always works too. Physical keyboard input works while the app window is focused; enabling macOS Input Monitoring also allows it in the background.

### Drive setup

- **Speed:** 0–100%, default 50%. Change it with the slider or ↑ / ↓.
- **2WD / 4WD:** default 2WD, motors on ports **C** (left) and **D** (right). 4WD adds the rear motors on ports **B** and an optional second rear port.
- **Reverse per motor:** flip any motor's direction from the GUI if it's mounted the other way round.
- **Turn strength:** a slider on the web page sets how sharp corners are.
- **Stats:** the web page tracks this session and all-time totals — drive time, motor rotation, handbrake pulls. The desktop app has a stats page too.

## Run from source (Mac desktop app)

Requirements: macOS 12+, a LEGO SPIKE Prime (or Robot Inventor) hub with motors on the configured ports, Python 3.9+.

```bash
python3 -m venv .venv
./.venv/bin/pip install -r requirements.txt
./.venv/bin/python main.py
```

Press **SCAN**, select your hub, press **CONNECT**, check **MOTOR CHECK**, then drive.

On first use macOS asks twice, once each: **Input Monitoring** (so WASD reaches the app) and **Bluetooth** (so it can find the hub). Both are normal, one-time permissions.

## Key files

| File / folder | Purpose |
| --- | --- |
| `main.py` | Entry point — tkinter GUI + asyncio loop, so Bluetooth never freezes the UI |
| `gui.py` | Dark-themed desktop UI, live log, on-screen pad, drive / motor / stats pages |
| `lego_hub.py` | BLE protocol: COBS framing, SPIKE Prime file upload, tunnel commands |
| `keyboard_controller.py` | Keyboard listener (W/A/S/D, Space, Q) → drive commands |
| `config.py` | All tunables, drive ports, BLE UUIDs, and the on-hub motor bridge script |
| `webapp/` | The browser site: `index.html`, `keyboard.html`, `block-studio.html`, `js/`, `css/`, `sounds/` |
| `webapp/js/hub/spike-hub.js` | Web Bluetooth hub connection, shared by both web apps |
| `webapp/js/pages/keyboard.js` | Web Keyboard Controller page |
| `webapp/js/pages/studio.js` + `webapp/js/engine/` | Block Studio page and its program runner |
| `webapp/vendor/blockly/` | Bundled Blockly (Apache 2.0, Google) + SPIKE block definitions |
| `block_studio/` | Desktop Block Studio preview / demo files |
| `diagnose_hub.py` | Ad-hoc GATT inspection of a hub |
| `build_deck.py` | Builds the class presentation (`SPIKE_Block_Studio_Presentation.pptx`, saved next to the script) |
| `pptx_body_lean.py` | Shorter deck body, used as a fragment inside the deck builder |
| `setup.py` | py2app config for a distributable macOS `.app` |
| `build_release.sh` | Builds the `.app` bundle + release ZIP (requires py2app) |
| `build_python_edition.sh` | Builds the zero-warning Python-edition ZIP — the recommended shareable build |
| `build_edition/release.sh` | Publishes a Python-edition ZIP as a GitHub release |
| `release/python/install.sh` | One-line installer fetched by the Terminal command above |

## Building for sharing

The recommended distributable is the **Python edition** — plain source + launcher, so macOS never runs Gatekeeper on it:

```bash
./build_python_edition.sh        # -> dist/Python-Edition.zip
```

To also build the classic double-click `.app` bundle (shows the macOS "cannot verify" prompt on newest macOS unless notarized):

```bash
./.venv/bin/pip install py2app
./.venv/bin/python setup.py py2app   # SPIKE Keyboard Controller.app
./build_release.sh                   # + Install.command ZIP
```

## Protocol notes

- Hub: SPIKE Prime family, GATT service `0000fd02-...`, RX `...fd02-0001` (write-without-response), TX `...fd02-0002` (notify).
- Framing: COBS + `XOR 0x03` + delimiter `0x02` (`pack_prime_message`).
- Upload flow follows the official `spike-prime-docs` examples: InfoRequest → ClearSlot → StartFileUpload → TransferChunk (4-byte-padded CRC32) → ProgramFlow.
- Drive commands are sent as tunnel messages (`0x32`) with a compact ASCII payload, e.g. `2C+050D+050`.
- Hub↔app tunnel replies (`0x33`) carry `rdy` acks and `attach:` motor reports.

## Troubleshooting

- **Hub not found:** hub is on, close by, and not already connected to the LEGO app or another device. Press SCAN again.
- **MOTOR CHECK says none detected:** motors aren't plugged into the ports the app expects (default C / D) — check the ports, or change them in the drive setup.
- **Keys do nothing:** click the app window first. For background keys on the desktop app, allow Input Monitoring in System Settings → Privacy & Security.
- **Web page won't connect:** use Chrome / Edge, or Safari 17+. Web Bluetooth isn't in Firefox.
- **Block Studio error:** use the in-page **Report error** button — it opens a pre-filled GitHub issue with the error and log. You can also download the log with **Save log**.
- **Something else broke:** [open an issue](https://github.com/DinoLL288/spike-keyboard-controller-app/issues) or use the [feedback form](https://forms.gle/WJnGVSevHWTZQEFW8).

## License

This repository has **different licenses for different parts** — don't assume one license covers everything.

- **Keyboard Controller** (the desktop app and its original code): proprietary, source-available. You may download and use it **unmodified** for personal, non-commercial purposes. You may **not** modify it, create derivative works, or redistribute it, and commercial use is not permitted. See [LICENSE.keyboard-controller](LICENSE.keyboard-controller).
- **Block Studio**: MIT. See [LICENSE.block-studio](LICENSE.block-studio).
- **Third-party code and assets** (Blockly, LEGO/SPIKE assets, sounds): under their original licenses. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) and [LICENSE](LICENSE) for the split.
