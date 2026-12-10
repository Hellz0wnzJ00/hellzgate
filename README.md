# HellzGate

> **C5 FullGate v0.8.4 Beta is live.** [Read the wired firmware update and bench results](#wired-firmware-beta) or [open the web flasher](https://hellzgate.com/flash.html).

![MCU](https://img.shields.io/badge/MCU-ESP32--C5-ff2233)
![Firmware](https://img.shields.io/badge/Firmware-C%20%2F%20ESP--IDF-00599C)
![App](https://img.shields.io/badge/App-Flutter%20%2F%20Dart-02569B)
![Radio](https://img.shields.io/badge/Radio-Wi--Fi%20%2B%20BLE-7A3FF2)
![Status](https://img.shields.io/badge/FullGate-hardware%20validation%20underway-orange)
![ESP-NOW beta license](https://img.shields.io/badge/ESP--NOW_beta-MIT-green)

**An independent, multi-node wireless research platform built around ESP32-C5 hardware.**

HellzGate is operated by **HellzGate LLC**, a Massachusetts limited liability company formed on December 4, 2026.

HellzGate is the platform. **C5 FullGate** is the first planned public product, with **C5 MiniGate** planned as a later direction.

🌐 **[hellzgate.com](https://hellzgate.com)** · 💬 **[Discord](https://discord.gg/hellzgate)** · ✉️ **[HellzGateHQ@gmail.com](mailto:HellzGateHQ@gmail.com)**

---

<a id="wired-firmware-beta"></a>
## December 6, 2026 · C5 FullGate wired firmware v0.8.4 Beta

**Update All Nodes** is now in the Master’s local dashboard. Install v0.8.4 on M1 and each wired node once over USB. For subsequent compatible releases, flash M1, stop the survey and choose **Update All Nodes**. M1 carries the node image and sends it over I²C, so the phone can stay on the board’s hotspot without internet. The [web flasher](https://hellzgate.com/flash.html) carries the latest version and one rollback.

| Change | What it does |
| --- | --- |
| Channel assignments | M1 splits Wi-Fi channels among online wired nodes. Each sweeps its assignment from its own offset. The schedule adds extra visits to channels 1, 6, 11, 44 and 157. |
| Hidden access points | The survey can record an AP by BSSID even when it advertises an empty network name. |
| Survey modes | Choose **Wi-Fi Only** or **Mixed (Wi-Fi + BLE)** for the array in the WebUI. The current hosted Master enables the dashboard hotspot at boot. |

**Bench results**

- The updater detected all nine wired nodes. N1 and N2 updated over I²C. The dashboard identified the seven older nodes as needing USB.
- In a fresh run with no GPS fix, Stop closed the CSV with 7,813 rows saved. The log recorded 11 incoming records dropped during the transition. Start created a new session.
- After a power cycle, we stopped a resumed run while GPS was searching. The dashboard reached **Stopped**, then **Recording** when we pressed Start. More field logs will help us tune the scan schedule.

**Touchscreen setup:** [Connect a CYD to your FullGate](docs/cyd/README.md) for the Control Panel 0.2 bench build, hotspot pairing and first survey.

**Beta credits** — Thanks to **OnlyFin**, **Frostbyte**, **Kal at Valley Tech**, and **BigJake** for testing, sharing logs and helping dial in the wired beta.

## November 30, 2026 · C5 prototype enclosure v0.1.2

The latest enclosure release has 40 mm Wi-Fi antenna spacing on each side, a wider OLED window, and open magnet pockets. Print the magnetic base and lid completely, then check polarity and glue the magnets in place. Its ZIP includes editable STEP files for the magnetic and screw-lid cases, print notes, and the CERN-OHL-P-2.0 license. This revision has passed CAD checks; physical fit testing is still pending. The earlier v0.1.0 Bambu print projects use older geometry.

- [Download the latest enclosure files and read the print notes](https://github.com/Hellz0wnzJ00/hellzgate/releases/tag/enclosure-v0.1.2)
- [Watch the prototype demo](https://hellzgate.com/#enclosure)

### C5 prototype gallery

AI-styled images of the open enclosure, the powered board, and the assembled prototype.

<p align="center">
  <a href="media/enclosure/hellzgate-c5-promo-open-case.jpg"><img src="media/enclosure/hellzgate-c5-promo-open-case.jpg" width="230" alt="Open C5 enclosure showing the PCB and OLED lid"></a>
  <a href="media/enclosure/hellzgate-c5-promo-powered-board.jpg"><img src="media/enclosure/hellzgate-c5-promo-powered-board.jpg" width="230" alt="Powered C5 board with ten XIAO modules"></a>
  <a href="media/enclosure/hellzgate-c5-promo-assembled.jpg"><img src="media/enclosure/hellzgate-c5-promo-assembled.jpg" width="230" alt="Assembled C5 prototype with its antennas and OLED"></a>
</p>

### Enclosure CAD views

The embedded-magnet version shown with the lid beside the base. Select a view to see it at full size.

<table align="center">
  <tr>
    <th>Front three-quarter</th>
    <th>Rear three-quarter</th>
    <th>Top-down</th>
  </tr>
  <tr>
    <td><a href="media/enclosure/hellzgate-c5-cad-front.png"><img src="media/enclosure/hellzgate-c5-cad-front.png" width="300" alt="Open C5 enclosure showing the front ports, intake holes, and OLED lid beside the base"></a></td>
    <td><a href="media/enclosure/hellzgate-c5-cad-rear.png"><img src="media/enclosure/hellzgate-c5-cad-rear.png" width="300" alt="Open C5 enclosure showing the rear fan grille, brass bulkheads, and underside of the OLED lid"></a></td>
    <td><a href="media/enclosure/hellzgate-c5-cad-top.png"><img src="media/enclosure/hellzgate-c5-cad-top.png" width="300" alt="Top-down CAD view of the populated C5 board, fan, and detached magnetic lid"></a></td>
  </tr>
</table>


---

<a id="c5-beta-update"></a>

## November 20, 2026 · First C5 boards and initial bench QA

![HellzGate C5 board powered on at the bench with one master and nine scanner modules](hellzgate-c5-live-board.jpg)

The first five C5 FullGate boards have arrived. We tested board 001 with one master, nine scanner modules, a GPS antenna, display, fan and microSD card. All nine nodes reported up, GPS acquired a fix, the web controls started and stopped a run, and we recovered its CSV from the card. A five-minute standalone recording run on USB-C PD power stayed responsive.

We have invited **@fin000**, **@valleytechsolutions**, **@frostbyte9987** and **@mtbjake44** to the next four beta spots. Board 001 stays with us. Their field feedback will guide the next firmware and app changes.

This is an initial hardware and workflow checkpoint. Longer field sessions, run controls, portable runtime and companion-app integration are still under development. Public sales are not open.

---

## HellzGate ESP-NOW Cluster Firmware — Open-Source Beta

**Released October 2, 2026 · Master + scanner/node firmware for ESP32-C5.**

The **HellzGate Project by Hellz (Sean Clossey)** has released its ESP-NOW Cluster Firmware beta under MIT. Explore the code, fork it, adapt it to your hardware and share what you learn.

- [Source, build instructions and known limitations](https://github.com/Hellz0wnzJ00/hellzgate-espnow-cluster)
- [v0.1.0-beta.1 source download and release notes](https://github.com/Hellz0wnzJ00/hellzgate-espnow-cluster/releases/tag/v0.1.0-beta.1)

The source includes ESP32-C5 master and scanner configurations for passive Wi-Fi/BLE observation. The ESP-NOW transport does not require the FullGate PCB; review the adaptation instructions for XIAO ESP32-C5 boards and custom hardware.

**Experimental, not final:** the supplied builds are configured for up to 20 scanners. Earlier firmware demonstrated 20-scanner operation; this beta's 20-scanner field validation remains pending. Limited master/one-scanner bench testing predates the final source changes, which were rebuilt but not reflashed. This release is separate from production firmware and app integration.

> Some people spoon, we fork. Have fun and be safe! - Hellz

For education, research and authorized testing. Provided as-is under MIT. Please credit the HellzGate Project by Hellz (Sean Clossey) and link back when you build on it. The MIT license applies to the separate ESP-NOW repository; it does not relicense this website or private project material.

## Start here: enable or disable the setup hotspot

**No HellzGate SSID in your Wi-Fi list? The hotspot is off after startup in the currently tested builds.**

1. Let the master finish booting.
2. Hold **M1's BOOT button for about one second, then release** to enable the hotspot.
3. Join Wi-Fi **`hellzgate`**, using default password **`hellzgate`**.
4. Open **`http://192.168.4.1`** in your browser. This is a local network; an internet connection is not expected.
5. To disable the hotspot, repeat the same BOOT hold and release while M1 is running.

Use the master's button, not a scanner's. **Do not press RESET or hold BOOT during power-up for this action**: BOOT at reset is used for flashing. Each hold toggles the state once; repeated holds can turn the hotspot back off. Refresh your Wi-Fi list after toggling and stay connected if your phone reports no internet.

Turning the hotspot off disconnects the dashboard while scanning and SD logging continue. It does not turn off ESP-NOW or make the device radio-silent. A restart returns the hotspot to off in the tested builds. To stop a logging session, use **Stop** on the dashboard; disabling the hotspot is not a stop command.

This behavior applies to the tested FullGate master configurations for both ESP-NOW and wired I²C.

## Field logging results — September 29, 2026

One master and nine scanners completed field logging with both wired I²C and ESP-NOW configurations. Saved CSVs were retrieved and checked after each run.

| Transport | Date | Run | Recorded observation span | Saved observations |
|---|---|---|---|---:|
| Wired I²C | September 24 | 1 | 38m05s | 174,166 |
| Wired I²C | September 24 | 2 | 19m38s | 47,446 |
| ESP-NOW | September 29 | 1 | 23m09s | 105,564 |
| ESP-NOW | September 29 | 2, different route | 26m30s | 96,416 |

**221,612 I²C observations and 201,980 ESP-NOW observations: 423,592 saved observations total.** These are observation records, not unique devices. Durations are the first-to-last record spans, not battery endurance measurements. The runs used different firmware builds and routes; these totals are not a transport performance comparison.

All four files have the expected 14-column structure, populated parseable timestamps, and complete final newlines. Each contains BLE plus 2.4 GHz and 5 GHz Wi-Fi observations. The first September 29 ESP-NOW file's 105,564 rows exactly match the stopped-session display; an independent Stop-count comparison was not available for the second run.

Startup rows with zero coordinates remain in the original files: 2,069 and 339 in the I²C runs, and 1,043 and 503 in the ESP-NOW runs. Later records contain nonzero coordinates. Startup placeholders are not valid locations. Raw captures, addresses and route coordinates are not published here.

The September 29 ESP-NOW bench run also saved **34,780 observations over 17m04s**, with the CSV count matching the logged close. A controlled scanner reset showed recovery from nine nodes to eight and back to nine while the other scanners continued delivering records. The phone dashboard operated alongside scanning and logging.

These results verify field collection and the saved files in the observed conditions. CSVs alone do not prove zero radio loss or uninterrupted node uptime. Current-firmware **20-scanner ESP-NOW validation remains pending**, as do targeted startup, buffered-write/overflow and SD-save recovery checks before firmware freeze. New production hardware requires separate qualification.

## Earlier nine-scanner bench validation — September 13, 2026

Separate ten-minute runs used one master and nine scanners. Both maintained a GNSS fix and collected BLE and 2.4/5 GHz Wi-Fi observations.

| Measurement | ESP-NOW | Wired I²C |
|---|---|---|
| Scanners online throughout | 9 | 9 |
| Additional SD rows reported during soak | 22,645 | 20,550 |
| SD write errors | 0 | 0 |
| Transport observations | Zero reported lost frames, overflows or restarts; one duplicate frame discarded | 105,867 additional polls; zero read errors or wrong IDs; initial overflow counts unchanged |
| Retrieved SD file | 47,273 records | 29,102 records |
| Upload test accepted | 47,273 records | 29,039 records after filtering 63 placeholder timestamps |

Both saved files contained metadata and column headers; all rows had 14 columns. File totals include recording outside the timed windows. The ESP-NOW file included startup placeholder dates and zero coordinates; the I²C file had 63 placeholder dates and no zero coordinates. Originals were preserved. Filtering happened in a separate upload copy, not in firmware. Acceptance is confirmed for the tested service only.

These earlier bench results are retained as history. Subsequent field results are above; neither establishes production readiness or maximum throughput. Battery endurance and charging validation remain separate checks.

## From working prototypes to FullGate

HellzGate was developed through two working engineering platforms. V1 and V2 were used to prove the multi-node concept and uncover practical lessons in power, communication, integration, firmware, and mechanical design. They are retired field-test prototypes and are not products for sale.

![HellzGate V1 and V2 field-tested prototypes](prototype-v1-v2-field-tested.png)

The lessons from those boards informed C5 FullGate, the first planned public HellzGate product.

## C5 FullGate

**FullGate · [Board 001 powered on the bench](hellzgate-c5-live-board.jpg).** [Earlier development photo](fullgate-development.jpg) · [CAD render](fullgate-core-board-cad.jpg) · [Stylized presentation](fullgate-display.png).

- Ten removable XIAO ESP32-C5 modules: one master and nine scanner nodes
- Primary I²C production backbone for nine physical scanner slots
- Secondary ESP-NOW wireless communication path
- One master plus 20 scanners demonstrated in an antenna-equipped, ten-minute ESP-NOW bench test; broader load and field validation remain
- Current Phase 1 firmware baseline focused on passive 2.4/5 GHz Wi-Fi and BLE observation
- Onboard GNSS support and local microSD logging
- USB-C PD input for a compatible adapter or portable power bank
- Power consumption, portable runtime, and complete production-board behavior still to be measured
- Optional OLED display and cooling support
- Standalone transport, GNSS and SD bench tests completed; remaining subsystem validation continues; the production app interface and app integration remain separate work

The planned sale item is the **HellzGate C5 FullGate Core Board**, not a complete ready-to-use system. XIAO modules, antennas, display, fan, USB-C PD power source, and enclosure are separate. Modules are removable but are not designed for powered hot swapping.

## Historical ESP-NOW scalability checkpoint

An earlier adapter-corrected, antenna-equipped test kept **all 20 scanners UP throughout an approximately ten-minute timed window**, with one additional master coordinating them.

- **23,580 additional observation records** across **13,782 frames**.
- **Approximately 39 observation records per second across all 20 scanners combined**, averaged over the timed window—not per scanner, unique devices, or a maximum-throughput rating.
- **No new reported lost frames, overflow, dropouts, or restarts** during the timed window.
- **One new duplicate indication**.
- **Zero bad-CRC, bad-field, or table-full errors**.
- Different antenna types and unequal observation loads were used.

These are timed-window results, not cumulative startup counters or unique-device counts. The result demonstrates this bench setup—not maximum RF capacity, a universal node limit, or complete field validation.

**This historical result does not validate the current firmware at 20 scanners; that test remains pending.**

**FullGate remains one master plus nine physical scanner slots.** Tests above nine scanners are ESP-NOW scalability research, not extra slots on a FullGate board.

## Firmware

The embedded firmware is written in **C using Espressif ESP-IDF**, with a **FreeRTOS task-based architecture**.

Phase 1 has run on real ESP32-C5 hardware with a master and multiple scanner nodes exchanging live observation records through ESP-NOW. Hardware testing has been used to identify, correct, and retest timing and queue-management behavior.

FullGate has completed nine-scanner bench and field logging on both I²C and ESP-NOW, with saved CSVs checked. OLED display operation and refresh have been observed; startup reliability, buffered-write/overflow handling and SD-save recovery remain under review. Firmware freeze and companion-app integration remain ahead.

ESP-NOW and OTA are different features: ESP-NOW carries wireless data between nodes, while OTA refers specifically to updating firmware over the air.

The experimental ESP-NOW source is published under MIT in the separate [hellzgate-espnow-cluster repository](https://github.com/Hellz0wnzJ00/hellzgate-espnow-cluster). Production firmware and private project material are not published in this website repository.

## Companion app

The companion-app foundation uses **Flutter and Dart** for Android and iOS. The dashboard, session-storage and export foundation exists; real-device integration remains unfinished. The production API and app integration are still ahead.

FullGate is being designed to operate as a standalone platform; the app is an additional management and workflow layer rather than a requirement for basic device operation.

## Public technology stack

| Layer | Technology |
|---|---|
| Target hardware | ESP32-C5 · XIAO ESP32-C5 |
| Firmware | C · Espressif ESP-IDF · FreeRTOS |
| Communication | I²C · ESP-NOW |
| Data | Integrity-checked records · WiGLE-compatible CSV |
| App foundation | Flutter · Dart · Android · iOS |
| Website | HTML · CSS · JavaScript |
| Prototype and diagnostics | Arduino · ESP-IDF · esptool-compatible workflows |

## Public code examples

The [`examples/`](examples/) directory contains small, standalone Arduino, ESP-IDF/C, and Dart references that demonstrate the project toolchains without exposing production firmware, private protocols, or companion-app internals. Arduino was used during early prototype work; the current production firmware direction uses C with ESP-IDF.

## Current status — November 20, 2026

| Area | Status |
|---|---|
| V1 field prototype | Retired after development testing |
| V2 field prototype | Retired after development testing |
| FullGate schematic | Complete |
| FullGate layout, routing, and manufacturing preparation | First five C5 boards received; board 001 passed initial bench checks |
| FullGate validation hardware | Nine-scanner bench and field logging completed on earlier setups; new board passed an initial five-minute standalone run |
| Phase 1 firmware | Completed and tested on real ESP32-C5 hardware |
| I²C communication | Nine-scanner bench and field logging complete; 221,612 field observations saved |
| ESP-NOW scaling | Historical 20-scanner bench result retained; current-firmware 20-scanner validation pending |
| Standalone Base firmware | Earlier field CSVs verified; new-board SD CSV recovered; targeted startup, run-control, overflow and save-recovery checks remain before freeze |
| Companion app | Foundation exists; device integration and release preparation pending |
| MiniGate | Future product direction |

## Start-to-finish roadmap

- [x] Build and field-test the V1 and V2 engineering prototypes; retire both as development hardware.
- [x] Complete FullGate design, routing, design checks, and manufacturing preparation.
- [x] Confirm production placement and order five validation boards.
- [x] Test the Wi-Fi/BLE firmware foundation, record integrity, counting, and deduplication on real hardware.
- [x] Bench-test native I²C with live observation records.
- [x] Demonstrate one master plus 20 reporting ESP-NOW scanners in the documented bench window.
- [ ] Verify the complete standalone firmware: GNSS, microSD sessions, WiGLE 1.6 CSV, web status, JSON, OLED, and fan.
- [x] Bring up the physical FullGate test array with one master and nine scanners.
- [x] Receive the first five C5 boards and pass initial bench QA on board 001.
- [ ] Extend full-array testing with longer sessions and repeatable setup checks.
- [x] Complete separate nine-scanner ESP-NOW and I²C ten-minute soaks, retrieve SD files and test uploads.
- [ ] Measure USB-C PD power-bank consumption and field runtime.
- [x] Complete nine-scanner field logging with wired I²C and ESP-NOW; inspect all four saved CSVs.
- [ ] Validate 20 ESP-NOW scanners on the current firmware and complete targeted reliability retests.
- [ ] Build and test the enclosure for fit, access, cooling, and field use.
- [ ] Finalize the production app interface and complete device integration against the verified baseline.
- [ ] Complete documentation, repeatable board checks, beta testing, and applicable compliance work before release.

Successful bench and field runs do not replace production-board qualification or targeted reliability checks. Release timing will follow verified readiness.

## Future exploration

- **Multigating:** independently powered FullGates managing their own scanners and forwarding aggregated data wirelessly to a central collector. Exploratory, not implemented.
- **MiniGate:** a smaller platform after FullGate is established; specifications and timing are not finalized.

## Responsible use

HellzGate is intended for education, research, and authorized security testing. Use it only with systems, devices, and environments you own or have explicit permission to test. Illegal or unauthorized activity is prohibited.

## Repository boundary

This repository is the public home of the project website and public development history. It does not publish proprietary firmware, schematics, PCB source, Gerbers, manufacturing files, component-level design details, credentials, private logs, or confidential project records.

---

**A project by Hellz.**

© 2026 HellzGate LLC. All rights reserved.


