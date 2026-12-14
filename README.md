# Betaflight presets

Small, focused presets for settings reused across a personal fleet. Each preset changes one part of the setup, so OSD preferences, rates, throttle response and switch assignments can be applied separately.

These are **experimental personal presets for Betaflight 4.5**. Most values come from saved 4.5.5 fleet configurations. The analog whoop layout and compact statistics are proposed training settings. The validation record below distinguishes offline checks from saved aircraft readbacks.

## Add the source

In Betaflight, open **Presets → Preset Sources** and add:

| Field | Value |
| --- | --- |
| Name | guitrspaz presets |
| URL | `https://github.com/guitrspaz/betaflight-presets` |
| Branch | `main` |

Enable the source and search for `guitrspaz`. Include **EXPERIMENTAL** in the status filter if needed. Keep the official source enabled for other presets.

## Presets

| Preset | Changes and options |
| --- | --- |
| [HD fleet OSD layout](presets/4.5/osd/hd-fleet-layout.txt) | Imperial units and the saved HD layout, including the GPS PDOP estimate beside satellite count. Selects OSD profile 1 and replaces element positions and visibility across all three OSD profiles. Optional Legacy F6 display variant and exclusive control-link display choices: keep layout, hide DJI transmitter power, or replace ELRS transmitter power with live RSSI dBm. Requires an already working 53 × 20 HD MSP DisplayPort setup. |
| [Analog whoop training OSD](presets/4.5/osd/analog-whoop-training.txt) | For a working analog ELRS setup on profile 1. Places the flight mode, craft name, control-link readings, timers, disarmed status, warnings and aircraft voltage within the NTSC safe area. Optional Mode 2 stick overlays. |
| [Common OSD timers](presets/4.5/osd/common-osd-timers.txt) | Timer 1: power-on time with a 10-minute visual alarm. Timer 2: total armed time since power-on, accumulating across rearming, with no timer alarm. Both use minutes:seconds. Positions and visibility remain unchanged. |
| [Post-flight statistics](presets/4.5/osd/post-flight-statistics.txt) | Mutually exclusive choices: saved base (F5/F6/FlyLens85, default), saved Pavo20 (also matches Pavo20-Pro), Pavo with added minimum RSSI dBm, saved Helion, or four analog training statistics. Each enables average cell voltage. Helion preserves its minimum link quality, RSSI dBm, signal-to-noise and Blackbox fields. |
| [GPS — enable Galileo](presets/4.5/gps/enable-galileo.txt) | Enables only the Galileo setting. Requires an already working, Galileo-capable UBLOX GPS with Auto Config enabled. |
| [Actual fleet rates](presets/4.5/rates/actual-fleet-rates.txt) | Roll/pitch/yaw center sensitivity 190/190/200 degrees/second, maximum rates 720/720/630 degrees/second and expo 0.54/0.54/0.56. Existing rate caps still apply. |
| [Throttle curve](presets/4.5/other/throttle-mid-expo.txt) | Midpoint 0.50 and expo 0.35. |
| [Steady Acro Rates](presets/4.5/rates/steady-acro-rates.txt) | Actual rates with softer roll and pitch through mid-stick and a 720°/s maximum. Defaults to rate profile 4. |
| [Steady Throttle](presets/4.5/other/steady-throttle.txt) | Midpoint 0.40 and expo 0.55. Defaults to rate profile 4. |
| [Pavo / Helion switches](presets/4.5/modes/pavo-aux1-arm.txt) | Choose Helion-10, Pavo20 or Pavo20-Pro to restore its saved mode table. AUX1 arm, AUX2 Angle, AUX3 prearm/turtle, AUX5 beeper; includes existing Rescue and USER1 assignments where present. Default leaves modes unchanged. |
| [DJI switches](presets/4.5/modes/dji-aux4-arm.txt) | Choose Evoque F5, Evoque F6 or FlyLens85 to restore its saved mode table. AUX4 arm, AUX1 Angle, AUX2 prearm/turtle, AUX5 beeper; includes existing Rescue and USER1 assignments where present. Default leaves modes unchanged. |

Legacy F6 display variant preserves an older F6 arrangement. The latest saved F6 configuration from 2026-11-13 matches the common base layout instead. Leave the legacy option unchecked to reproduce that current layout; select it only when the older arrangement is wanted. This naming correction changes no configuration values.

The HD layout preset offers an exclusive Control-link display group. Keep layout control-link display is selected by default and adds no overrides. DJI control - hide transmitter power is intended for F5, F6 and FlyLens85 using DJI/SBUS control; it hides only the control-transmitter power field relative to the chosen layout. ELRS - RSSI dBm instead of transmitter power is intended for Helion-10, Pavo20 and Pavo20-Pro; it hides transmitter power and displays received control-signal strength in the same slot. The ELRS and DJI overrides cannot be selected together in the app. Each preserves link quality, the separate DJI video-link indicator, warning thresholds and all other fields in the chosen base or legacy F6 layout. The seven-cell RSSI dBm readout, including a diversity suffix, fits before the unchanged link-quality field. Applying the preset still applies its full layout scope; these choices are not standalone patches. Aircraft application and goggles verification remain pending.

The Galileo preset changes only `gps_ublox_use_galileo = ON`. It does not set up GPS wiring, ports, baud rate, feature enablement or Rescue. After saving and restarting both the flight controller and GPS module, verify communication and an outdoor fix. Module acceptance, satellite count, acquisition time and fix quality need checking before claiming a benefit. Configuration guidance: [Betaflight GPS tab](https://betaflight.com/docs/wiki/app/gps-tab).

The base, original Pavo20 and Helion statistics choices reproduce the saved selections from 2026-11-13. The optional Pavo - add minimum RSSI dBm choice retains every saved Pavo20/Pavo20-Pro statistic and adds only the weakest received control-signal strength to the post-flight summary. It has not been applied to aircraft. Base is selected by default, and clearing all choices emits no commands. The Helion choice also preserves its existing omission of the lifetime Total Flight Time field. Available fields depend on firmware features and working telemetry or logging. This preset changes the summary after disarming; in-flight OSD positions, visibility, warnings and timers remain unchanged.

The timer preset reproduces the definitions shared by all six saved aircraft configurations from 2026-11-13. Apply it separately from the layout when those timer meanings are desired. Timer 1 includes ground time; its alarm is based on power-on time. Timer 2 pauses while disarmed and resumes when rearmed. Both timers reset when the flight controller restarts.

Rates and throttle each offer destination profiles 1–4 and activate the selected rate profile. The original fleet presets default to 1 and the [Steady pair](#steady-for-pavo20-pro-ii-and-meteor75-pro-ii-o4) defaults to 4. Select the same destination for both parts of a pair. Neither preset selects a PID profile.

The switch presets are alternatives. **Leave modes unchanged is the default and emits no commands.** Select exactly one matching aircraft to replace all 20 mode ranges with its saved table from 2026-11-13, including empty slots. These choices restore a snapshot; they do not merge with newer assignments. Reconcile later mode changes with a fresh backup before applying.

| Aircraft choice | Saved GPS Rescue switch | Saved USER1 assignment |
| --- | --- | --- |
| Helion-10 | AUX4 high | AUX9, 900–2100 |
| Pavo20 | AUX4 high | None |
| Pavo20-Pro | None | None |
| Evoque F5 | AUX3 high | AUX9, 900–2100 |
| Evoque F6 | AUX3 high | AUX9, 900–2100 |
| FlyLens85 | None | None |

USER1 assignments are preserved without changing their names, PINIO settings or resources. Their hardware purpose must be verified separately. GPS Rescue assignments reproduce the saved switch mapping; they do not establish that Rescue is configured or flight-tested. These presets do not configure GPS, failsafe or Rescue parameters. The Pavo20-Pro snapshot predates its planned GPS installation. AUX1 is receiver channel 5, AUX2 is channel 6, and so on. Physical switch labels depend on the transmitter model.

## Common Boxer radio settings

Use **S1 for speaker volume** on each Boxer model as it comes up for setup. In the model’s EdgeTX **Special Functions**, choose a free slot, set the switch to **ON**, select **Volume**, choose **S1**, and enable the function. This uses the radio’s audio control and leaves all receiver channels available.

## Per-aircraft selections

Approved choices as of **2026-11-15**. The pending column lists approved changes still awaiting aircraft application and goggles verification. Use a fresh backup to reconcile later changes before applying a saved preset.

Use the common base HD layout for all six aircraft below, with Legacy F6 display variant unchecked, including on the current F6. The control-link and statistics names in this table match the options shown in the app. Select the aircraft switch choice only when restoring its saved mode table; ordinary OSD updates do not require reapplying modes.

| Aircraft | Switch preset and aircraft choice | HD control-link display choice | Post-flight statistics choice | Approved changes awaiting application |
| --- | --- | --- | --- | --- |
| Helion-10 | Pavo / Helion switches → Helion-10 (GPS Rescue + USER1) | ELRS - RSSI dBm instead of transmitter power | Helion - current statistics | ELRS live RSSI dBm swap |
| Pavo20 | Pavo / Helion switches → Pavo20 (GPS Rescue) | ELRS - RSSI dBm instead of transmitter power | Pavo - add minimum RSSI dBm | ELRS live RSSI dBm swap and added minimum RSSI dBm statistic |
| Pavo20-Pro | Pavo / Helion switches → Pavo20-Pro (no GPS Rescue) | ELRS - RSSI dBm instead of transmitter power | Pavo - add minimum RSSI dBm | ELRS live RSSI dBm swap and added minimum RSSI dBm statistic |
| Evoque F5 | DJI switches → Evoque F5 (GPS Rescue + USER1) | DJI control - hide transmitter power | Base statistics (F5, F6, FlyLens85) | DJI transmitter-power cleanup |
| Evoque F6 | DJI switches → Evoque F6 (GPS Rescue + USER1) | DJI control - hide transmitter power | Base statistics (F5, F6, FlyLens85) | DJI transmitter-power cleanup |
| FlyLens85 | DJI switches → FlyLens85 (no GPS Rescue or USER1) | DJI control - hide transmitter power | Base statistics (F5, F6, FlyLens85) | DJI transmitter-power cleanup |

All six saved aircraft already match Common OSD timers and have show-PDOP enabled. Their corrected Mode 2 stick positions were saved and read back on 2026-11-13. Those November snapshots use the original fleet rates and throttle curve in profile 1 (CLI 0).

Galileo is already ON in the saved Helion, F5, F6 and Pavo20 configurations. FlyLens85 was changed to ON and its saved FC setting verified on 2026-11-15; module acceptance and outdoor improvement remain unverified. The Pavo20-Pro snapshot has GPS disabled and no Rescue switch assignment. Revisit its recipe after GPS installation and configuration, using a fresh backup.

### Steady for Pavo20 Pro II and Meteor75 Pro II O4

**Experimental · Betaflight 4.5.5 · USB verified on both aircraft · Flight testing pending**

Steady keeps the same Acro stick commands across these two aircraft. At half stick, roll and pitch request about 126°/s instead of the fleet curve’s 160°/s. The last 10% of travel rises from about 479°/s to 720°/s. Existing rate caps still apply. Throttle can come on earlier, especially compared with the Meteor’s previous 0.30/0.45 curve. Hover position can differ between aircraft and batteries.

| Axis | Actual center sensitivity | Maximum rate | Expo |
| --- | ---: | ---: | ---: |
| Roll and pitch | 190 | 720°/s | 0.82 |
| Yaw | 200 | 630°/s | 0.56 |

**Reproduce the verified setup**

1. Remove the props and [back up the aircraft](#apply-and-verify). Record both active profile numbers. The two verified aircraft started with PID and rate profiles 1 and had both slots 4 available. Check those slots before overwriting them.
2. In **PID Tuning**, copy this aircraft’s working PID profile to PID profile 4 and its working rate profile to rate profile 4. Keep each aircraft’s own gains, filters, feedforward and motor settings. Select both copies and name them **Steady**. Set the Angle limit to **45°** on PID profile 4. This limit applies in Angle mode and leaves Acro rotation rates unrestricted by tilt.
3. In **Presets**, apply **Steady Acro Rates** and **Steady Throttle** to **Rate profile 4 (CLI 3)**. Check **View CLI** for each before saving. The presets write only the axis rates and throttle curve respectively. Profile names, the Angle limit, PID tuning, rate caps, throttle limits and Boxer settings are separate.
4. Save and reconnect. Verify **PID 4 / Rate 4**, the table above and throttle mid/expo **0.40/0.55**. Compare the copied PID gains and filters with this aircraft’s original profile. Check receiver channels and modes before flight.

**Return to the previous setup** by selecting both PID profile 1 and rate profile 1 on these aircraft, saving and checking the selections after reconnecting. If you started elsewhere, use the pair you recorded. This leaves Steady in slot 4. Restore the backup to recover any overwritten slot contents.

### AcroBee65 Brushed V2 with Boxer and BoxPro

Back up the connected board and confirm a compatible 4.5 build and working analog OSD. Preview each preset with **View CLI**. The aircraft readback and analog goggles check are pending.

| Preset | Selection |
| --- | --- |
| [Actual fleet rates](presets/4.5/rates/actual-fleet-rates.txt) and [Throttle mid 0.50 expo 0.35](presets/4.5/other/throttle-mid-expo.txt) | Pick **Rate profile 1 (CLI 0)** in both for the fleet training curve. |
| [Common OSD timers](presets/4.5/osd/common-osd-timers.txt) | Apply once. Timer 2 supplies total armed time for both the layout and the disarm summary. |
| [Analog whoop training OSD](presets/4.5/osd/analog-whoop-training.txt) | Use OSD profile 1. Select **Place Mode 2 stick overlays** when the connected build exposes both sticks. View the result in the goggles. |
| [Post-flight statistics](presets/4.5/osd/post-flight-statistics.txt) | **Analog whoop - four training statistics** selects Timer 2, minimum cell voltage, minimum link quality and minimum RSSI dBm. |
| [Pavo / Helion switches](presets/4.5/modes/pavo-aux1-arm.txt) | Inspect **Pavo20-Pro (no GPS Rescue)** as the Boxer reference. Merge its five active mode assignments with the factory AcroBee slots. Save a reusable AcroBee mode option once its own table has been read back and the switches verified. |

The analog preset uses columns 1–28 and rows 1–11 within a 30 × 13 NTSC screen. The same area fits PAL. Voltage and warnings are visible in every profile. Other included elements are shown on profile 1. Each element has one position shared across profiles. Existing factory elements outside the preset can still overlap, so check every profile you fly. Unchecking the stick option preserves the previous stick settings. [Betaflight OSD grid](https://betaflight.com/docs/wiki/app/osd-tab)

## Validation record

Status as of **2026-12-14**. Results apply to the revisions and settings described.

| Date | Scope | Verified result | Limits |
| --- | --- | --- | --- |
| 2026-12-14 | Steady Acro Rates and Steady Throttle | All 11 presets passed 48 parser scenarios. Both Steady presets default to rate profile 4. Parsed settings match the saved profile 4 values on the Pavo20 Pro II and Meteor75 Pro II O4. Each kept its own PID tune and original profile pair. | Settings were saved directly and verified after reboot. Testing the packaged presets in the app and testing in flight remain pending. |
| 2026-11-28 | Analog training layout and compact statistics | Nine presets passed 38 app-parser scenarios. Both stick choices fit the 30 × 13 grid with a one-cell border. Checks cover element footprints, visibility flags and exactly four selected statistics. All 29 setting names used by the five AcroBee recipe pieces appear in the [NewBeeDrone 4.5.1 V2 factory image](https://drive.google.com/file/d/1_p3NoRkZ9efv0kHQTq3tD-2MuSBN1svT/view). | Offline checks. Installed build, CLI acceptance, saved aircraft settings and BoxPro rendering need bench verification. |
| 2026-11-12 | Earlier HD fleet OSD base-layout payload on Helion 10 | All 81 commands accepted; 45 OSD fields changed. Unsaved comparison and saved/rebooted full readback matched expectations with zero unexpected differences. | CLI payload applied directly after processing with the pinned app parser. The legacy F6 option and later preset revisions were not covered by this full-payload check. |
| 2026-11-13 | Corrected stick-overlay positions on Helion 10, F5, F6, Pavo20, Pavo20-Pro and FlyLens85 | Every saved/rebooted full aircraft readback showed exactly the two intended position changes and zero unexpected differences. | Only the two position commands were applied; this was not a full layout-preset application on all six aircraft. |
| 2026-11-15 | All eight presets at that revision | All 35 app-parser scenarios passed, including index hashes, command scope, option combinations, exclusive choices and rate-profile isolation. | Offline checks do not simulate firmware or establish hardware behavior. |
| 2026-11-15 | Optional ELRS live RSSI dBm substitution | Eight layout-option scenarios passed, covering base/legacy F6 with each exclusive control-link choice and no choice. The ELRS override changes only transmitter-power and RSSI dBm settings, retains link quality, and fits a seven-cell RSSI readout in the original power slot. | Offline validation only; aircraft application and goggles rendering remain pending. |
| 2026-11-15 | Explicit show-PDOP layout preference | ON matches all six saved aircraft. At introduction, all four then-available layout-option combinations retained every prior setting and position, adding only the explicit PDOP preference. | Configuration and parser comparison only; no new aircraft application or goggles verification. |
| 2026-11-15 | Optional DJI control-transmitter power cleanup | Base and legacy F6 layouts were tested with and without cleanup. Relative to base, cleanup changes only transmitter-power visibility; with the legacy layout it is a no-op because the field is already hidden. | Offline validation only; aircraft application and goggles rendering remain pending. |
| 2026-11-15 | Common timers, aircraft switch choices and original post-flight statistics choices | Generated commands matched the corresponding settings in all six saved aircraft configurations from 2026-11-13, including the Helion statistics selection. | These newly packaged choices were not reapplied to aircraft during this comparison. |
| 2026-11-15 | Optional Pavo minimum RSSI dBm statistics choice | Parsed output preserves every saved Pavo statistic and enables only the additional minimum RSSI dBm bit. | Offline validation only; aircraft application and goggles rendering remain pending. |
| 2026-11-15 | Galileo preset CLI payload on FlyLens85 | The command was accepted, saved and rebooted. Unsaved and saved full-configuration comparisons showed exactly one changed setting: Galileo OFF to ON, with zero unexpected differences. | Full flight-controller/GPS power-cycle, module acceptance, outdoor fix and performance comparison remain unverified. |

The complete Presets-tab application workflow, actual goggles appearance and flight behavior remain unverified by this record. Configuration readback establishes the saved settings, not their visual appearance or flight performance. Aircraft backups, identities and detailed bench evidence remain private outside this repository.

## Apply and verify

1. Save an aircraft-specific backup before applying anything. Store `dump all`, `diff all` and the firmware version outside this repository, and keep the matching firmware available for recovery.
2. Apply only the pieces needed. Read their descriptions and options, and inspect **View CLI** before saving. Later presets overwrite overlapping values.
3. Save, reconnect, check for CLI errors and compare a fresh configuration readback with the intended changes. If there are errors or unexpected changes, restore the backup using the matching firmware before continuing.
4. Check the OSD in the goggles. With propellers removed, verify receiver channels, arm/prearm, modes, beeper and the selected rate profile before flying.

The shared presets leave battery alarm thresholds, warning masks, receiver protocol, UARTs, resource mappings, motor configuration, sensor calibration and PID/filter tuning unchanged. OSD sensor elements still require working sensors. Switch presets change mode ranges only.

## Maintain the collection

Use Node.js 22.18 or newer. No package installation is needed.

```sh
npm run build
npm test
```

Commit `index.json` and `index_hash.txt` with each preset change. The checks validate metadata and hashes, process every option through the pinned Betaflight app parser, compare the resulting settings with curated reference values, and check mode-table replacement and rate-profile isolation. They do not simulate firmware or certify flight behavior.

Add only settings intended for reuse. Keep complete aircraft dumps, binding data, serial numbers and calibration records outside the repository. When firmware changes, validate the commands and behavior before declaring support. The indexer and validation parser are pinned upstream copies; their revisions and license details are in [NOTICE](NOTICE).

Format and application behavior follow the [official firmware-presets documentation](https://github.com/betaflight/firmware-presets) and [Presets tab guide](https://betaflight.com/docs/wiki/app/presets-tab).
