# ADMIRE smart insole: ADC noise and calibration

A smart insole with an ESP32, 8 FSR pressure sensors and a live web dashboard. This page covers how noisy the ESP32's ADC really is, what we measured, how to calibrate the sensors, and why we kept the hardware as it is.

---

## Contents

1. [The insole](#1-the-insole)
2. [The question](#2-the-question)
3. [Background](#3-background)
4. [Experiments](#4-experiments)
5. [Results](#5-results)
6. [Is a recording good enough?](#6-is-a-recording-good-enough)
7. [What went wrong with the force machine](#7-what-went-wrong-with-the-force-machine)
8. [How to calibrate](#8-how-to-calibrate)
9. [Do we need new hardware?](#9-do-we-need-new-hardware)
10. [References](#10-references)
11. [Checklist for the next teacher session](#11-checklist-for-the-next-teacher-session)

---

## 1. The insole

The ADMIRE insole measures the pressure under the foot with 8 FSRs (force sensitive resistors) connected to an ESP32. Each FSR sits in a voltage divider. The data goes over WiFi and WebSocket to a live dashboard with a 3D foot.

Hardware and firmware:
- ESP32 (dual-core, FreeRTOS)
- 8× FSR sensors in insole form factor
- One voltage divider per FSR (reference resistor ~47 kΩ)
- 16-sample oversampling (ADC1 pins GPIO 32–39)
- WiFiManager + WebSocket + PROGMEM HTML dashboard

> **Important:** the FSRs must be on ADC1 pins (GPIO 32–39). ADC2 doesn't work on the ESP32 while WiFi is on.

---

## 2. The question

Is the ESP32's built-in ADC good enough to calibrate the FSRs, or do we need an external one such as the ADS1115?

We made 8 recordings under different conditions to find out.

---

## 3. Background

### ADC code
An ADC turns a voltage into a whole number called a code. The ESP32 has a 12-bit ADC, so its codes go from 0 to 4095. One step (1 LSB) is about 0.8 mV. Through the voltage divider, that is roughly 58 Ω of resistance near the 38–47 kΩ operating range.

The ADC can only give whole numbers, so it can't say "2047.6". This is called quantisation.

### Non-linearity
On an ideal ADC, every step is the same size. On the ESP32 some steps are wider than others, so the same change in force can give a different jump in the ADC depending on where you are in the voltage range. It is worst in the bottom 10% and top 10% of the range. The `esp_adc_cal` library corrects part of it.

### Effective number of bits (ENOB)
ENOB is the IEEE 1057 measure of how good an ADC is in practice:

```
ENOB = (SINAD − 1.76) / 6.02
```

The ESP32's 12-bit ADC has an ENOB of about 9–10 bits.

### Noise metrics

| Metric | Formula | What it tells you | Sensitive to outliers? |
|---|---|---|---|
| Std dev (σ) | √(mean of squared deviations) | Overall spread | Yes, it amplifies them |
| CV (%) | σ / mean × 100 | Noise relative to the mean | Yes |
| MAD | median(\|x − median(x)\|) | How far a typical sample is from the median | No |
| Peak-to-peak | max − min | The biggest swing | Very |

If `std ≈ MAD`, the data is clean. If `std >> MAD` (5× for example), a drift or a spike is pushing the std up.

### Why the std dev can be below 1 LSB (58 Ω)
A very stable signal only switches between 2 neighbouring codes, for example 38,808 and 38,866 Ω. Most readings are identical, so the std dev is much smaller than one step. The ADC still can't see anything smaller than a step.

- std dev ≪ 1 LSB: the signal uses 1–2 codes and is very stable
- std dev ≈ 1–2 LSB: normal, a few codes of variation
- std dev ≫ 1 LSB: there is real noise or a physical change

### FSR creep
Under a constant load, the resistance of an FSR slowly drifts as the polymer relaxes. This is called creep. It is worse at very light forces (high resistance), because the contact layer hasn't fully settled, and very small at moderate force (10–25 kΩ). In the data you see `std >> MAD` and a steady drift in one direction across the four quarters of the recording.

### Choosing the reference resistor
You get the best ADC resolution when the reference resistor (R_ref) is the geometric mean of the FSR range you expect:

```
R_ref = √(R_min × R_max)
```

For an FSR range of 10 kΩ–60 kΩ, R_ref = √(10k × 60k) ≈ 24.5 kΩ. A 22 kΩ or 27 kΩ resistor would use more of the voltage range than our 47 kΩ.

> The Ω values we read are not the true ones, because the ADC has a constant offset (47 kΩ reads as ~38,748 Ω). This doesn't hurt the calibration: the offset is always the same, so the calibration curve includes it.

---

## 4. Experiments

### Recording 1: FSR under stable force, no oversampling
- **Channel:** FSR7
- **Condition:** Stable force, no oversampling
- **Mean:** 59,181 Ω | **Std:** 1,119 Ω | **CV:** 1.89% | **Jumps >1kΩ:** 36.5%

### Recording 2: FSR under heavier stable force, 8-sample oversampling
- **Channel:** FSR7
- **Condition:** Heavier force, 8-sample average
- **Mean:** 48,203 Ω | **Std:** 699 Ω | **CV:** 1.45% | **Jumps >1kΩ:** 27.7%

### Recording 3: FSR with fluctuating force machine, 16-sample oversampling
- **Channel:** FSR7
- **Condition:** Force machine (unstable), 16-sample average
- **Mean:** 45,344 Ω | **Std:** 747 Ω | **CV:** 1.65% | **Jumps >1kΩ:** 20.8%

### Recording 4: Fixed 47 kΩ resistor (ADC baseline)
- **Channel:** FSR1
- **Condition:** Precision fixed resistor with nothing mechanical involved, so this is pure ADC noise
- **Mean:** 38,748 Ω | **Std:** 160 Ω | **CV:** 0.41% | **Jumps >1kΩ:** 0.0%
- This is the ADC noise floor

### Recording 5: 47 kΩ resistor + FSR stable force (pen + books)
- **Channel:** FSR1 (47kΩ), FSR4 (FSR)
- **Condition:** Fixed resistor + FSR with dead weight applied
- **FSR1:** Std 114 Ω, CV 0.30% | **FSR4:** Std 59 Ω, CV 0.28%, MAD 19 Ω

### Recording 6: 47 kΩ resistor + FSR moderate load
- **Channels:** FSR7 (47kΩ), FSR8 (FSR)
- **FSR7:** Std 57 Ω, CV 0.148% | **FSR8:** Std 61 Ω, CV 0.507%, MAD 12 Ω
- FSR8 had a creep bump (~250 samples, ~200 Ω above baseline). The std/MAD ratio of 5× points to one drift event, not random noise

### Recording 7: 47 kΩ resistor + FSR lighter load
- **Channels:** FSR7 (47kΩ), FSR8 (FSR)
- **FSR7:** Std 57 Ω, CV 0.148% | **FSR8:** Std 23 Ω, CV 0.127%, MAD 19 Ω
- Best FSR recording: std ≈ MAD, only 3–4 codes used, zero jumps

### Recording 8: FSR very light load
- **Channel:** FSR8
- **Condition:** Very light force, so the FSR is barely compressed and its resistance is high
- **Std:** 205 Ω | **MAD:** 143 Ω | **CV:** 0.466% | **Drift Q1→Q4:** −468 Ω
- The signal crept clearly over 51 seconds. That comes from the FSR material, not the ADC

---

## 5. Results

| Recording | Condition | Std Dev | MAD | CV | Drift | Verdict |
|---|---|---|---|---|---|---|
| Fixed 47kΩ (first) | Pure ADC | 160 Ω | n/a | 0.41% | None | ✅ ADC floor |
| Fixed 47kΩ (latest) | Pure ADC | 57 Ω | 58 Ω | 0.148% | None | ✅ ADC floor |
| FSR pen+books | Dead weight | 59 Ω | 19 Ω | 0.282% | None | ✅ Excellent |
| FSR moderate load | Dead weight | 23 Ω | 19 Ω | 0.127% | None | ✅ Best result |
| FSR heavier load | Dead weight | 61 Ω | 12 Ω | 0.507% | Minor | ✅ Good |
| FSR force machine | Machine | 699–1119 Ω | n/a | 1.45–1.89% | Yes | ⚠️ Machine noise |
| FSR very light load | Dead weight | 205 Ω | 143 Ω | 0.466% | 468 Ω | ⚠️ Creep |

---

## 6. Is a recording good enough?

```
✅ GOOD: use it for calibration
   - Codes used ≤ 4
   - Std dev ≈ MAD (ratio < 2×)
   - CV < 0.5%
   - Jumps >1kΩ = 0%
   - No monotonic drift across quarters

⚠️ MARGINAL: use with care
   - Codes used 5–8
   - Std/MAD ratio 2–4×
   - CV 0.5–1.5%
   - Some drift (wait longer before recording)

❌ BAD: don't use it as a calibration point
   - CV > 1.5%
   - Jumps >1kΩ > 10%
   - Std/MAD ratio > 4× (strong creep or spike)
   - Monotonic drift visible across quarters
```

### Where the noise comes from
The fixed resistor gives the ADC's own noise (std = 57–160 Ω). Anything above that comes from something physical:

```
force_variation = √(total_std² − adc_floor_std²)
```

In the force machine recordings, about 65% of the noise came from the force changing and about 35% from the ADC.

---

## 7. What went wrong with the force machine

The resistance changed too much for what the teacher needed. There were four causes, biggest first:

1. The force machine isn't steady (~65% of the noise). Small changes in its force show up directly as resistance changes, and FSRs are very sensitive at some operating points.
2. At light force (high resistance), a small change in force gives a very large change in resistance.
3. The FSR creeps under constant load. It is worse at light loads and right after you apply the force.
4. The ADC adds some noise: ~35% in the worst recordings, and almost nothing with dead weights.

So the ADC is good enough. What needs to change is how we apply the force, which force levels we use, and how long we let the sensor settle before recording.

---

## 8. How to calibrate

You need:
- Known weights, for example 100 g to 800 g in steps (water bottles, coins, calibration weights)
- A kitchen scale to check each weight
- A stiff flat plate (~20×20 mm acrylic, metal washer or hard plastic) to spread the force evenly

Steps:

1. Put the plate flat on the FSR.
2. Put the weight on gently. Don't drop it.
3. Wait 10–15 seconds for the signal to settle, so creep doesn't affect the reading.
4. Record at least 500 samples (about 5 seconds at 100 Hz).
5. Calculate the mean Ω for that load. This is your calibration point.
6. Write down the std dev and MAD too. If std/MAD > 3×, throw the recording away and repeat it.
7. Take the weight off, wait 5 seconds and go to the next load.

Aim for 10–25 kΩ (moderate to firm force). Avoid anything above 35 kΩ (very light force), where creep makes the readings unstable.

Use at least 6–8 force levels spread over the range you expect.

To convert mass to force:
```
Force (N) = Mass (kg) × 9.81
Example: 500 g = 0.5 kg × 9.81 = 4.905 N
```

### Why dead weights work better than the force machine
A dead weight pushes with the same force all the time, so the resistance stays stable. The force machine wobbles a little. Averaging 500 samples removes most of that, but dead weights still give cleaner points. Build the curve with dead weights, then use the force machine to check a few points.

### If the teacher wants the force machine
- Collect 500–1000 samples per setpoint, not just a few
- Drop the first 100 samples (settling time)
- Use the mean of the rest as the calibration point
- Write down the std dev as your uncertainty
- Only accept the point if `std/MAD < 3`

---

## 9. Do we need new hardware?

Not before the next session.

| Option | Benefit | Cost | Verdict |
|---|---|---|---|
| Keep the ESP32 ADC | It already works | None | ✅ Recommended |
| Add an ADS1115 | ~5× lower noise floor (~10–20 Ω) | New I²C wiring, new library, new firmware | ❌ Not yet, the ADC noise isn't what limits us |
| Switch to an Arduino Nano | Slightly better ADC linearity (ENOB ~9.5 bits) | Rewrite all the code, lose WiFi/WebSocket | ❌ Not worth it |

Our best FSR recording had std = 23 Ω, MAD = 19 Ω and CV = 0.127% with the ESP32 ADC. Commercial insoles (XSENSOR for example) promise ±5% accuracy. Those two numbers measure different things: CV is noise, and ±5% is accuracy, so we can only compare them properly once the calibration curve is done.

Look at the ADS1115 again if the finished curve still has more error between measured and predicted force than you can accept. Then you have a measured reason to upgrade.

### ADC calibration library (`esp_adc_cal`)
We don't need it. The library corrects the absolute voltage, but we only map ADC reading → resistance → force through the calibration curve, so a constant offset cancels out. The 47 kΩ resistor that reads as 38,748 Ω is one example.

Use `esp_adc_cal` only if readings must match true Ω values on several boards without calibrating each one.

---

## 10. References

1. **IEEE Std 1057**, Standard for Digitizing Waveform Recorders. Defines ENOB as the measure of an ADC's real performance.

2. **Vecchi et al.**, Experimental evaluation of two commercial force sensors for applications in biomechanics and motor control. Measures how non-linear and repeatable FSRs are, and how much they creep and show hysteresis. Confirms that they drift under constant load.

3. **Shu et al.**, *Sensors*, 2010. Smart insole validation study. Reports minimum detectable force differences of 4.5–10.7% for gait analysis. Our CV is 0.13–0.51%.

4. **Majumder et al.**, *Sensors* 20(4):957, 2020 (doi: 10.3390/s20040957). Wearable sensors for remote health monitoring. Gives ±5% full-scale error as acceptable for commercial pressure insoles.

5. **Wan et al.**, PMC8986131. Predicts ground reaction force and centre of pressure with low-cost FSR insoles. Supervised learning from FSR resistance to force improved accuracy by more than 30%, which supports calibrating the way we do here.

---

## 11. Checklist for the next teacher session

### Before going to the lab
- [ ] Verify firmware has 16-sample oversampling active
- [ ] Check all 8 FSR channels are reading (not stuck at -1)
- [ ] Bring: spreader plate, known weights (6–8 levels), kitchen scale, laptop with dashboard open
- [ ] Confirm reference resistor value in voltage divider formula matches actual measured value

### At the lab
- [ ] Record a 30-second baseline with no load and check that all channels are quiet
- [ ] For each calibration weight:
  - [ ] Apply weight with spreader plate
  - [ ] Wait 10–15 seconds before recording
  - [ ] Record 500+ samples
  - [ ] Verify std/MAD < 3 before accepting
  - [ ] Note the weight in grams and convert to Newtons
- [ ] At end: record a 47 kΩ resistor on one channel as ADC noise reference
- [ ] Export CSV for each calibration point

### Quality checks during recording
```
Good calibration point:
✅ Std ≈ MAD (ratio < 2×)
✅ CV < 0.5%
✅ No visible drift in time series
✅ Mean is stable across all 4 quarters

Reject and re-do if:
❌ Std/MAD > 3×
❌ Time series shows monotonic drift
❌ CV > 1.5%
❌ Weight was placed unevenly or moved during recording
```

### What to show the teacher
1. The ADC is good enough: the fixed resistor recording has std = 57 Ω, CV = 0.148% and no jumps over 1kΩ.
2. The last session failed because the force wasn't stable. The force machine caused ~65% of the noise and the ADC ~35%.
3. With dead weights the readings are stable: std 23–61 Ω, about the same as the ADC alone.
4. The noise is low (CV about 0.5% or less). Commercial insoles aim for ±5% accuracy, and we can compare against that after the calibration.

---

*Measured during the ADMIRE insole ADC tests, May 2026.*
