# Cutdown & Pyro Outputs

LightHABTracker has **two pyro outputs** that can switch an external load (such as a nichrome cutdown wire or a pyro device) on command. One of these outputs also doubles as the built-in **remote cutdown**, which can be triggered over LoRa to release the payload from the balloon.

> ⚠️ **Safety first.** Pyro outputs are intended to fire cutdown devices and similar loads. Treat them as live at all times during testing. Read the [Safety & Legal](#safety--legal) section before connecting anything.

---

## Pyro Outputs

The board provides **two independent pyro channels**, each switched by an onboard MOSFET (low-side switch):

| Channel | Notes |
| --- | --- |
| **Pyro 1** | Also used as the default **cutdown** output. |
| **Pyro 2** | General-purpose pyro / switching output. |

- Each MOSFET supports **up to 3 A maximum**. Do not exceed this — size your load (e.g. nichrome wire length/gauge) so the current stays within limits.
- When a channel is fired, its output is driven on; when idle, it is off.
- The load is powered from the tracker's input supply, so make sure your battery / power source can deliver the current your load needs without dropping below the tracker's minimum operating voltage.

---

## Default Cutdown

The built-in cutdown feature uses **Pyro channel 1**. When a valid cutdown command is received, the tracker switches Pyro 1 on for about **10 seconds** (long enough to burn through a nichrome cutdown wire), then switches it off automatically.

Cutdown is **disabled by default**. You must enable it and set your own secret before it will respond to any command.

### How the remote command works

The cutdown command is sent **over LoRa** and is protected by a secret so that only you can trigger it:

- When cutdown is enabled, the tracker listens for incoming LoRa packets after each transmission.
- To trigger a cutdown, another LoRa APRS device sends a packet whose payload contains the token:

  ```
  <tracker-callsign>_<secret>
  ```

  For example, if the tracker's LoRa callsign is `TA2MUN-13` and the secret is `ABC123`, the command packet must contain:

  ```
  TA2MUN-13_ABC123
  ```

- The command is ignored if it comes from the tracker's own callsign, or if the packet is an internet-gated packet (contains `TCPIP` or `NOGATE`). This prevents accidental self-triggering and triggering by gated traffic.

Once a valid command is accepted, the tracker fires Pyro 1, increments its cutdown counter, and beacons a confirmation.

### Status feedback

- After a successful cutdown, the tracker sends a LoRa APRS status message: **`CUT DOWN EXECUTED`**.
- While cutdown is enabled, the tracker also appends a cutdown command counter (e.g. `CDC1`) to its LoRa beacon comment, so you can confirm from telemetry how many times the command has been received.

---

## Configuration

Cutdown is configured in the `cutDownConfig` block of the sketch:

```cpp
CutDownConfig cutDownConfig = {
  false,            // enabled  - set true to enable remote cutdown
  "ABC123"          // secret   - change this to your own secret (max 15 characters)
};
```

- **enabled** – set to `true` to turn on the remote cutdown feature. Leave `false` if you do not use cutdown.
- **secret** – choose your own secret string. Anyone who knows your callsign and this secret can trigger your cutdown, so keep it private.

> 💡 If you only want to use the pyro outputs manually from your own code (not the remote cutdown), you can leave `enabled` set to `false` and drive the pyro channels directly in the sketch.

---

## Safety & Legal

- ⚠️ **The pyro outputs can fire at any time when enabled.** Keep cutdown **disabled** while wiring, configuring, and bench-testing, and only enable it once everything is verified.
- ⚠️ **Never look into or stand over a connected cutdown device while testing.** Treat a connected nichrome/pyro load as live.
- ⚠️ **Respect the 3 A MOSFET limit.** An over-current load can damage the board or cause unexpected heating.
- ⚠️ **Test the secret command on the bench first**, with no live cutdown load attached, to confirm it triggers reliably before flight.
- ⚖️ **Releasing a payload from a balloon may be regulated** in your country (airspace, dropped objects, pyrotechnics). Make sure cutdown use complies with your local rules and your flight authorization.

---

## Support

If you have any questions or need support, please contact **support@lightaprs.com**.
