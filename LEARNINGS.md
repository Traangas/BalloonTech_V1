# HAB Phase 0: what we learned

Covers the project from the first commit (2026-10-04) to the first balloon flight (2026-10-24).
This is the short version. Setup, flashing steps and session logs are in [PROJECT_GUIDE.md](PROJECT_GUIDE.md).

Items marked **(unproven)** are estimates or likely explanations that we have not tested.

## The ones that matter most

1. **The V4's radio amplifier is off until firmware turns it on.** Nothing reports an error; the signal is just very weak.
2. **Distance was not the only thing limiting the link.** Reception was 13% between 35 and 96 km, then 71% between
   97 and 123 km, after the receiver was moved to an open field and held overhead. Fix receiver placement before
   adding power.
3. **Set the real receiver position before flying.** We flew with the Berlin placeholder, so every distance stored
   for the flight was wrong.
4. **Silent failures cost the most time.** Undriven pins, wrong serial flags and a stopped forwarder all looked like
   "running, but no data".
5. **Placeholder values look like real data.** The temperature in the flight data is a constant 21 °C.

## The signal boost

Two changes on 2026-10-04, one at each end of the link.

### Tracker: amplifier switched on, drive raised (commit `63eaa50`)

The Heltec V4 has an extra chip between the SX1262 radio and the antenna, called the front-end. It holds a transmit
amplifier and a receive amplifier. Our firmware never powered or enabled it, and also transmitted at only 2 dBm, a
setting left over from bench testing.

| | Before | After |
|---|---|---|
| Front-end | never powered or enabled | GPIO7 and GPIO2 held high from boot |
| Transmit path pin (GPIO5 on V4.3) | not driven | high only while sending |
| SX1262 power setting | 2 dBm | 17 dBm (`HAB_TX_POWER_DBM`) |
| Signal at the receiver, boards close together | about -74 dBm | about -14 dBm |

**Result: about 60 dB stronger.** How to read that number:

- 15 dB comes from the higher power setting. The other 45 dB or so comes from driving the front-end.
- The amplifier only adds an estimated 7 to 13 dB. The rest is probably the unpowered chip blocking the signal
  **(unproven)**. So this was mostly fixing a fault, not adding power.
- -14 dBm is close to receiver saturation, so the true gain could differ. SNR stayed at 10.5 to 11.5 dB before and after.
- 60 dB on the bench does not translate directly into range.

### Receiver: boosted gain mode (commit `1aa7456`)

`setRxBoostedGainMode(true)` should add about 3 dB of sensitivity for slightly more current. We never measured the
benefit: the bench signal was too strong to show it, and the flight had no comparison without it.

### Limits and traps

- **17 dBm is not the antenna power.** It is the input to the amplifier. Output is estimated at 26 to 27 dBm **(unproven)**.
- **There is little or no legal room left.** The guide lists 27 dBm ERP at up to 10% duty cycle for this band.
  A better transmit antenna also raises ERP. Confirm the current rules for Germany, including airborne use.
- **The control pin depends on the board revision.** V4.3 uses GPIO5 (`HAB_FEM_KCT8103L`), V4.2 uses GPIO46
  (`HAB_FEM_GC1109`). Check the silkscreen. The V4.2 setting has never been run on hardware.
- **The pin roles come from Meshtastic's driver**, not from Heltec's datasheet. Our evidence is the signal jump.
- **The receiver firmware does not drive the front-end.** That is fine on the current V3 base station, which has none.
  A V4 base station would probably receive poorly until the same fix is added **(unproven)**.
- **Never transmit without an antenna.** It can damage the amplifier.

## Radio link: what the flight showed

The last packet arrived from 133.6 km at 9,886 m altitude. Overall, 1,237 of 2,968 packets were received (42%).
This table is recomputed from `flight_clean.csv`:

| Time (Berlin) | Distance | Packets received | Median RSSI | Median SNR |
|---|---|---|---|---|
| 16:00-16:20 | 0-13 km | 97% | -78 dBm | 10.5 dB |
| 16:20-16:50 | 13-35 km | 68% | -103 dBm | -1.8 dB |
| 16:50-18:10 | 35-96 km | 13% | -116 dBm | -12.2 dB |
| 18:10-18:20 | 97-123 km | 71% | -100 dBm | 0.9 dB |
| 18:20-18:23 | 124-134 km | 6% | -118 dBm | -13.8 dB |

- **Moving the receiver gained about 16 dB.** The operator remembers walking to an open field and holding the receiver
  high overhead. The data shows a sudden jump at 18:10, from about -116 to -100 dBm, while the balloon was still moving
  away. For the next seven minutes 128 of 142 packets arrived (90%), at 96 to 115 km. The timing is matched from memory, not
  from notes, and we cannot separate the open field from the extra height.
- **The gain vanished just as suddenly at 18:17**, back to about -116 dBm. Lowering or moving the receiver would explain
  it **(unproven)**.
- **Much of the earlier loss was probably avoidable (unproven).** The balloon was closer from 16:50 to 18:10, yet only 13%
  of packets arrived.
- **SF9 was at its limit for most of the flight.** It needs roughly -12.5 dB SNR, which is where the median sat from
  16:50 to 18:10. SF10 to SF12 reach further but need longer gaps between packets to stay within the duty cycle.
- **The real send interval averaged 2.9 s**, not the 2.3 s assumed in the guide. That puts the duty cycle near 7.8%, not 9.8%.
- **We do not know how the flight ended.** The last packet is not proof of burst, landing or range limit.

## Hardware

- **V3 and V4 need different serial settings.** V4 needs `ARDUINO_USB_CDC_ON_BOOT=1`; V3 must not have it. With the wrong
  build, the board runs but prints nothing. V4 appears as `usbmodem`, V3 as `usbserial`.
- **Two V4 boards can be different revisions**, with different front-end chips and pins.
- **Two power pins work backwards.** Drive GPIO36 low to power the display and GPIO34 low to power the GPS.
- **An unpowered display confuses the I2C bus.** `oled.begin()` still succeeds and a scan finds all 126 addresses.
- **Battery sensing** needs GPIO37 high while reading, and a scale of 4.9, not the 2 we first guessed.
- **The battery plug is JST-SH1.25.** Common 2.0 mm PH plugs do not fit.
- **If flashing fails**, hold BOOT, tap RESET, release BOOT, then check the port name again because it usually changes.

## GPS

- **The chip was not the one in the spec.** We expected a Quectel L76K and got a CASIC AT6558R, which silently ignores
  Quectel commands. Its boot banner identified it.
- **Flight mode works through CASIC's own binary command.** It was confirmed on every received packet.
- **Every received packet had a 3D fix up to 9.9 km**, with 5 to 27 satellites. Behaviour above about 18 km is unknown.
- **The default serial buffer was too small.** Overflow looked like an antenna fault; 2048 bytes fixed it.
- **Do not trust `ANTENNA OPEN` on its own.** It also appeared on a board that later got a good fix.

## Battery and temperature

- **Voltage fell from 3,949 to 3,406 mV in 2 h 23 min**, close to empty for a LiPo. Cold is a likely cause, but normal
  discharge was not ruled out. A longer flight needs a cold test and probably a bigger battery.
- **Charging inflates the reading.** Only trust the percentage when USB is unplugged.
- **Voltage accuracy was never checked with a multimeter.** One cold start also produced a false high first reading, and
  the fix for it has not been retested from a cold start.
- **There is no real temperature sensor.** The -48 °C at the top comes from a weather model.

## Field operation and data

- **The first receiver design only worked at home.** It waited forever for one WiFi network. USB mode with everything on
  the laptop fixed that and worked for the flight.
- **USB mode depends on the forwarder script.** If `serial_to_mqtt.py` stops, data stops. The dashboard banner makes that
  visible but does not restart it. A sleeping laptop also stops it.
- **Offline maps must be viewed while online first.** Only tiles already viewed are cached.
- **Raw positions saved the flight data.** We could recompute every distance because the GPS coordinates were stored.
- **No GPS fix is stored as 0, 0.** The map then shows a point off West Africa and distances of about 6,000 km.
- **Grafana problems only showed up in a live Grafana.** Check the actual panels after every dashboard change.

## Ways of working

- **Test in layers:** packet format, fake receiver, full stack, real board, then real GPS.
- **Change one thing at a time when measuring.** We changed the front-end and power setting together, so the 60 dB can
  only be split by calculation.
- **"Transmit OK" only means the radio accepted the packet.** Confirm at the other end.
- **Git worktrees do not contain `config.h`.** Copy it in before building the receiver.

## Before the next flight

1. Set the real receiver position in `config.h`.
2. Write down antenna type, direction, receiver height and any changes during the flight.
3. Start in an open field with the receiver on a mast or tall pole, so nobody has to hold it up. Then improve the antenna.
4. Run a distance test with one change at a time, including boosted gain on and off.
5. Choose the spreading factor and send interval together, and build the duty-cycle limiter.
6. Add a real temperature sensor, check the battery with a multimeter and run a cold test.
7. Restart the forwarder automatically, keep the laptop awake and save raw serial output to a file.
8. Add a log on the tracker or a second receiver, so we know how the flight ends.
