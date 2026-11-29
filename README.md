# McTimer
my watering timer system

# Moisture and cycle watering timer (ESP32-S3)

Waters up to four zones. Each zone has its own moisture probe and valve. A zone
opens at a low moisture percentage, waters in short pulses with soak time between,
stops at a higher percentage, and keeps overhead watering out of harsh sun. Any zone can
use four set times or a repeating cycle instead. Everything is set from a phone browser.

## Parts

You have or are getting:

- 1 Waveshare ESP32-S3 Mini, ESP32-S3FH4R2 (the pack has 2 spares)
- 2 packs of Gikfun EK1940 capacitive moisture sensors (2 per pack, 4 needed)
- 1 ELEGOO 4-channel 5 V relay module
- 1 VEML7700 light sensor. Use only one: they share one fixed address.
- Optional: 1 LTR390 UV sensor breakout. **The VEML7700 cannot measure UV.**

Also needed:

- 4 **normally closed** solenoid valves, so a power failure shuts off the water
- Fused low-voltage supply matching the valves (usually 12 V DC or 24 V AC)
- 5 V supply, 2 A, for the ESP32 and relays
- 4 resistors of 1 M ohm (unplugged-probe detection)
- 4 resistors of 10 k ohm (keep relays off during startup)
- For DC valves only: 4 diodes such as 1N4007, one across each coil, stripe to +

## Wiring

Work with all power off. Match the labels printed on your boards.

| Connect | To ESP32-S3 |
|---------|-------------|
| Probe 1 AOUT | GPIO 1 |
| Probe 2 AOUT | GPIO 2 |
| Probe 3 AOUT | GPIO 4 |
| Probe 4 AOUT | GPIO 5 |
| VEML7700 SDA (and LTR390 SDA) | GPIO 8 |
| VEML7700 SCL (and LTR390 SCL) | GPIO 9 |
| Relay IN1, IN2, IN3, IN4 | GPIO 10, 11, 12, 13 |
| All probe VCC, VEML7700 VCC, LTR390 VIN | **3V3**, not 5 V |
| All probe GND, VEML7700 GND, LTR390 GND | GND |
| 5 V supply + and - | 5V and GND |

- Fit a 1 M resistor from each AOUT to GND, at the ESP32. Without it, an unplugged
  probe may read as a believable percentage.
- Fit a 10 k resistor from each relay input to 3V3.
- Do not connect the 5 V supply and USB at the same time unless you have checked
  that your board allows it.

### Relay module: 3.3 V signals

The ELEGOO module is made for 5 V logic. Do not let 5 V reach an ESP32 pin.

1. Remove the JD-VCC/VCC jumper.
2. JD-VCC to the 5 V supply. The relay GND to supply ground.
3. VCC to ESP32 **3V3**.

Some modules switch weakly this way. Test every relay repeatedly, valves
unpowered. If any fails to click or release, put a 3.3 V-compatible driver such as
a ULN2803 between the ESP32 and the module, with VCC at 5 V. That inverts the
signal: set `RELAY_ON_LEVEL` to 1 and move the 10 k resistors to GND.

### Valves

Supply -> fuse -> relay COM, relay NO -> valve -> supply return. Size the supply
for all valves open at once. Keep valve power away from the sensor wiring.

### Outdoors

Put the electronics in a weatherproof box. Seal the probe's top edge and circuit:
only the part below its line may get wet. Keep probe wires short (a meter or so).
Mount the light and UV sensors in the same sun as the plants: for a greenhouse,
inside it. Many clear covers and greenhouse panels block UV, so a UV sensor behind
one reads low. Lux still has to be low as well.

## Install

1. Edit `WateringTimer/config.h`: Wi-Fi, page password and time zone.
2. In Arduino IDE, install "esp32 by Espressif Systems" in Boards Manager.
3. Open `WateringTimer/WateringTimer.ino`. Select the Waveshare ESP32-S3-Zero board
   (or "ESP32S3 Dev Module") and set **USB CDC On Boot: Enabled**, 4 MB flash.
4. Hold BOOT while plugging in USB, then upload. Press reset afterwards.
5. Serial Monitor at 115200 shows the page address. Log in as `admin`. Without
   Wi-Fi, join the `WateringTimer` hotspot and open http://192.168.4.1/.

**Test with the water and valve supply off first.** Run each zone and check that
the right relay turns on and off.

## Calibrate each probe (required)

On the page, open Calibrate probe for the zone:

1. Clean, dry probe in air. Wait 15 seconds, press Set dry.
2. Probe in water up to its line. Wait 15 seconds, press Set wet.

A zone will not water by moisture until both are set. Percent here is a scale
between your dry and wet points, not true soil water content. Put the probe in the
soil, note the reading when the plant needs water and after a good soak, and use
those as your start and stop percentages. Soil types differ.

## Starting settings

| Setting | Default | Meaning |
|---------|---------|---------|
| Start / stop | 35% / 55% | Begin and end watering |
| Water / wait | 1 min / 15 min | Pulse, then soak before checking again |
| Daily limit | 10 min | Most automatic watering for that zone per day |
| Window | 00:00 to 00:00 | Hours it may water (this means all day) |
| Watering type | Overhead | Overhead or drip / soaker hose, per zone |
| Overhead hours | 18:00 to 21:00 | The only hours overhead zones water automatically |
| Too harsh above | 30,000 lux | Resumes below 24,000 lux |
| Max UV index | 3.0 | Resumes below 2.4. Used once "UV sensor fitted" is ticked |

Full sun is roughly 100,000 lux and an overcast day often 1,000 to 25,000. Watch
the live reading and adjust. Night is dark, so it counts as gentle light: limit
the window (for example 05:00 to 10:00) if you do not want watering at night.

## Set times

Set "Water by" to **set times** for up to four waterings per zone. Each has its own
start, length, days, and any mix of these options:

| Option | Effect |
|--------|--------|
| (none ticked) | Waters at its time (overhead: at the next allowed evening) |
| Skip unless dry | Waters only if moisture is at or below Start %, and ends early at Stop % |
| Water extra when dry | After this time and until the next one, adds pulses when the soil is dry, using the Cycle and Daily limit settings |

**Drip or overhead:** set "Watering type" for each zone.

- **Drip / soaker hose:** sun and evening hours never apply.
- **Overhead:** all automatic watering waits for the overhead hours *and* for lux (and
  UV, if fitted) to be low enough. It starts as soon as both are true, and stops
  at the end of those hours. Dry soil does not change this. Run now is
  refused only while the sun is harsh, so it works on a dull morning.

How set times wait:

- A drip time held up (by drought rules or the probe) starts up to 4 hours late. An
  overhead time waits up to 24 hours, so a 06:00 time runs that evening.
- An interrupted time resumes with the time left, and gives up 4 hours plus its
  length after it began. Overhead watering still running at 21:00 loses the rest.
- Allow enough evening for all of a zone's overhead times.
- Times in the same zone never overlap: the later one waits its turn.
- After a power cut, a missed time still runs if within its waiting time above. One cut off partway
  does not restart.
- Editing a zone, or pausing, drops any time that is running or waiting. Stop ends
  a running one.
- Skip unless dry needs a working, calibrated probe.
- The daily limit covers extra watering only. The drought allowance covers it all.

## Drought restrictions

Turn them on and off from the top of the page; set the rules once under
"Restriction rules" to match your local ones. They override every zone's own settings
but do not change them.

- **Allowed days, odd/even dates and hours** (default Wed and Sat, 20:00 to 08:00).
  They go by the calendar date, so an overnight period needs both days ticked to
  run through midnight.
- **Daily minutes per zone** (default 5; 0 = no watering). Counts moisture, schedule
  and manual watering, in 30-second blocks, and survives restarts.
- **Manual runs** are restricted too unless you untick that.
- With restrictions on and the clock not set, automatic watering stays off, and so
  do manual runs if they are restricted.
- If restrictions and a zone's own window never overlap, that zone never waters.

The timer does not look up local rules. Check and enter them yourself.

## Behavior to know

- Automatic watering starts off, and needs the clock (internet or phone).
- Unplugged, uncalibrated or out-of-range probe: that zone does not water.
- Light sensor failed: the page says so, and harsh sun is assumed from 9:00 to
  20:00. The same applies if a UV sensor is ticked as fitted and stops responding.
- Unticking "Protect overhead zones from sun" removes every sun and evening limit.
- Drought hours can clash with overhead hours. With both defaults, overhead zones can
  water only from 20:00 to 21:00 on allowed days.
- Sun turning harsh stops a pulse. Light is averaged over 30 to 60 seconds.
- A probe pulled out of the soil reads dry. The daily limit is what stops flooding,
  so set it to an amount that is safe. It counts whole pulses, even ones cut short,
  and survives restarts. Manual runs do not count toward this one (they do count
  toward the drought allowance).
- A valve open for 4 hours straight is forced shut (`MAX_OPEN_SECONDS`).
- "Stop all" also pauses automatic watering until you resume, even across restarts.
- The page uses plain HTTP. Keep it on your home network; do not port-forward it.
- Software cannot close a stuck valve or welded relay. Where a leak could do
  damage, add a manual shutoff or a separate flow limiter.

## Tests

    powershell -ExecutionPolicy Bypass -File tests\run-tests.ps1

