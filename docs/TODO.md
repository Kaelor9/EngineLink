# To do

**NOW — Wi-Fi (2026-11-10, after rc3):** rc3 on the home router: 802.11n 40 MHz negotiated, 3 of 152 pings answered at −47 dBm, beacons lost after 302 s ([evidence](test-evidence/wifi-0170rc3-2026-11-10/README.md)). **0.17.0-rc4** ([plan section 9](WIFI_PLAN_2026-11-09.md)) fixes three rc3 faults (own Wi-Fi at once on a loss, engine lock held 1645 ms in a mode change, wrong end code), sets the station to 20 MHz, tries 802.11g after a poor session, leaves a dead link after a minute and records sessions, requests and radio samples. *Built* (local compile, host tests), not run on the board. Next (owner): install rc4, router mode on the home router for 15 minutes, open the page from the PC a few times, send the Wi-Fi report; read it with plan 9.6. Optional without firmware: plan 8.6 (phone hotspot as router; own Wi-Fi on channel 1). No merge or release before the bench and the boat (5.5) pass.

Small fixes and wishes, collected here and released together in the next
version instead of one update each. Newest at the bottom of each section.

## App

- **Drive test, animation continuity — released in 0.15.0.**
  [PR #131](https://github.com/Kaelor9/EngineLink/pull/131) keeps the scene mounted
  while 1 Hz `/api/fast` samples arrive, updates numbers in place, and hides
  the second mooring scene under reduced motion. Confirm smooth playback on
  iPhone and dock safety-step behavior once a new release is installed.
- **Drive test scenes, new look — built into the app, awaiting the next
  firmware release.** The owner chose on 2026-11-04 on the options page
  `tools/boat-studio/drive-test-scenes.html`:
  `Farver 1 · Båden 3 (fart 3) · Fortøjninger 1 (fart 4) · Fendere 13 (fart 5) ·
  Rækkefølge 2 · Ottetalsstik 2, vises 1 (fart 3) · Bølger 4 ·
  Bølgernes bevægelse 2 (fart 3) · Mellem pæle 1 · Langs kajen 1 · Åbent vand 1`.
  That is:
  - his boat in the app's dark blue, rocking gently;
  - lines drawn from the cleats to the quay, fast, and fixed to the cleats;
  - a figure-of-eight without locking turn fading in on each cleat;
  - then the fenders popping out one by one, very fast;
  - small ripples fading in and gliding out.

  Only the "Moored properly" and "Open water" scenes use it; the swim, stop,
  warm-up, lookout and lever scenes keep their old look for now. Check on an
  iPhone after the release.

- **Drive test flow, owner's choice — in source, awaiting the next release.**
  Chosen on `tools/boat-studio/drive-test-flow.html` (2026-11-04):
  `Ingen i vandet 1 · Stop 14 · Tomgang 5 · Udkig 1 · Bekræft 8 · Start 1 ·
  Trinbillede 18 · Omdrejningstællere 1/1 · Opbygning 2 · Farve 1 · Nedtælling 8 ·
  Fremskridt 7 · Værdier 8 · Stopknap 6 · Vagter 1-10,12 · Advarsel 1 ·
  Start-skærm 1 · Resultat 1 · Tekst 1`.
  - Pictures come from the page via `node tools/boat-studio/export_flow.js`.
  - Safety cards are swiped away (with a "Done, next" button too). The checks
    are remembered for 15 minutes.
  - Each step shows a big instruction and the Volvo Penta twin-lever picture
    (front and side), gear and rpm per engine, a bar with seconds, and Pause
    and Stop at the top.
  - Guards: over 1,000 rpm at the dock; the other engine above idle; Start
    only at idle; a guard stops the step; boat moving over 2 kn at the dock
    (needs GPS on NMEA 2000); lost connection; engine data missing 3 s; a
    "Put both levers in NEUTRAL" screen when stopped; a lookout reminder
    every 30 s at sea.

  Check on the board and an iPhone after the release.

## Firmware

- **NMEA 2000, listen only — released in 0.16.0, not yet tested on the boat.**
  - "Record the bus" (0.16.0) saves every raw frame for 10 or 30 min to
    `/NMEA/BUS.CSV` (download `/api/nmea/bus.csv`) to map everything the boat
    sends. Next step after a recording: analyse it, then decide on AIS
    target decoding (owner's AIS700 and SmartPilot X10 are on SeaTalkNG).
  - EngineLink now decodes:
    - position, course and speed over ground, GNSS fix, satellites and HDOP;
    - heading, speed through water, depth, distance log;
    - sea and air temperature, rudder, battery, wind, tank levels;
    - other instruments' engine rpm and the time.
  - Logged:
    - every second of a trip to `/TRIPS/Tnnnnnn.NAV`, beside the engine log
      so old trips keep their format;
    - added as columns to the second-by-second export.
  - In the app: a "Navigation" card on the Trip screen, and Settings ›
    Diagnostics › GPS · NMEA 2000 › "Devices and data". That page lists every
    device (maker from its address claim) and every message with its rate,
    plus bus errors.
  - The boat's survey lists Raymarine SeaTalk1 instruments (ST60 Tridata,
    ST6001 autopilot, a Raymarine plotter, Raymarine VHF with DSC). They reach
    NMEA 2000 only through a SeaTalk1-to-SeaTalkNG converter.
  - To check on the boat: the bus page shows the Raymarine devices; depth,
    log and heading match the ST60; the trip export has the navigation
    columns.

- **Diesel heater on the boat: its fuel is not counted (owner, 2026-11-30;
  idea, nothing built).** The heater burns diesel that EngineLink does not
  see. If it draws from the same tank as the engines, the tank estimate and
  the fill-up calibration drift by what it used. Two ways were raised:
  - *A meter in the heater's fuel hose.* Not preferred: the flow is small
    (roughly 0.1–0.6 L/h), which ordinary inline meters measure badly, and
    it adds joints to a fuel line.
  - *Reading the heater.* Preferred, in its simplest form: count the strokes
    of the heater's **dosing pump**. These heaters meter their fuel with a
    solenoid pump that delivers a fixed amount per stroke, so strokes ×
    volume per stroke = litres, without touching the fuel line. The board
    already has an isolated digital input (GPIO38, optocoupler) that could
    take the pump's drive signal; only listening, nothing is sent to the
    heater. Reading the heater's own control unit over its diagnostic line
    is the third option: more data (state, faults, hours) but a proprietary
    protocol per make, so only if the pump count is not enough.
  - **The heater (owner's photos of the type plate, 2026-11-30):**
    Eberspächer **Airtronic M D4**, part number 25 2113, diesel, 12 V,
    40 W, 4 kW, first put into service in 2007. From Eberspächer's manual
    for the Airtronic D2/D4 (not yet checked against the manual for
    25 2113): fuel 0.11 / 0.25 / 0.38 / 0.51 L/h at 0.9 / 2 / 3 / 4 kW, so
    up to about 5 L in a 10-hour night. Diagnostics: a K-line on the
    blue/white wire of the heater's harness. That line answers a tester's
    requests, so reading it means sending to the heater, against
    EngineLink's listen-only rule, and the protocol is Eberspächer's own:
    one more reason to start with the pump count.
  - **It draws from the engines' tank (owner, 2026-12-06).** So today the
    heater's diesel is missing in two places: the tank estimate shows more
    than is aboard, and the fill-up calibration (`calRow()` in `fuel.ino`)
    puts every pumped litre on the engines, so a heated winter between two
    fill-ups raises the engines' correction factor and makes them look
    thirstier than they are. Until the heater is counted, fill-ups from a
    period with much heater use should not be marked "full tank" for the
    calibration, or be read with that in mind.
  - **The pump:** Espar/Eberspächer's Airtronic D2/D4 repair manual gives
    the 12 V metering pump as part number 22 4519 01 00 00 (coil about
    9.5 Ω), mounted apart from the heater on the fuel line, inlet low,
    15–35° rising. Not yet seen on the boat. The manual's fuel quantity test
    runs the pump for 110 s on a D4 and expects 5.0–6.0 ml; the volume per
    stroke is not given. Plan: run that test into a measuring glass with
    EngineLink counting the pulses; ml ÷ pulses = volume per stroke.
  - Still to find out (owner): where the pump sits (it ticks while the
    heater runs), then its drive voltage and wave shape, to check the input
    fits.
  - **Connection (from the KiCad files, 2026-12-06):** the isolated input is
    the 2-pin header J4 ("B+"/"B−"): 3.3 kΩ (R13) in series with the
    TLP2361's LED, a reverse diode across it (D9) and a TVS (D8, part value
    not given in the schematic). At 12–14.4 V a tap draws about 3–4 mA,
    nothing next to the pump's ~1.3 A (12 V / 9.5 Ω). J4 goes in parallel
    with the pump's two wires, + to the wire that is positive during a
    stroke; reversed, nothing counts and nothing is damaged. The on-board
    LED "ISO INPUT" (INPUT1) lights while the input is driven, so each
    stroke can be seen without firmware. Today the firmware only reports
    the level (`/api/state` "opto"); counting strokes is not built.
  - When built: the heater's litres come off the tank estimate and out of
    the calibration's equation, shown as their own line (not engine fuel).
  - Nothing here is verified on the boat; the stroke volume and the input's
    suitability are assumptions until measured.

## Wi-Fi (plan revised 2026-11-09, section 10 added 2026-11-10: 0.17.0-rc5)

The authoritative plan is [docs/WIFI_PLAN_2026-11-09.md](WIFI_PLAN_2026-11-09.md);
`docs/WIFI_REWRITE_PLAN.md` is history. Two modes (Standalone, Router) plus
the recovery mechanism; the station runs on the driver's defaults as the
Prism controller (rc2; rc1's profile of power save off, country DK, 20 MHz
and all-channel scan failed the bench); the Wi-Fi 2.0 state machine (Stage 4)
and the 0.15.0 leftovers are removed. Open items from the old section that are **not**
dropped: Apple's captive-portal probe (deferred by the owner), "Router is
back, switch now?" (withdrawn with Stage 4: the app's Connect does it).

## Deferred architecture work — after the Wi-Fi plan's acceptance

- **High priority, BLOCKED until Wi-Fi 2.0 is accepted — decouple engine telemetry from Wi-Fi/web/SD/USB Serial** ([issue #161](https://github.com/Kaelor9/EngineLink/issues/161), [code audit](FIRMWARE_BLOCKING_AUDIT_2026-11-05.md)). The current two-core design uses a broad shared `engineMx` mutex; slow SD, Serial or HTTP operations can delay engine handling. After the Wi-Fi plan's bench + boat acceptance (0.17.0), evaluate a dedicated real-time motor task, bounded FreeRTOS queues, read-only snapshots and separate SD/Serial workers. Choose core pinning based on measurement, not simply swapping tasks. Preserve fuel/trip correctness and record lost frames/queue depth. **Do not change the Wi-Fi plan or its firmware for this item now.** Implement later in a separate branch/PR, with regression tests and owner approval. Starting point: the task and core table, measured couplings and proposed order in HANDOVER "Tasks and cores" (2026-11-06). The targeted fixes of 2026-11-06 (plan 12.1 I10–I11: SD card work, Wi-Fi log and serial export without the engine lock; lock holder and engine round in the report) removed the measured stalls the owner asked to fix now, without changing lock ownership or tasks.

## To check on the boat

- **0.17.6 (router lost: the own Wi-Fi stays), bench then boat.** Bench: the
  steps under "To check" in [v0.17.6](releases/v0.17.6.md). Boat: one trip
  in Standalone and one on the boat router (not a phone hotspot), then
  download the Wi-Fi log and reports in the app (Diagnostics › Wi-Fi ›
  Advanced).
- **0.17.7 (a trip keeps its Wi-Fi reports):** after a trip of 12 minutes
  or more, History › the trip › Export › Wi-Fi during this trip has at
  least two reports. Read them for the question below.
- **Open from 2026-11-14** ([evidence](test-evidence/boat-2026-11-14/README.md)):
  were answers slow with both engines running? (the trip's reports were
  rotated away before they were read; 0.17.7 keeps them per trip); why the
  hotspot link lost 34–69 % of the pings;
  why phones are dropped from the own Wi-Fi on the boat with codes 2/209;
  the report's "longest … ms" prints a negative ping time as 4294967268.
- **Sea temperature:** does the boat's instrument show one? 0.17.6 hides
  273.05 K from PGN 130311 as "no sensor" on the evidence of one trip.

- **Wi-Fi next: the bench sketch `tools/wifi-bench` on the home router, profile
  0 then profile 1, 10 minutes each (plan section 12).** rc5/rc6 below are
  done and failed.
- Wi-Fi 0.17.0-rc5 (plan 10.6), done: save Router mode, power off and on,
  open `/api/health`, `/` and `http://enginelink.local` from the PC, send the
  Wi-Fi report after 15 minutes. If it fails: plan 10.4 lists what still
  differs from the owner's working sketch (answer size and duration first;
  the sketch extended with a 110 KB page and left running with `ping -t`
  separates them without an EngineLink build). The rc4 item below is history.
- Wi-Fi 0.17.0-rc4: the 15-minute router session of plan 9.6 (done, failed; no
  PC scripts needed; the report's "ROUTER SESSIONS AS ENGINELINK MEASURED
  THEM" block and the request log are the result). The longer session below (plan section 5) follows
  only if 8.5 passes.
- **Wi-Fi, one bench session then the boat (plan section 5).**
  Bench (home 4G router, default settings, about 40 min): PC `netsh wlan show
  interfaces` first (which band the PC uses), `ping -t` and the `netsh wlan
  show networks mode=bssid` loop logging while EngineLink is in router mode,
  20 × `/api/live`, 10 × `/`, 3 × `enginelink.local`, 30 min, report and
  `/WIFI.LOG`; the Prism controller on the same router and spot as control.
  Pass: ≥ 99/100 pings, 20/20 `/api/live` < 2 s, 10/10 `/` < 5 s, 0 reason
  200, 0 fallbacks, report says power save off, country DK, 20 MHz. Read a
  failure with the table in plan 5.4 (router / place / board); no new
  firmware build for a diagnosis. Then the boat (5.5): one trip, the same
  checks from the iPhone, one router power-cycle, standalone once.
- **Hardware documentation needed for the power tests:** LDO and buck part
  numbers, how USB 5 V and the buck output are combined, decoupling at the
  module (`docs/HARDWARE.md` has none of it).
## Previous boat checks

- **Wi-Fi 0.15.0 test plan** (send a Wi-Fi report after each step; the report
  now has reconnect attempts, rescue looks, real transmit power and the
  longest loop parts):
  1. 10 starts with the router already on: router IP in under 5 s (median).
  2. Router and EngineLink switched on together (boat power), 5 times: ends on
     the router without touching anything.
  3. Router restarted while in use: no rescue for outages under 2 minutes;
     back within about 15 s of the router.
  4. Router off for 5 minutes: EngineLink Wi-Fi after 2 minutes; with the app
     closed it is back on the router within about a minute of the router.
  5. Standalone for 2 hours with an iPhone and an Android phone (mobile data
     on): no stalls over 2 s; check that Android keeps using EngineLink Wi-Fi
     without internet.
  6. "Test speed" 5 times in each mode: router at least 400 kB/s, standalone
     at least 500 kB/s.
  7. With engines running: switch modes and restart the router; the engine
     report's longest wait (engineWait max) stays under 200 ms.
  8. 24 hours on the router: count of drops and reconnect times in the report.
  9. With nothing on the USB port: "Test speed" on EngineLink Wi-Fi (0.15.0
     gave about 300 kB/s at a 95 ms round trip, against 18 ms on the router).
     Check that the report's "Longest part of the main loop" stays under
     about 500 ms.

- Run the drive test at the dock (0.14.0) and check that bit 0x100 in 264
  means neutral and 0x20 the compressor.
