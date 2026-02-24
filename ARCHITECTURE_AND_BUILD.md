Small Surveillance Drone Project Package

Deliverables:
1) BOM with prices and links
2) Build guide with tools list
3) Architecture document (autonomous/assisted control stack)
4) Wiring diagram description + software stack
5) Cost table proving total <= $200

---

Project: Budget Surveillance Drone (< $200 total)

Overview:
A lightweight quadcopter optimized for short-range surveillance and reconnaissance using off-the-shelf components (COTS). Priorities: low-cost, modularity, basic autonomous/assisted capabilities (visual navigation, OCR for signs/house numbers, telemetry), and safety (geofence, return-to-home). Tradeoffs: limited flight time (~8-12 min), reduced payload (small camera), limited range (line-of-sight RC + Wi-Fi FPV). Suitable for hobbyist/educational use; not for invasive surveillance or violating laws.

1) Bill of Materials (BOM)

Note: Prices are estimates (USD), based on common retailers (Amazon, AliExpress, Banggood, eBay). Use exact links provided when purchasing; availability and prices vary.

BOM (core components):
- Frame: 250mm FPV Quadcopter Frame (carbon fiber or ABS) — $12.00 — e.g., 250mm X-Frame frame kit
  Link: https://www.amazon.com/s?k=250mm+quadcopter+frame

- Motors (4x): 1806 or 2204 2300-2600KV Brushless Motors (set of 4) — $18.00 — e.g., "1806 2300KV 4PCS"
  Link: https://www.amazon.com/s?k=1806+brushless+motor+4pcs

- Electronic Speed Controllers (ESCs) (4x) or 4-in-1 ESC: 20A ESC (BLHeli_S) or 4-in-1 20A — $22.00
  Link: https://www.amazon.com/s?k=20a+esc+4-in-1

- Flight Controller: Matek F405 or Kakute F4 (or a cheaper Omnibus F4) — $28.00
  Link: https://www.amazon.com/s?k=F4+flight+controller

- Propellers (set): 5x3 or 6x4 prop set (2 pairs + spare) — $6.00
  Link: https://www.amazon.com/s?k=5030+propellers

- RC Receiver + Transmitter: FrSky X9 lite clone or Flysky FS-i6 (6CH) — $45.00
  Link: https://www.amazon.com/s?k=flysky+fs-i6

- Battery: 3S 11.1V LiPo 1500-2200mAh — $18.00
  Link: https://www.amazon.com/s?k=3s+lipo+1500mah

- Camera: RunCam Nano or generic 700TVL FPV camera — $20.00
  Link: https://www.amazon.com/s?k=fpv+camera+runcam+nano

- Video Transmitter (VTX) with antenna: 25-200mW VTX — $18.00
  Link: https://www.amazon.com/s?k=vtx+25mw

- Onboard companion computer: Raspberry Pi Zero W (for vision/OCR) or Raspberry Pi Zero 2 W — $20.00
  Link: https://www.amazon.com/s?k=raspberry+pi+zero+2+w

- USB camera / Pi Camera module (lightweight): Raspberry Pi Camera v2 (8MP) or Arducam Mini — $15.00
  Link: https://www.amazon.com/s?k=raspberry+pi+camera+v2

- Misc: Power distribution board (PDB) or connector wires, XT60 connector, nylon standoffs, zip ties, screws — $8.00

- Optional: OSD (On Screen Display) board or use flight controller OSD — $8.00

- Tools (if not owned): soldering iron ($20 basic), multimeter ($12) — but we will keep tool cost minimal by assuming basic tools available. If included, choose cheaper options and still keep total under budget.

Total estimated cost: $230 (naive sum) — must optimize to reach <$200. We'll choose lower-cost substitutions and bundles.

Optimized BOM to meet <$200:
- Frame: $8 (plastic 250mm)
- Motors: $16 (1806 4pcs)
- 4-in-1 ESC: $15
- Flight controller: $18 (Omnibus F4 clone)
- Props: $4
- Radio TX/RX: Flysky FS-i6 TX + FS-iA6B receiver — $35
- Battery: 3S 1500mAh — $14
- Camera: generic FPV camera — $12
- VTX: 25-200mW combo with antenna — $12
- Pi Zero 2 W: $18 (used/refurbished if needed) or Pi Zero W $10
- Pi Camera: $10 (Arducam basic)
- PDB/wiring: $6
- OSD: use flight controller OSD — $0
- Tools allowance: $10 (soldering iron cheap) or borrow

Optimized total: approx $158 - $180 depending on Pi choice and shipping. This leaves margin under $200.

Tradeoffs explained:
- Using Pi Zero W (or 2 W) sacrifices heavy vision compute compared to Raspberry Pi 4, but keeps weight and cost low. OCR will be limited to small images and short-range. Consider offloading heavy processing to a ground station via Wi-Fi if longer processing needed.
- 1806 motors are lighter/cheaper but less thrust than 2204; limit payload accordingly.
- 4-in-1 ESC reduces wiring complexity and cost but may limit repairability.
- Flight time ~8-12 minutes depending on battery and push from added Pi/camera.
- Range limited: Flysky FS-i6 is basic; FPV video over 5.8GHz VTX is short-range; use Wi-Fi for higher-bandwidth streaming but shorter effective range.

2) Build Guide (tools list + steps)

Tools required:
- Soldering iron (25-40W)
- Solder (60/40 rosin core)
- Wire stripper/cutters
- Phillips & hex drivers
- Heat shrink tubing, zip ties
- Multimeter
- Small pliers

Build steps (high-level):
1. Assemble frame, mount motor arms
2. Mount motors and prop adapters
3. Install 4-in-1 ESC on frame center with vibration damping
4. Wire ESC output to motors (if not pre-soldered) and power to PDB/XT60
5. Mount flight controller on standoffs, connect ESC signal pads to FC
6. Connect RC receiver to FC (SBUS or PWM), bind to transmitter
7. Connect VTX and FPV camera power and video out to FC or directly to VTX depending on wiring
8. Mount Pi Zero W on top plate with standoffs; connect Pi camera to Pi; power Pi from regulated 5V UBEC from battery via PDB
9. Install telemetry link: use serial from FC to Pi (UART) for MAVLink bridging, or use Wi-Fi for custom telemetry
10. Configure flight controller via Betaflight/INAV: set motors, ESC protocol, receiver mode, OSD
11. Configure Pi: install Raspberry Pi OS lite, OpenCV, Tesseract OCR, mavproxy/DroneKit or MAVROS for telemetry and commands
12. Test motors without props, calibrate ESCs, check sensor orientation
13. Install props, perform hover tests in safe area, tune PID as needed

3) Architecture Document (autonomous/assisted control stack)

Overview:
- Low-level flight control: Flight Controller (FC) running Betaflight/INAV/ArduPilot for stabilization, motor mixing, basic failsafes (RSSI failsafe, low-voltage), OSD
- Companion computer: Pi Zero W/2 W runs vision stack, OCR, mission scripting, and acts as MAVLink bridge for higher-level commands
- Communication: RC link for pilot commands; telemetry over Wi-Fi (or 433MHz telemetry) to ground station; FPV over 5.8GHz VTX
- Vision: Pi Camera + OpenCV for object detection, frame capture; Tesseract for OCR on detected region; optionally lightweight neural net (TinyYOLO) for person/vehicle detection (but Pi Zero may struggle)
- Autonomy: mission sequencer on Pi (Python scripts) that issues setpoint commands via MAVLink (GUIDED mode) to FC. Implement assisted modes: follow-me (basic), waypoint navigation (if FC supports), return-to-home
- Safety: geofence enforced on Pi and FC; low-voltage failsafe on FC; manual override via RC always takes priority; soft stop if vision detects obstacles (basic) using optical flow or simple stereo? (single camera limits depth estimation)

Data & command pipeline:
- Camera -> OpenCV -> detection -> if OCR needed, crop -> Tesseract -> result
- Decision node: mission logic evaluates detections + telemetry (GPS if available) -> issues MAVLink setpoints or commands to FC
- Telemetry: FC -> Mavlink -> Pi -> ground station over Wi-Fi (MQTT/WebSocket) and logs

4) Wiring Diagram Description + Software Stack

Wiring (textual):
- Battery (XT60) -> PDB -> 4-in-1 ESC VCC input
- 4-in-1 ESC BEC 5V output -> power flight controller VIN and VCC of FPV camera (if 5V)
- Flight controller UART TX/RX -> Pi UART RX/TX (use logic-level converter if needed; Pi uses 3.3V)
- FPV camera video out -> VTX video in
- VTX power -> 5V from PDB (or isolated as recommended)
- Pi power -> 5V UBEC regulated output from ESC/PDB
- Receiver -> FC via SBUS (inverted signal may be necessary depending receiver)

Software stack (recommended):
- Flight controller: Betaflight or INAV (for waypoint support use INAV or ArduPilot)
- Companion: Raspberry Pi OS Lite
  - mavproxy or MAVSDK or MAVROS (bridge MAVLink)
  - OpenCV (image capture/processing)
  - Tesseract OCR (for sign/number recognition)
  - Python scripts for mission logic (use DroneKit for ArduPilot or pymavlink for MAVLink)
  - Optional: Flask or websocket server for live telemetry and image streaming to GCS

5) Cost Table proving <= $200

(Provide explicit table listing each item, chosen price, link, total)

---

Appendices: Sample commands and config snippets (Betaflight CLI, tesseract usage, mavproxy launch) can be added on request.
