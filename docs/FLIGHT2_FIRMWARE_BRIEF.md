# Flight 2 firmware brief (v1.2, 25 Dec 2026)

For Claude Code, working in the `Traangas/BalloonTech_V1` repo. Read this file first, then `LEARNINGS.md`,
then `PROJECT_GUIDE.md` sections 4, 8 and 12.

Status: **agreed as the build scope.** Items marked **(verify)** have not been proven on the hardware. Record later changes to
scope in section 1.5.

This brief replaces `hab-devboard-pinmap-v0.md`. Where it disagrees with `hab-devboard-bom-v1.md` or the older
4G tracker spec on firmware or wiring, this brief wins.

---

# Part 1: What we are building

## 1.1 The system

Two boards fly in one box. They share no power, wiring or sensors. Either one can die without affecting the other.

| | Flight computer | Recovery unit |
|---|---|---|
| Board | LilyGo T-Beam S3 Supreme 868, u-blox MAX-M10S | LilyGo T-SIM7670G-S3 (H707) |
| Job | Live telemetry and full flight log | Tell us where the payload landed |
| Radio | LoRa 869.525 MHz | LTE Cat-1 |
| Position | MAX-M10S in airborne mode | Modem GNSS |
| Sensors | MS5611, on-board BME280, 2x DS18B20 | MS5611 |
| Other | microSD log | microSD log, buzzer |
| Node ID | 1 | 2 |
| Power | Own 18650 | Own 18650 |

On the ground, the existing receiver, bridge, InfluxDB and Grafana stack is extended, not rebuilt.

## 1.2 What success looks like

1. We have a position at least every 15 s over LoRa while in range.
2. The T-Beam's SD card holds a complete 1 Hz record, including the parts LoRa missed.
3. The recovery unit reports a landing position over LTE without anyone touching it.
4. We can say how the flight ended. Flight 1 could not.

## 1.3 In scope

**Flight computer**
- GPS in airborne mode, set and read back at every boot
- Packet v2 over LoRa with a rolling duty-cycle limiter
- Pressure, box temperature, humidity, outside temperature, battery temperature, battery voltage
- 1 Hz SD log
- Watchdog, plus sequence number and boot count that survive a reboot
- Slow LoRa beacon after landing, for finding it with the Yagi

**Recovery unit**
- Flight state machine driven by the barometer
- LTE off at altitude, on for descent and landing
- Position reports with store-and-forward
- Landed mode with sleep, a buzzer that can be triggered remotely, and a chase mode that keeps the modem on during recovery
- Fail-safes that always lean towards modem on

**Ground**
- Receiver, bridge and dashboard accept packet v1 and v2, and more than one node
- The whole stack on a cloud server, so nothing depends on a laptop at home
- An LTE path into the same database, readable on a phone in the chase car
- A local copy of the stack on the field laptop, for launch sites with no signal
- A raised receive antenna, a receiver position that is always real, and a heartbeat that shows which link in the chain has failed

## 1.4 Out of scope for flight 2

LoRa uplink, LoRa backfill, mesh, images, SondeHub upload, IMU logging, LTR390, SMS, Wi-Fi and Bluetooth in flight, OTA
updates, any link between the two boards, and GoPro control.

LoRa backfill was on the wish list. It is cut because the duty cycle is nearly used up by live packets and the SD card
already holds the gaps.

## 1.5 Decisions

| # | Decision | Choice | Status |
|---|---|---|---|
| D1 | Which launch this must be ready for | No launch booked. Probably Germany, February 2027. Fly when gate G3 passes | Agreed 25 Dec |
| D2 | Altitude where LTE wakes on descent | 6 km | Agreed 25 Dec |
| D3 | Where the data goes | Full stack on a cloud server; local copy as field backup | Cloud agreed 25 Dec, setup is a recommendation |
| D4 | Spreading factor and interval | SF10, one packet every 7 s. Final value from the range test | Default |
| D5 | What decides altitude on the recovery unit | MS5611 first, GNSS as cross-check | Default |
| D6 | Toolchain | PlatformIO + Arduino, as today | Default |
| D7 | Old Heltec tracker firmware | Left untouched as a fallback | Default |
| D8 | Receiver board | Heltec V3 as the main receiver, V4 as an optional second one (section 2.4) | Default |
| D9 | Landed check-ins | Every 5 min for the first 3 h, then every 15 min, plus a chase command | Agreed 25 Dec |

**D1.** Aim to finish phases 0 to 5 by mid-January and run phases 7 and 8 in February. This is a target, not a deadline.

**D2.** At 5 m/s near the ground, waking at 6 km leaves about 17 minutes before landing. 1.7 km leaves about 5 to 6.
Network registration can take minutes.

**D3.** The modem cannot reach a broker on a laptop, and the laptop should not have to stay on. See section 3.6.

**D4.** The T-Beam has no external power amplifier, so it tops out at 22 dBm. The Heltec was estimated at 26 to 27 dBm (never
measured). That is 4 to 5 dB less signal. SF10 recovers about 2.5 dB of it and SF11 about 5 dB. The planned 12.5 dBi Yagi
would add about 6.5 dB over the old 6 dBi antenna.

Flight 1 says where to spend effort first: moving the receiver to an open field and raising it gained about 16 dB, more than any of
these. In its best stretch (97 to 123 km, SF9) the median SNR was 0.9 dB. With the T-Beam's weaker signal that becomes roughly -4 dB, and
SF10 works down to about -15 dB. So SF10 with a raised receiver should have room to spare at 100 km **(unproven)**. If the receiver
cannot be raised, use SF11 and expect gaps like flight 1's.

**D5.** Nobody has confirmed that this modem keeps a GNSS fix in flight mode (`AT+CFUN=4`), or above roughly 18 km. SIMCom's
hardware guide leaves the maximum altitude field blank. The barometer has neither problem.

---

# Part 2: Hardware facts

Sources: LilyGo's `LilyGo-LoRa-Series` and `LilyGo-Modem-Series` repos (pin files, hardware docs, schematics), read 25 Dec 2026.

## 2.1 Flight computer pins (T-Beam S3 Supreme)

| Function | GPIO |
|---|---|
| LoRa SCK / MISO / MOSI / CS | 12 / 13 / 11 / 10 |
| LoRa RST / DIO1 / BUSY | 5 / 1 / 4 |
| GPS: ESP RX / ESP TX / PPS | 9 / 8 / 6 |
| I2C bus 0 (sensors, OLED) SDA / SCL | 17 / 18 |
| I2C bus 1 (power chip, clock) SDA / SCL | 42 / 41 |
| Power chip interrupt | 40 |
| SD MOSI / SCK / MISO / CS | 35 / 36 / 37 / 47 |
| IMU CS (shares the SD bus: hold high) | 34 |
| BOOT button | 0 |
| **DS18B20 data (we choose this)** | **21** |
| Spare on the header | 38, 39, 48 |

GPS pin direction: LilyGo's pin file defines RX = 9 and TX = 8, while its pin table lists GNSS TX as 8. If there are no bytes at
boot, swap them **(verify)**.

**Power rails (AXP2101).** Nothing works until these are on, all at 3.3 V: ALDO1 sensors and OLED, ALDO2 sensors, ALDO3 LoRa,
ALDO4 GPS, BLDO1 SD card. Turn off DCDC3, DCDC4, DCDC5 and BLDO2, which are not used here.

### External sensor wiring
| Sensor | Connect to |
|---|---|
| MS5611 (GY-63) SDA, SCL, GND, VCC | Header PN pins 1, 2, 3, 4 |
| MS5611 CSB | **Tie to VCC**, giving address 0x76 |
| DS18B20 x2 data | GPIO21 (header PN pin 12), 4.7k pull-up to 3.3 V |
| DS18B20 x2 power | 3.3 V on header PM pin 10, and GND |

Two traps:
- **The JST-SH socket is a serial port (GPIO43/44), not I2C.** The BOM assumed I2C. Do not plug the MS5611 into it.
- **The on-board BME280 sits at 0x77**, which is also the usual GY-63 default. Without the CSB link the two collide.

Pin numbers come from the V3.0 and V3.1 schematics. Match them to the board's silkscreen before soldering.

## 2.2 Recovery unit pins (T-SIM7670G-S3)

| Function | GPIO |
|---|---|
| Modem: ESP TX / ESP RX | 11 / 10 |
| Modem PWRKEY / RESET / DTR / RING | 18 / 17 / 9 / 3 |
| SD SCK / MISO / MOSI / CS | 21 / 47 / 14 / 13 |
| Battery ADC | 4 |
| LED (on when low) | 12 |
| MS5611 SDA / SCL (3.3 V and GND from the header) | 2 / 1 |
| **Buzzer (we choose this)** | **15** |

Traps:
- **GNSS antenna power is a modem pin.** Send `AT+CGDRT=4,1` and `AT+CGSETV=4,1` before starting GNSS, or it never gets a fix.
  This is GPIO4 of the modem, unrelated to the ESP32's GPIO4.
- **Do not use the modem's built-in MQTT.** LilyGo lists three SIM7670G firmware versions where it cannot connect. Run the
  MQTT client on the ESP32 over a plain TCP connection. Log the modem's firmware version at boot.
- **There is no hardware power switch for the modem.** "Off" is a software shutdown. Measure the current.
- **Battery voltage reads 0 while USB is plugged in.** Report it as unknown, not as empty.
- **Insert the SIM before power-on**, or it is not detected.
- **Plugging or unplugging USB can reset the board.**
- Use LilyGo's TinyGSM fork, not the upstream library.

## 2.3 Rules for both boards
- Never power a radio without its antenna.
- Do not charge cells below 0 °C. Charge spares off the board.
- Both flight boards use native USB: set `ARDUINO_USB_CDC_ON_BOOT=1`, or serial stays silent.
- If flashing fails: hold BOOT, tap RESET, release BOOT, then look up the port name again.
- Set the GPS and modem serial receive buffers to 2048 bytes before `begin()`. On flight 1's board an overflow looked like a broken antenna.
- MS5611: verify the PROM checksum and apply second-order temperature compensation. Reject a sensor whose ground pressure is
  implausible, since some clones use a different scale.
- MS5611 is specified down to 10 hPa, around 31 km. **A reading below 10 hPa means "very high", not "broken".**

## 2.4 Receiver boards: Heltec V3 and V4

| | V3 (current base station) | V4 |
|---|---|---|
| Serial build flag `ARDUINO_USB_CDC_ON_BOOT=1` | Must **not** be set | Must be set |
| Mac port name | `usbserial` | `usbmodem` |
| Amplifier chip | None | Has one, which the receiver firmware does not switch on yet |
| V4 only: transmit path pin | | GPIO5 on V4.3, GPIO46 on V4.2. Check the silkscreen |

With the wrong serial flag the board runs but prints nothing.

**Port mix-up.** The T-Beam and T-SIM also use native USB, so expect them to appear as `usbmodem`, like a V4. The forwarder picks the first
`usbmodem` port it finds, so with a flight board plugged in it can read that instead of the V3 receiver. Fix this in phase 1: identify the
receiver by its USB ID (V3 is `10C4:EA60`) or by its own JSON lines, and print which board was chosen.

---

# Part 3: Contracts

These are shared between boards and ground code. Freeze them in phase 1 and change them in one commit across all parts.

## 3.1 Packet v2 (37 bytes, little-endian, packed)

Bytes 0 to 23 match v1.

| Offset | Field | Type | Encoding |
|---|---|---|---|
| 0 | version | u8 | 2 |
| 1 | node_id | u8 | 1 flight computer, 2 recovery unit |
| 2 | seq | u16 | Continues across reboots |
| 4 | gps_time | u32 | Unix seconds, 0 if unknown |
| 8 | lat | i32 | degrees x 1e7 |
| 12 | lon | i32 | degrees x 1e7 |
| 16 | alt | i32 | GPS altitude, decimetres above sea level |
| 20 | sats | u8 | |
| 21 | fix | u8 | 0, 2 or 3 |
| 22 | batt_mv | u16 | 0 = unknown |
| 24 | temp_box | i16 | °C x 100 |
| 26 | temp_out | i16 | °C x 100 |
| 28 | temp_batt | i16 | °C x 100 |
| 30 | pressure | u16 | hPa x 50 (0.02 hPa steps) |
| 32 | humidity | u8 | %, 255 = invalid |
| 33 | boot_count | u8 | Wraps |
| 34 | flags | u8 | bit0 airborne mode confirmed, bit1 rebooted, bit2 SD OK, bit3 MS5611 OK, bit4 landed |
| 35 | crc16 | u16 | CRC-16/CCITT-FALSE over bytes 0 to 34 |

Invalid temperatures are `0x7FFF` and invalid pressure is `0xFFFF`. **Never send a placeholder that looks real.** With no fix, send the
last known position with `fix = 0`.

## 3.2 Radio settings

869.525 MHz, 125 kHz, CR 4/5, preamble 8, sync word 0x12, explicit header, CRC on, 22 dBm.

| SF | Airtime, 37 bytes | Shortest interval at 10% | Interval we use |
|---|---|---|---|
| 9 | 267 ms | 2.7 s | 4 s |
| **10** | **494 ms** | **4.9 s** | **7 s** |
| 11 | 1,069 ms | 10.7 s | 15 s |
| 12 | 1,974 ms | 19.7 s | 25 s |

T-Beam radio setup, as in LilyGo's example: DIO2 as RF switch, current limit 140 mA.

The limiter tracks real airtime over a rolling hour and blocks at 9%. Confirm the current German limits, including airborne use,
before launch.

## 3.3 LTE message

Topic `hab/lte/2`, JSON:

```json
{"node": 2, "state": "DESCENT_LTE", "baro_alt_m": 3120, "csq": 17, "last_cmd": 12, "raw_hex": "<74 hex chars, packet v2>"}
```

- Reuses the packet v2 codec, so there is one format to test.
- Deduplicate on node, boot count and sequence number.
- **Store points at `gps_time`, not arrival time**, or backfilled data lands in the wrong place.
- Also publish a plain-text line with time, altitude and a map link to `hab/lte/2/text`, retained, for phones.
- Commands arrive on `hab/cmd/2` as JSON, for example `{"id": 12, "cmd": "chase"}`. Commands: `beep`, `beep_off`, `report`, `chase`,
  `chase_off`.
- Send commands retained, so a sleeping unit gets the latest one at its next check-in. Only the newest command is kept.
- **Act on each `id` once.** The unit saves the last `id` it handled. Without this, a retained `chase` or `beep` would restart at every
  check-in and drain the battery. The sending tool must use a new, higher `id` each time.
- Every report includes the last handled `id`, so the sender can see that a command arrived.
- The broker needs a login per client. The unit may only publish to `hab/lte/2/#` and read `hab/cmd/2`.
- Credentials live in a gitignored `secrets.h` with an example file beside it.

## 3.4 Recovery unit states

Altitude is relative to launch pressure.

| State | Modem | Leaves when |
|---|---|---|
| PRELAUNCH | On, report every 60 s | Above 50 m and rising for 30 s |
| ASCENT_LOW | On, report every 10 s | Above 2,000 m for 30 s. If it falls instead (early burst), go straight to DESCENT_LTE |
| HIGH | Off | Falling faster than 3 m/s for 30 s after the peak: latch descent |
| DESCENT_HIGH | Off | Below **6,000 m** for 20 s |
| DESCENT_LTE | On, report every 10 s | Altitude change under 5 m and speed under 1 m/s for 5 min |
| LANDED | On for each check-in, then off; ESP32 sleeps between. Every 5 min for the first 3 h after landing, then every 15 min | `chase` command received |
| CHASE | On, report every 30 s, commands act within seconds | 60 min after the last `chase` command, or on `chase_off`: back to LANDED |

**Fail-safes, from any state**
- Barometer invalid for 2 min: use GNSS altitude if there is one, otherwise modem on.
- 3 h since lift-off: modem on, whatever the altitude.
- Reboot in flight: resume the saved state. If the saved state is unreadable, modem on.

**Arming.** Hold BOOT for 3 s to clear old state and store launch pressure. The LED confirms it. An unarmed unit keeps the
modem on and reports "NOT ARMED".

**Chase mode.** Only starts from LANDED. A new `chase` command restarts the 60 minutes. If the battery is below 3.4 V, refuse it and say so in the
report, so the remaining charge goes to check-ins. The 3.4 V limit is a starting point, to be set from the phase 6 battery test. The
check-in timer carries on from landing time and does not restart after a chase.

**Buzzer.** On the `beep` command, or automatically after 48 h landed without contact.

## 3.5 SD log

One CSV per boot, `F2_<node>_<bootcount>.csv`, 1 Hz, flushed every 10 s. First line: firmware commit, build flags and sensor IDs.
Log raw values next to derived ones. Log every state change and error as an event row. **An SD failure must never stop the
radio.**

## 3.6 Cloud and field setup

```
T-SIM ----LTE, MQTT----------------------------> CLOUD: Mosquitto > bridge > InfluxDB > Grafana > phones
T-Beam --LoRa--> receiver --USB--> field laptop --internet--^
                                        |
                                        +--> same stack, running locally (works with no signal)
```

**Server.** One Ubuntu server in the EU with 2 vCPU, 4 GB RAM and 40 GB disk, running the repo's Docker Compose stack. Any provider works.

**What the internet can reach**
| Port | Service | Protection |
|---|---|---|
| 443 | Grafana, through Caddy | HTTPS and login |
| 8883 | MQTT for the field laptop | TLS and its own login |
| 1883 | MQTT for the T-SIM | Own login, limited to its topics. Not encrypted, so use a password found nowhere else |
| 22 | SSH | Keys only |

InfluxDB, the bridge and the tile cache are never published. Docker can bypass the server's own firewall rules, so bind internal
ports to `127.0.0.1` or do not publish them, and use the provider's firewall as well.

**Changes the current repo needs first**
- Mosquitto allows anonymous access: turn that off and add logins and topic rules.
- `.env.example` has default passwords: generate new ones for the server.
- The dashboard map loads tiles from `http://localhost:8080`, which only works on the laptop. Make the address configurable and
  route it through Caddy in the cloud.
- `serial_to_mqtt.py` sends to one broker and drops data while offline. It must stamp each packet on arrival, save it to a file,
  then send to both brokers and catch up the cloud one when signal returns.

**Backups.** Nightly InfluxDB backup, plus one straight after each flight. The SD cards and the forwarder's file are separate copies.

**Alerts.** Notify a phone when the T-SIM first reports in after descent, and when a unit goes quiet for longer than
its state allows. The T-SIM is meant to be silent at altitude and between landed reports.

---

# Part 4: Code structure

```
firmware/
  common/
    hab_packet/      extend: v1 and v2
    hab_board/       add: board_pins_tbeam_supreme.h, board_pins_tsim7670g.h
    hab_flight/      NEW, no Arduino dependencies: pressure to altitude, vertical speed,
                     state machine, duty-cycle limiter, landing detector
    hab_sensors/     NEW: MS5611 driver, SD logger
  packet_test/       extend: v2 tests
  flight_test/       NEW: native tests and replay of hab_flight
  flight_computer/   NEW: T-Beam
  recovery/          NEW: T-SIM
  receiver/          extend: v1 and v2
  tracker/           untouched (Heltec fallback)
```

**Rules for Claude Code**
1. Flight logic goes in `hab_flight` with time and sensor values passed in. It must run on a laptop without a board.
2. No blocking calls in the main loops: no `delay()`, start DS18B20 conversions and collect them later, send LoRa by interrupt.
3. No `while (true)` halts. A failed part sets a flag, the rest carries on, and it is retried.
4. Everything tunable sits in one config header per board.
5. Pin library versions exactly.
6. "Radio accepted the packet" is not "packet received". Prove radio work at the other end.
7. Compile, flash and capture serial before calling firmware done. Ask before anything physical.
8. One phase per branch. Update `PROJECT_GUIDE.md` at the end of each phase.
9. Never print or commit `.env`, `config.h` or `secrets.h`. Git worktrees do not contain them, so copy them in before building.
10. Test in layers: format, simulated data, full stack, real board, real GPS. After a dashboard change, look at the live panels.

## 4.1 Flight 1 lessons and where they are handled

| Lesson from flight 1 | What we do now | Phase |
|---|---|---|
| The amplifier was off and nothing complained | Boot self-test prints and logs PASS or FAIL per part. Compare signal strength with a known-good Heltec at the same distance | 0, 3 |
| Silent failures cost the most time | Receiver sends a heartbeat every 10 s even with no packets. Dashboard shows forwarder, receiver, T-Beam and T-SIM separately | 1 |
| Every stored distance used the Berlin placeholder | Position comes from the forwarder at start-up, not from `config.h`. It refuses to start without one | 1 |
| Placeholder temperature looked real | Invalid values are marked invalid and drawn as gaps | 1, 4 |
| No fix was stored as 0, 0 | Send the last known position with `fix = 0`; leave it off the map | 1 |
| Raising the receiver gained about 16 dB | Mast or tall pole in an open field from the start | 7 |
| We could not reconstruct what changed at the receiver | Timestamped notes in the forwarder: antenna, height, direction, every move | 1, 7 |
| Boosted receive gain was never measured | On and off at the same spot, nothing else changed | 7 |
| Amplifier and power were changed together | One change per test | 7 |
| Bench signal of -14 dBm was near saturation | Low transmit power for desk tests. Judge range outdoors only | 0, 7 |
| The GPS chip was not the one expected | Ask the chip what it is (`UBX-MON-VER`) before configuring it | 0 |
| Real send interval was 2.9 s against an assumed 2.3 s | Send on a clock, not with a delay after each loop. Log the real interval | 3 |
| Battery voltage was never checked | Compare with a multimeter on both boards, on battery, from a cold start | 0 |
| Battery percentage came from a LiPo curve | Show volts only. Add a percentage after measuring the Molicel cells | 1, 7 |
| Battery nearly empty after 2 h 23 min | Bigger cell, battery temperature sensor, freezer test under load | 4, 7 |
| Unpowered display made every I2C address answer | The scan must find exactly the expected addresses. A full scan means a power rail is off | 0 |
| A stopped forwarder or sleeping laptop stopped the data | Restarts by itself, keeps the Mac awake, saves raw serial to a file | 1B |
| The first receiver waited forever for home WiFi | USB mode stays the field default. Nothing waits forever for a network | 1 |
| We do not know how the flight ended | SD log, recovery unit and, if possible, a second receiver in the chase car | 3, 6, 7 |

---

# Part 5: Build phases

Phases 0 to 3 need only parts already in hand, plus the 18650 cells for the battery tests.
Finish each phase's exit test before starting the next. Exception: phases 3 and 5 can run in parallel once phases 1 and 2 are done, and phase 1B
can run any time after phase 1 and before phase 6.

## Phase 0: Prove the boards
*Needs: both boards, cells, antennas. No sensors, no SIM.*
- [ ] Small bring-up sketch per board: power rails, I2C scan, SD write and read, battery voltage
- [ ] Both: I2C scan finds exactly the expected addresses. T-Beam sensor bus: 0x77 (BME280), 0x3C or 0x3D (display), plus a
      magnetometer that varies by revision. T-Beam power bus: 0x34 and 0x51. T-SIM: nothing until the MS5611 is fitted. Battery voltage matches a multimeter, on battery and from a cold start
- [ ] T-Beam: note the board revision, confirm the GPS is a u-blox M10 with `UBX-MON-VER`, get a fix
- [ ] T-Beam: send a LoRa test packet at low power, then at 22 dBm outdoors. Log signal strength next to a Heltec V4 tracker, if one is
      left, at the same distance. Expect the T-Beam a few dB lower. A gap of 10 dB or more means something is not switched on
- [ ] T-SIM: record the modem firmware version, get a GNSS fix
- [ ] T-SIM: with a fix, send `AT+CFUN=4` and watch for 10 min. Record whether the fix holds
- [ ] T-SIM: measure current with the modem on, in flight mode and shut down

**Exit:** a one-page results table in the repo. Any wrong pin in Part 2 is corrected here.

## Phase 1: Freeze the contracts
*Needs: laptop, the V3 receiver and one flight board for the port test.*
- [ ] Packet v2 in C++ and Python with shared test vectors; v1 still decodes
- [ ] Receiver accepts both. **Fix a memory bug on the way:** it reads the full length of any incoming packet into a 29-byte
      buffer, so a longer packet, including every v2 packet, overwrites memory
- [ ] Receiver heartbeat, and one status light per link in the chain on the dashboard
- [ ] Receiver position and timestamped field notes come from the forwarder. Refuse to start on a missing or placeholder position
- [ ] Forwarder picks the right USB port with a flight board also plugged in (section 2.4)
- [ ] Bridge writes the new fields, keeps the raw packet, skips the position when `fix = 0`, and handles `hab/lte/#`
- [ ] Dashboard: new panels, and a filter by node
- [ ] Simulator sends v2 for both nodes

**Exit:** native and Python tests pass, and simulated data from both nodes shows correctly in the live Grafana.
Stopping the forwarder, receiver or simulated T-Beam lights the matching warning within 30 s. The T-SIM's planned silences (modem off at
altitude, 5 or 15 min between landed check-ins) do not raise one.

## Phase 1B: Cloud stack
*Needs: a server, a domain or free subdomain for HTTPS. No boards.*
- [ ] Compose override for the cloud, so laptop and server share one base file
- [ ] The four repo changes in section 3.6, plus firewall and backup
- [ ] Forwarder sends to both brokers, catches up after an outage, restarts by itself, keeps the Mac awake and saves raw serial
- [ ] Landing and lost-contact alerts to a phone
- [ ] Restore a backup once, to prove it works

**Exit:** with the home laptop off, simulated packets for both nodes appear on a phone over mobile data. Cutting the forwarder's internet
for 10 min loses nothing. A port scan shows only the four ports in section 3.6. The stack comes back by itself after a server reboot.

## Phase 2: Flight logic on the laptop
*Needs: laptop only.*
- [ ] Build `hab_flight` and its tests
- [ ] Generate a full flight: 6 m/s climb to 31 km, burst, parachute descent, landing. Splice in the real flight 1 climb as a
      second case
- [ ] Replay bad cases: sensor dropout, noise spikes, reboot at 25 km, a float with no burst, slow climb, pressure below
      10 hPa, weather shifting ground pressure by 30 hPa
- [ ] Test landed timing: 5 min to 15 min switch at 3 h, chase expiry, repeated command `id`, low battery refusal

**Exit:** the modem is commanded off and on at the right altitudes in every case, descent never un-latches, and each fail-safe fires.

## Phase 3: Flight computer core
*Needs: T-Beam and receiver.*
- [ ] GPS airborne mode (u-blox dynamic model 6) set by UBX, read back and flagged. Detect the baud rate instead of assuming 9600
- [ ] Boot self-test covering every part, on serial, OLED and SD
- [ ] LoRa v2 sent on a clock, with the duty-cycle limiter
- [ ] SD log, on-board BME280, battery voltage, watchdog, saved sequence and boot count
- [ ] Power: OLED off after arming, Wi-Fi and Bluetooth off, lower CPU clock, low-voltage cutoff at 3.0 V

**Exit (gate G1):** 8 h on battery outdoors with no unexplained reboot. Every received packet matches a row in the SD log.
Pulling the SD card mid-run does not stop packets.

## Phase 4: Flight computer sensors
*Needs: MS5611s.*
- [ ] Log all three MS5611s side by side for an hour, reject outliers
- [ ] Wire and add the MS5611 at 0x76
- [ ] Add both DS18B20s, with fixed IDs for outside and battery
- [ ] Unplug each sensor while running: its field goes invalid and nothing else changes

**Exit:** climbing a stairwell shows in the pressure altitude, and all fields are live in Grafana.

## Phase 5: Recovery unit offline
*Needs: T-SIM. MS5611 for the last item.*
- [ ] Modem driver: start, stop, recover from a hang, GNSS
- [ ] State machine from phase 2 running on the board, with arming and saved state
- [ ] Bench mode: feed simulated pressure over USB and watch the real modem switch. Compile it out of flight builds
- [ ] SD log and buzzer
- [ ] Real MS5611, with a test build using 15 to 20 m thresholds in a stairwell

**Exit:** a simulated flight at 10x speed switches the real modem correctly, including a power cut at 25 km.

## Phase 6: Recovery unit online
*Needs: active SIM with data, cloud stack from phase 1B.*
- [ ] Register on the network and reach the cloud broker with the unit's own login
- [ ] MQTT from the ESP32 over the modem's TCP connection
- [ ] Store-and-forward: newest record first, then the backlog
- [ ] Commands with `id` handling, landed mode with sleep, chase mode
- [ ] A simple way to send commands from a phone, which sets the `id` by itself and shows when the unit has received it
- [ ] Check the phone view in the car, on mobile data

**Exit (gate G2):** a drive with a dead zone or the antenna covered loses no records. 24 h in landed mode, including one
chase hour, gives a measured battery life. A `chase` sent while the unit sleeps starts at the next check-in and runs once only. After that,
`beep` and `beep_off` act within 10 s.

## Phase 7: Integration and range
*Needs: both units, box, receive antenna.*
- [ ] Both boards in the box for 2 h with LTE sending. GPS fix and LoRa packet loss stay as good as with LTE off
- [ ] Range test, one change at a time, same spot and same day: receiver at head height, then on the mast; SF9, SF10, SF11; boosted gain off
      and on; old antenna, then Yagi. Write down antenna, height and direction for each run. Set D4 from the result
- [ ] Freezer: 3 h at -18 °C or colder on flight cells, then force the recovery unit to wake and send
- [ ] Optional second receiver on a V4 in the chase car, named `gs2`. Switch on its amplifier chip in the receiver firmware first, then
      check it hears at least as well as the V3 side by side. The dashboard map must handle two receivers

**Exit:** all pass with the exact firmware build that will fly.

## Phase 8: Dress rehearsal and freeze
- [ ] Tag the release and flash both boards from the tag
- [ ] Full run from a printed checklist: arm, close the box, 4 h on battery, drive away, find it using only LTE and LoRa
- [ ] Open the map over the launch and landing areas while online, so the tiles are saved for offline use
- [ ] Print the pre-launch checklist: receiver on the mast in open ground, real position set, laptop awake, antennas on, SIM in, cards empty, airborne flag set, both units armed, first packets seen

**Exit (gate G3):** cleared to fly. After this only bug fixes go in, and each one repeats the rehearsal.

---

# Part 6: Open items that block phases

| Item | Blocks |
|---|---|
| 3x MS5611 delivered | Phase 4, end of phase 5 |
| Molicel cells confirmed in hand | Phase 0 battery tests |
| IoT SIM bought and active | Phase 6 |
| Cloud server and domain | Phase 1B, then phase 6 |
| Yagi and cables | Phase 7 range test |
| Mast or tall pole for the receive antenna | Phase 7 range test |
| Box and parachute | Phase 7 |
| Launch permit and insurance | Launch, not firmware |
