# Landing Prediction

LightHABTracker can predict where your balloon's payload will land and beacon those coordinates **while it is still in the air**, so your recovery team can head toward the landing site before the tracker drops below the horizon and goes silent.

---

## How it works

The predictor works in two stages over the course of a flight:

1. **On the way up (ascent) – building a wind profile.**
   As the balloon climbs from the ground up to ~16404 ft (~5 km), the tracker measures how the wind is pushing it sideways at each altitude. It stores this drift into ~50 m altitude bins, building a profile of the wind column the payload just flew through.

2. **On the way down (descent) – predicting the landing.**
   Once the balloon bursts and starts descending back below ~5 km, the tracker replays that stored wind profile against the payload's current descent rate. It works out, layer by layer, how far the wind will carry the payload as it falls, and produces a predicted landing point.

Because the air the payload descends through is roughly the same air it climbed through, the wind profile recorded during ascent is a good model for the descent — which is what makes the prediction possible without internet weather data.

---

## When predictions start

Predictions are produced and beaconed when **all** of the following are true:

- The flight phase is **DESCENDING**, and
- The payload is **below ~16404 ft (~5 km)**, and
- Enough wind data was collected during ascent for the predictor to have a result.

This timing is deliberate: the tracker sends the prediction while it is still high enough to be heard by a gateway, giving recovery teams coordinates early — before the signal is lost near the ground.

---

## Target elevations

Rather than predicting only the final touchdown, the tracker predicts the landing point as seen from several **target elevations** as it descends. The predictions are refined as the payload falls and more recent descent data is available.

The default targets (in feet) are:

```cpp
uint16_t targets[LP_NUM_TARGETS] = {13000, 10000, 6500, 3300};
```

You can change these values in the sketch's `setup()` to suit your typical flight profile. There are `LP_NUM_TARGETS` (4) targets.

---

## How the prediction appears in APRS

Predictions are transmitted over LoRa as an **APRS status message**. Each entry is tagged with its target elevation (`L<altitude>`) followed by the predicted latitude/longitude, for example:

```
L13000:39.0750,30.4475 V-16.4
```

- `L13000` – prediction as seen from the 13000 ft target.
- `39.0750,30.4475` – predicted landing latitude, longitude.
- `V-16.4` – current descent rate (negative = descending).

Multiple targets may be reported together:

```
L13000:39.08,30.45 L10000:39.07,30.44 L6500:39.06,30.43
```

---

## Configuration

Landing prediction is controlled by the `predictLanding` flag in `flightConfig`:

```cpp
FlightConfig flightConfig = {
  10000,            // altitudeCheckInterval
  true,             // useBarometricAltitudeNoGPSFix
  100.0f,           // deltaAscDescTrigger
  true              // predictLanding  <-- set false to disable
};
```

- **predictLanding = true** – enable landing prediction (default).
- **predictLanding = false** – disable it; no prediction beacons are sent.

---

## Notes

- The landing predictor uses about **1.1 KB of RAM** (a 100-bin wind profile plus prediction state).
- Prediction quality depends on collecting a good wind profile during ascent, so a clean GPS track on the way up gives the best results.
- Predictions are an estimate to guide recovery — always combine them with the tracker's live position reports as the payload nears the ground.

---

## Support

If you have any questions or need support, please contact **support@lightaprs.com**.
