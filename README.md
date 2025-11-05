# DIY CO₂ Monitor (Home Assistant + ESPHome) — Markdown Guide

## 1) Pick the right sensor (NDIR only)
Use an **NDIR** CO₂ sensor. Avoid generic “air quality” gas sensors (e.g., MQ-135) for CO₂.

**Good choices**
- **Sensirion SCD41/SCD40** — I²C, tiny, low power, 400–5000 ppm  
- **Sensirion SCD30** — I²C, stable, well-documented  
- **Senseair S8** — UART, robust, widely used

Optional companions: **BME280/BME680** (temp/humidity), **0.96" OLED SSD1306** (display).

---

## 2) Bill of materials (per unit)
- 1× **ESP32 dev board** (e.g., ESP32-DevKitC)  
- 1× **CO₂ sensor** (SCD41 recommended)  
- (Optional) 1× **BME280/BME680**  
- (Optional) 1× **0.96" I²C OLED (SSD1306)**  
- Dupont wires, breadboard or headers  
- **USB-C/5 V** supply (~1 A)  
- Ventilated **enclosure**

---

## 3) Wiring
**For I²C sensors (SCD41/SCD30/BME280) and OLED:**

- **3.3 V** → VCC  
- **GND** → GND  
- **SDA** → ESP32 **GPIO 21**  
- **SCL** → ESP32 **GPIO 22**

**For Senseair S8 (UART):**
- VCC 5 V (check your module), GND  
- **TX/RX** → any ESP32 UART pins (e.g., GPIO 16/17)

---

## 4) Easiest firmware: ESPHome (great with Home Assistant)
1. Install ESPHome (via Home Assistant add-on or CLI).  
2. Flash the ESP32 once via USB; afterwards use OTA.

**Minimal ESPHome config (SCD4x + optional OLED):**
```yaml
esphome:
  name: co2-lounge

esp32:
  board: esp32dev

logger:
api:
ota:
wifi:
  ssid: "YOUR_WIFI"
  password: "YOUR_PASS"

i2c:
  sda: 21
  scl: 22
  scan: true

sensor:
  - platform: scd4x
    id: scd
    co2:
      name: "Lounge CO2"
    temperature:
      name: "Lounge Temperature"
    humidity:
      name: "Lounge Humidity"
    update_interval: 15s
    automatic_self_calibration: true  # See calibration notes

# Optional OLED display
font:
  - file: "arial.ttf"
    id: font1
    size: 14

display:
  - platform: ssd1306_i2c
    model: "SSD1306 128x64"
    address: 0x3C
    lambda: |-
      it.printf(0, 0, id(font1), "CO2: %.0f ppm", id(scd).co2->state);
      it.printf(0, 18, id(font1), "T: %.1f C", id(scd).temperature->state);
      it.printf(0, 36, id(font1), "RH: %.0f %%", id(scd).humidity->state);
```

**Notes**
- For **SCD30**, change to `platform: scd30`.  
- For **Senseair S8**, use the UART platform in ESPHome.

After flashing, add the device in **Home Assistant → Settings → Devices & Services → ESPHome**.

---

## 5) Calibration & accuracy
- **Warm-up:** Let a new sensor run for a few hours.  
- **ABC (automatic baseline correction):** Keep enabled **only if** the room regularly reaches outdoor-fresh air (~420 ppm). Otherwise **disable ABC** and do manual calibration periodically.  
- **Manual “outdoor” reference (no gas cylinder):**
  1. Place sensor outdoors at **dawn** away from people for 15–20 min.  
  2. Trigger the sensor’s **forced calibration** / **set baseline** at that moment (ESPHome exposes actions; S8 uses UART command).  
- **Sanity checks:**  
  - Gentle breath on sensor → spike >2000 ppm; decay back to baseline.  
  - Two units side-by-side should track within spec (±30–50 ppm + 3–5%).

---

## 6) Enclosure & airflow
- Add **vent slots** (low and high) for passive airflow.  
- Keep sensor **thermally isolated** from the ESP32 regulator/display (use standoffs or a separate “sensor bay”).  
- Optional: small 25–30 mm fan at low PWM for mixing in still air.

---

## 7) Power & portability
- **USB/mains** is simplest.  
- **Battery option:** single 18650 + TP4056 charger + 3.3 V buck.  
  - Extend life via larger `update_interval` and ESPHome **deep sleep**.  
  - Follow basic Li-ion safety.

---

## 8) Placement & use
- Height: **0.8–1.5 m** (breathing zone).  
- Avoid direct sun, open windows, HVAC vents, and direct exhalation.  
- Coverage guideline: ~**1 unit per 50–100 m²**.  
- Thresholds: **<800 ppm good**, **800–1200 ppm fair**, **>1200 ppm ventilate**, **>1500–2000 ppm act**.

---

## 9) Budget (rough, per unit)
- ESP32: **€6–12**  
- SCD41: **€35–55** (SCD30: €40–60; S8: €20–35)  
- OLED: **€3–6**  
- Misc/enclosure: **€5–10**  
**Total:** ~**€45–80**

---

## 10) Troubleshooting
- **Persistently high readings with windows open:** Disable ABC, perform outdoor manual calibration.  
- **Drift over months:** Re-run outdoor reference; dust sensor area.  
- **I²C device not detected:** Use **3.3 V** (not 5 V), check pull-ups (often on modules), confirm addresses with `i2c: scan: true`.  
- **Noisy temp/humidity:** Physically separate sensor from heat sources; average or increase update interval.

---

## 11) Variants (quick notes)
- **SCD30**: Larger, rock-solid; same I²C wiring; use `platform: scd30`.  
- **Senseair S8**: UART; 5 V power; excellent for wall-mains units.

---

## 12) Next steps
- Want **deep-sleep battery mode**, **manual calibration buttons**, or a **nicer on-device UI**? Tell me your sensor choice (SCD41/SCD30/S8) and I’ll drop in the exact ESPHome YAML blocks.
