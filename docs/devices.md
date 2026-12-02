# Devices and measurements

Hardware and reported units: TRIGGER deliverable D7.7, *Low-cost wearables for
LongCLAVIS*, version 2v8, sections 3.3, 3.5–3.8 and 3.9 (Tables 4 and 6).
Specifications below describe components or reported fields, not validated
accuracy of the assembled devices in field conditions. ETL rules are defined in
[tidy cleaning](tidy-cleaning.md); corrections in [sensor corrections](sensor-corrections.md).

## Environmental: MyAir

| Tidy fields | Component | Reported unit | Documented specifications |
|---|---|---|---|
| `pm1`, `pm25`, `pm10` | [Plantower PMS7003](https://download.kamami.pl/p564008-PMS7003%20series%20data%20manua_English_V2.5.pdf) | µg/m³ | PM2.5: 0–500 µg/m³; resolution 1 µg/m³ |
| `pc03`, `pc05`, `pc1`, `pc25`, `pc5`, `pc10` | PMS7003 | particles/0.1 L | Counting efficiency: 50% at 0.3 µm; 98% at ≥0.5 µm |
| `temperature` | [Bosch BME280](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf) | °C | −40 to 85 °C; resolution 0.01 °C; accuracy ±0.5 °C in Table 6, ±1 °C in text |
| `humidity` | BME280 | % RH | 0–100%; accuracy ±3% RH; resolution 0.008% RH |
| `pressure` | BME280 | hPa | 300–1100 hPa; accuracy ±1 hPa; resolution 0.18 Pa |
| `uvb` | [GUVB-C31SM](http://www.roithner-laser.com/datasheets/pd/uv/guvb-c31sm.pdf) | UV index | 240–320 nm; reported index range 0–14; 16-bit output reported |
| `sound` | [ICS-43434](https://invensense.tdk.com/wp-content/uploads/2016/02/DS-000069-ICS-43434-v1.2.pdf) | dB | MEMS microphone; 24-bit I²S; sensitivity tolerance ±1 dB; overload point 120 dB SPL |
| `light` | [TCS3472](https://cdn-shop.adafruit.com/datasheets/TCS34725.pdf) | lux | RGB/clear photodiodes; 16-bit output; dynamic range 3,800,000:1 |

MyAir PM, UV and temperature/humidity/pressure are reported at one-minute
intervals. NO₂ and O₃ are not measured by the deployed MyAir configuration.
The report describes inter-device environmental testing, but does not provide
quantitative reference-instrument errors for all assembled-device measurements.
Internal heating, orientation and exposure of the enclosure remain relevant.

## Physiological: E400 smartwatch

| Fields | Reported unit / meaning |
|---|---|
| `bodytemp`, `skintemp` | °C |
| `step`, `cal` | Steps, calories burned (interval and calorie unit not specified) |
| `bphigh`, `bplow` | mmHg |
| `heartrate` | beats/min |
| `oxygens` | % |
| `breathrate` | breaths/min |
| `sleeprate` | Possible sleep-state field; mapping not verified |
| Sleep durations, `awake`, `insomnia`, `fallsleepefficiency` | minutes as reported in D7.7; exact semantics may differ |
| `sleepquality` | ordinal 1–5, 5 best |
| ECG waveform | amplitude (integer); manual acquisition |

Components listed in Table 6: TYHX3220 ECG chip; GH3220 + SFH2201 blood-oxygen
chip; ROHM KXTJ3-1057 accelerometer; GR5515 CPU. Section 3.7.5.2 describes
an NTC thermistor in contact with the skin, amplification, ADC and algorithmic
compensation/data fusion. No independent core-temperature sensor, conversion
function or clinical accuracy is documented. Treat `bodytemp` as a likely
algorithmic estimate, not a validated core-temperature measurement;
`skintemp` is the primary temperature measurement of interest.

The report mentions a daily step-counter reset, but does not establish whether
exported `step` is cumulative or interval-based. Its `sleepState` codes are
0 = light sleep, 1 = deep sleep, 2 = awake; correspondence to raw `sleeprate`
(codes 0–4) is unresolved. Sleep episode timing and nap inclusion are unspecified.
No quantitative clinical validation of the E400 derived parameters is provided.

## Berry finger pulse oximeter and smartphone

| Source | Parameter | Reported specification |
|---|---|---|
| Berry | SpO₂ | 35–100%; accuracy ±2% at 80–100%, ±3% at 70–79% |
| Berry | Pulse rate | 25–250 bpm; accuracy ±2 bpm; resolution 1 bpm |
| Berry | PPG waveform | Integer amplitude; manual acquisition |
| Smartphone | GPS longitude, latitude | Degrees |
| Smartphone | GPS accuracy | Metres; typical 3–10 m under open sky, not a guaranteed bound |

Berry specifications do not apply to the E400. ECG and PPG waveform processing
is outside the current SQL ETL. GPS sampling frequency is not specified.

## Acquisition

MyAir and smartwatch collect automatically at 1- or 5-minute intervals according
to the report, with local storage described as up to 24 h. Daily manual Bluetooth
sync through the smartphone gateway uploads data to the server. ECG and finger
PPG/oximetry are described as daily manual acquisitions. Actual data availability
and upload delays must be assessed from observations rather than assumed.
