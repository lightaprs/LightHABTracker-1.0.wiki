# Frequently Asked Questions

## General

### What is LightHABTracker?
LightHABTracker is a small, lightweight, open source dual-band APRS tracker designed for High Altitude Balloon (HAB) flights. It reports location, altitude, temperature, humidity and pressure over **LoRa APRS (UHF)** and **AFSK APRS (VHF)**, and includes flight-phase detection, landing prediction, a cutdown output, and buzzer/flash-LED recovery aids.

### What can I track with it?
Weather balloons, model rockets, RC aircraft, and just about anything else that flies. It is optimized for full-size High Altitude Balloon (HAB) flights and is **not intended for pico balloons** — it is too heavy for them. It can also be used as a general-purpose APRS tracker.

### Do I need an amateur (ham) radio license?
Yes. LightHABTracker uses the amateur 2 meter (VHF) band for AFSK APRS, which requires an amateur radio license to operate. For the LoRa radio it depends on which hardware variant you have:

- **433 MHz variant** (E22-400M22S / SX1268): 70 cm is an amateur band. A license may also be required for LoRa if 433 MHz is not an ISM band in your country.
- **868/915/923 MHz variant** (E22-900M22S / SX1262): these are license-free SRD / ISM bands in most countries, but they come with **power and duty-cycle limits that apply regardless of license**. For example, in Europe 869.400–869.650 MHz allows max 500 mW ERP and 10 % duty cycle, while 868.000–868.600 MHz allows only 25 mW ERP and 1 % — and 868 MHz is **not** an amateur band there, so a ham license does not raise those limits. In the US, 902–928 MHz is both an ISM band and the 33 cm amateur band, so a licensed operator may run more power under Part 97.

Either way you still need the license for the VHF side, and you must put a valid callsign in every packet. **Always check your local regulations before flying.**

### Which LoRa frequency should I use on the 868/915/923 MHz variant?
There is no single worldwide LoRa APRS channel in this band like 433.775 MHz. The `hab-tracking-lora-afsk-aprs_868_915_923` sketch defaults to **915.000 MHz**, the "US" LoRa APRS channel used by the [CA2RXU LoRa APRS tracker / iGate firmware](https://github.com/richonguzman/LoRa_APRS_iGate), with the same SF12 / 125 kHz / CR 4:5 settings as 433.775 MHz. In Europe use **869.525 MHz** (869.400–869.650 MHz sub-band, 500 mW ERP / 10 % duty cycle); in Asia / Oceania **923.000 MHz** is a common choice (920–925 MHz in many countries). Whatever you pick, your own LoRa receiver or iGate must listen on the same frequency with the same settings.


### Is it open source?
Yes. Both the hardware concept and the firmware are open source, so you can customize the sketch and add your own sensors.

---

## Batteries & Power

### Which batteries do you recommend?
**Energizer Ultimate Lithium (AA / L91).** (https://energizer.com/batteries/energizer-ultimate-lithium-batteries/) This is the recommended battery for almost every flight. They operate reliably down to **-40 °C / -40 °F**, which is critical because temperatures in the stratosphere routinely drop well below freezing. They are also much lighter than alkaline cells and do not leak.

The board has a **3 x AA** holder. Avoid standard alkaline batteries: they lose most of their capacity in the cold and can fail mid-flight.

### How is the tracker powered?
- **3 x AA battery holder** (Energizer Ultimate Lithium recommended), or
- **VBat pin** from an external source such as a solar panel / super capacitor setup, or
- **USB (Type-C)** while on the bench for programming and testing.

Input voltage range is **2.7 V (min) – 16 V (max)**.

### Does it have a low-power / battery-saving mode?
Yes. The firmware monitors battery voltage. When the battery drops below the low-power threshold and the balloon has landed, beacon intervals are stretched (up to ~30 minutes) and the GPS is put into standby to conserve power for recovery. Below the minimum operating voltage the tracker sleeps until the voltage recovers.

### Can I use a solar panel?
Yes. You can feed a solar panel / super-capacitor setup into the VBat pin, which is a useful option for long-duration flights where you want to reduce battery weight.

---

## Antennas

### Are antennas included?
No. The board has **SMA Female** connectors for both bands, so you can attach any antenna you like (tuned for ~144 MHz VHF and ~433 MHz UHF). Antennas are **not included**.

**Important:** Always attach an antenna before transmitting. A radio module can be damaged when transmitting without an antenna, because the power has nowhere to go.

---

## Radio & APRS

### Can both radios transmit at the same time?
No. The board carries two radio modules (LoRa UHF and AFSK VHF), but they **transmit one at a time**, each on its own configurable schedule. You can also enable or disable each radio independently in the sketch.

### What frequency should I use for AFSK APRS?
The APRS frequency depends on your region. Common values:
- **144.800 MHz** – Europe / most of the world
- **144.390 MHz** – North America
- **145.175 MHz** – Australia
- **144.640 MHz** – Japan

Set this in the sketch and make sure it is legal in your country.

### How do I see my tracker on a map?
Once your packets are received by an APRS iGate (AFSK) or a LoRa APRS iGate (LoRa) and forwarded to the internet, you can follow your callsign on [aprs.fi](https://aprs.fi). For LoRa, you need a LoRa APRS gateway in range or another LoRa receiver.

### Do I need to set a callsign?
Yes. Set your **callsign** and **SSID** in both `afskConfig` (VHF) and `loraConfig` (UHF) before flying. Transmitting on the amateur bands without a valid callsign is not permitted.

---

## GPS

### Which GPS module does it use?
LightHABTracker uses the **[Quectel L96](https://www.quectel.com/product/gnss-l96/)**, a multi-GNSS receiver with an **embedded patch antenna** — so you do **not** need to attach a separate GPS antenna (only the two radio antennas). Highlights relevant to HAB flights:

- **Multi-constellation:** GPS, GLONASS, BeiDou, Galileo and QZSS, receiving up to three systems concurrently for faster fixes and better coverage.
- **High sensitivity:** −165 dBm tracking / −148 dBm acquisition.
- **Built-in LNA:** an integrated low-noise amplifier boosts weak satellite signals for faster acquisition and a quicker first fix, even with the small embedded antenna.
- **Balloon mode:** supports altitudes up to **80 km** (enabled automatically by the firmware — see below).
- **Wide temperature range:** −40 °C to +85 °C, suited to the cold of the stratosphere.

### Why isn't my tracker getting a GPS fix?
- Make sure it has a clear view of the sky (a cold start outdoors can take several minutes).
- The GPS antenna is built into the board, so keep that side facing the sky with nothing metallic on top of it.
- Indoors or under cover, GPS will usually not lock.

The status LED blinks while searching and stops blinking once a fix is acquired.

### Will the GPS work at high altitude?
Yes. The firmware automatically puts the GPS into **high altitude balloon mode** at startup, so it keeps reporting above the standard ~18 km civilian limit, up to roughly **80 km**.

<img width="383" height="207" alt="TA2MUN-8-balloon_100000_feet" src="https://github.com/user-attachments/assets/446f5f51-19dd-4e0b-a3a8-8ba5b614ab7d" />


---

## Flight Features

### How does the tracker know which flight phase it is in?
It tracks altitude over time (using short and long moving averages) and automatically steps through the flight phases, adjusting beacon intervals accordingly — more frequent while flying, less frequent on the ground to save battery.

### What does the `FS:` value in my telemetry mean?
Every LoRa beacon includes a flight-status tag (`FS:`) in its comment so you can see the current phase on the map. The values are:

| Value | Phase | Meaning |
| --- | --- | --- |
| `FS:-1` | Initializing | Just powered on, still collecting altitude samples before launch detection arms. |
| `FS:0` | Ready to Launch | Launch altitude captured, waiting for ascent. |
| `FS:1` | Ascending | Climbing toward burst. |
| `FS:2` | Descending | Past burst, falling (landing prediction becomes active). |
| `FS:3` | Landed | On the ground; beacons slow down and recovery aids can activate. |

Seeing `FS:-1` right after power-on is normal — it changes to `FS:0` once enough GPS altitude samples have been collected.

### What is the landing prediction feature?
During ascent the tracker records a wind profile, then during descent it uses that profile to estimate where the payload will land and beacons the coordinates early — while it can still be heard — so recovery teams can get moving sooner. See the **[Landing Prediction](Landing-Prediction)** page for how it works and how to configure it.

### What are the buzzer and flash LED for?
They are recovery aids. After landing, the tracker can sound the buzzer and blink the flash LED to help you locate the payload on the ground. To save battery, the flash LED can be configured to only blink at night and below a set altitude.

**Warning:** The onboard Flash LED is **very bright**. Avoid looking directly into it or placing it against skin while testing, and keep it pointed away from your eyes and others'.

### What is the cutdown feature?
The board has two pyro outputs (each MOSFET rated for max 3 A), and the default **remote cutdown** uses pyro channel 1. It is triggered by a secret-protected command sent over LoRa, letting you release the payload from the balloon on command. Cutdown is disabled by default. See the **[Cutdown & Pyro Outputs](Cutdown-&-Pyro-Outputs)** page for full setup, the command format, and safety notes.

---

## Sensors & Customization

### What sensor is on board?
A **BME280**, which provides temperature, humidity and barometric pressure. The barometric reading is also used as an altitude fallback if there is no GPS fix.

### Can I add my own sensors?
Yes. The board exposes **I2C** and analog pins, so you can add additional sensors and report their data in your beacons by editing the sketch.

---

## Support

If you have any questions or need support, please contact **support@lightaprs.com**.
