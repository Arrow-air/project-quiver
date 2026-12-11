---
title: Report of T-03 Endurance Metrics Study
Author: Dow Fisher KBM
Status: valid
---

# Status

Valid

# Project Description

T-03 asks how long Quiver can fly at each takeoff mass, including the minutes available from a 25% reserve. It also calls for pack and ESC energy use by phase, hover current and learned hover throttle. The plan paired hover and AUTO circle with 0, 5 and 7 kg payloads, for six combinations. This report uses five complete figure-eight flights with payloads of 0, 4.02 or 4.50 kg, plus two historical no-payload hover durations (47 and 79). The planned 5 kg and 7 kg hover and circle tests were not flown. Log 104 was a separate speed test. [Original test matrix](https://github.com/Arrow-air/project-quiver/issues/250) · [Final flight list](https://github.com/Arrow-air/project-quiver/issues/250#issuecomment-7487802888)

# Methodology

The analysis introduced **"KAS UAV Viewer"**, which is an AI-programed experimental software dedicated to inspect data from multiple ArduPilot flight logs. 
KBM, who the person been assigned for this task, reviewed five flight logs in the 3D flight-scene visualization, manually select the start and end of each interval, assemble the sampling worksheet, and the software calculated the statistics from those selections. 

Additionally, during the analyst workflow, an energy-accounting discrepancy has been revealed by comparing Tattu battery BMS and aircraft ESC readings for the same intervals.

| Example Screenshot of KAS UAV Viewer |
| :---: |
| ![Screenshot of the software](images/software_screenshot.jpg) |

## Provided flight mission configurations

The analysis covered only five complete flights of sufficient duration. Flights 47 and 79 are included only as historical no-payload hover references from the original T-03 task description.

|Log File Name|Battery Configuration|Payload Weight (kg)|
|-|-|-|
|287743520859_00000103-anon-stripped.bin|Tattu 30 Ah|-|
|785b14d0fa4a_00000105-anon-stripped.bin|Tattu 30 Ah|4.02|
|2fbc3bb449db_00000107-anon-stripped.bin|Tattu **20** Ah|-|
|26efe1094942_00000111-anon-stripped.bin|Longshot 58.5 Ah|-|
|af3c1d58a0ef_00000115-anon-stripped.bin|Longshot 58.5 Ah|4.5|

_File names will be abbreviated as short number (e.g. 107, 111) later in this document._

## Sampling intervals by flight phase

| Interval | What the analyst selected in the flight scene |
| --- | --- |
| Typical mission | The full figure-eight mission from takeoff through landing |
| Takeoff | The first steady climb after liftoff |
| Short hover | The short altitude hold after liftoff |
| Figure-eight cruise | Stable repeated figure-eights, excluding entry and exit |
| Descent | The predominantly descending portion of the approach |

### Saved sampling windows

For flight phase intervals in each flight logs, duration is the selected end time minus the start time, calculated from the saved timestamps and rounded to 0.01 s. The full mission spans takeoff through landing. The four major flight phase samples cover only selected parts of that mission.

| Log | Mission (s) | Takeoff (s) | Short hover (s) | Cruise (s) | Descent (s) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 103 | 1414.50 | 13.70 | 1.70 | 1276.40 | 12.70 |
| 105 | 1041.10 | 12.30 | 1.50 | 867.30 | 16.30 |
| 107 | 1206.20 | 10.40 | 4.70 | 1071.60 | 23.30 |
| 111 | 2423.70 | 11.50 | 2.00 | 2247.20 | 23.70 |
| 115 | 1909.10 | 9.90 | 5.00 | 1778.60 | 21.30 |

_Log 115’s selected hover precedes its selected climb._

# Results and Deliverables 

## Endurance and hover

With payload, recorded figure-eight duration fell from **23:35 to 17:21** on Tattu 30 Ah and from **40:24 to 31:49** on Longshot 58.5 Ah. The heavier flights used energy faster in cruise. Mean power rose from 2.884 to 3.915 kW on Tattu and from 2.777 to 3.841 kW on Longshot. Forecast wind was higher for 105 than for 103. The Tattu low warning used remaining capacity, and the Longshot return used loaded voltage. Takeoff mass includes the airframe, installed pack and payload. Mission duration runs from the marked liftoff to touchdown on `CTUN.Alt`, rounded to the nearest second. [Tattu flight comparison](https://github.com/Arrow-air/project-quiver/issues/250#issuecomment-6882743370) · [Longshot return threshold](https://github.com/Arrow-air/project-quiver/issues/250#issuecomment-6921918803)

| Log | Profile | Battery | Takeoff mass (kg) | Airborne time (mm:ss) |
| --- | --- | --- | ---: | ---: |
| 107 | Figure eight | Tattu 20 Ah | 17.21 | 20:06 |
| 111 | Figure eight | Longshot 58.5 Ah | 20.48 | 40:24 |
| 103 | Figure eight | Tattu 30 Ah | 20.94 | 23:35 |
| 105 | Figure eight | Tattu 30 Ah | 24.96 | 17:21 |
| 115 | Figure eight | Longshot 58.5 Ah | 24.98 | 31:49 |
| 47 | Historical hover | Unconfirmed | 17.21 (proxy) | ≈25:12 |
| 79 | Historical hover | Unconfirmed | 17.21 (proxy) | ≈20:42 |

The gray dashed points use log 107’s weighed 20 Ah configuration (17.21 kg) as a plotting reference. The packs and takeoff masses of 47 and 79 are unconfirmed. Their published hover durations are 25.2 and 20.7 minutes. Sustained hover with payload was not flown. [Historical hover records](https://github.com/Arrow-air/project-quiver/issues/250) · [Log 107 weigh-in](https://github.com/Arrow-air/project-quiver/issues/250#issuecomment-6897658587)

| Figure 1. Takeoff mass and airborne time |
| :---: |
| ![Airborne time on the horizontal axis and takeoff mass on the vertical. The five figure-eight flights have documented masses. The two gray dashed historical hover points share the 17.21 kg reference mass.](images/endurance-by-takeoff-mass.png) |

## Energy by flight phase

Check the monitor type on each airframe. The raw ESC reference for all five flights is Bat1 (`BAT[0]`). Tattu logs 103, 105 and 107 use the pack shunt, `BAT[1].Volt` and `BAT[1].Curr` (Bat2). For Longshot 111 and 115, `BAT[0].Volt` and `BAT[0].Curr` (Bat1) measure the ESC aggregate. Divide the Longshot ESC power and current by 0.92 once to estimate whole-aircraft use. The Tattu shunt allowance is 0–5% low. [Meter comparison](#why-the-energy-readings-differ)

**Calculation.** Convert `BAT.TimeUS` to seconds. Average `Volt × abs(Curr)` over the phase using trapezoids and interpolate power at the two endpoints. This gives mean watts. Wh/min equals mean watts divided by 60. Mean current uses the same time weighting.

**Whole aircraft / raw ESC (Wh/min)**

| Log | Takeoff | Short hover | Figure-eight cruise | Descent |
| --- | ---: | ---: | ---: | ---: |
| 107 | 44.9 / 40.9 | 35.6 / 32.1 | 36.0 / 32.6 | 36.3 / 32.9 |
| 111 | 55.1 / 50.7 | 50.8 / 46.7 | 46.3 / 42.6 | 45.0 / 41.4 |
| 103 | 56.3 / 52.1 | 48.5 / 46.1 | 48.1 / 44.1 | 50.2 / 46.2 |
| 105 | 69.5 / 64.9 | 68.5 / 61.8 | 65.3 / 60.4 | 63.5 / 58.7 |
| 115 | 70.1 / 64.5 | 66.9 / 61.6 | 64.0 / 58.9 | 65.4 / 60.2 |

**Mean whole-aircraft current and power (A / W)**

| Log | Takeoff mass (kg) | Takeoff | Short hover | Figure-eight cruise | Descent |
| --- | ---: | ---: | ---: | ---: | ---: |
| 107 | 17.21 | 47.89 / 2,697 | 37.95 / 2,137 | 42.20 / 2,161 | 45.33 / 2,176 |
| 111 | 20.48 | 60.20 / 3,305 | 55.64 / 3,045 | 54.76 / 2,777 | 59.75 / 2,698 |
| 103 | 20.94 | 58.65 / 3,379 | 50.75 / 2,911 | 55.27 / 2,884 | 62.20 / 3,015 |
| 105 | 24.96 | 73.89 / 4,167 | 73.67 / 4,109 | 76.15 / 3,915 | 79.18 / 3,811 |
| 115 | 24.98 | 77.70 / 4,205 | 73.62 / 4,014 | 76.09 / 3,841 | 87.25 / 3,926 |

| Figure 2. Mean discharge current and electrical power by flight phase |
| :---: |
| ![Current and power share a five-flight legend with battery capacity and takeoff mass. Phases are takeoff, short hover, figure-eight cruise and descent.](images/t03-phase-current-and-power.png) |

At about 25 kg, short hover averaged **4,109 W** for 105 and an estimated **4,014 W** for 115. The samples lasted **1.50 s** and **5.00 s**, too briefly to establish a sustained-hover difference.

## Learned hover throttle by flight phase

`CTUN.ThH` is the controller’s running hover-throttle estimate. `CTUN.ThO` records throttle output. Within each marked airborne interval (`CTUN.TimeUS`), drop one minimum and one maximum sample, average the rest and multiply by 100. The estimate stayed at its initial value in four of the five short hovers (1.5–5.0 s). These short-window values can reflect learning from before the interval. [ArduPilot CTUN fields](https://ardupilot.org/copter/docs/logmessages.html#ctun)

| Log | Takeoff mass (kg) | Short hover mean (%) | Figure-eight cruise mean (%) |
| --- | ---: | ---: | ---: |
| 107 | 17.21 | 30.7 | 22.4 |
| 111 | 20.48 | 31.3 | 25.8 |
| 103 | 20.94 | 26.6 | 28.0 |
| 105 | 24.96 | 29.8 | 33.7 |
| 115 | 24.98 | 35.2 | 31.3 |

| Figure 3. Airborne learned hover throttle by takeoff mass |
| :---: |
| ![One point per flight in each phase. Both panels use the same 20–36% scale. The flight key gives the exact takeoff mass and battery for each marker.](images/t03-learned-throttle-by-mass.png) |

## Cruise time from 25% SoC

**From 25% estimated SoC to cell cutoff, Tattu 30 Ah gives 6.7 min at 20.94 kg and 3.9 min at 24.96 kg in figure-eight cruise. Longshot 58.5 Ah gives 10.5 min at 20.48 kg and 7.5 min at 24.98 kg.** Figure 4 uses cell cutoff to estimate the theoretical maximum time before a crash. All four flights landed. Measuring actual usable reserve requires instrumented discharge and flight tests at the operating limit. The Tattu low alarm uses a separate counter scale. [Low-alarm times](#tattu-low-stage-cross-check)

| Figure 4. Discharge voltage and cruise time from 25% SoC |
| :---: |
| ![Open-circuit, modeled cruise and logged voltages for four flights. Bars show cruise time to cell cutoff. Diamonds mark the Longshot 42 V reference.](images/t03-reserve-four-flights.png) |

**Method.** Apply each flight’s mean cruise power to its fitted open-circuit curve, using the Tattu shunt (`BAT[1]`) or the Longshot ESC sum (`BAT[0] ÷ 0.92`). The model includes sag (voltage drop under load) and assumes resistance rises 20% from 25% SoC to empty. One Tattu 20 Ah flight was insufficient to fit a curve. [Calculation script](../../analysis/hover_discharge.py)

### Cruise load and voltage limits

| Flight · kg | Mean cruise (kW / A) | Knee or broad bend (loaded V / SoC) | Cell cutoff (loaded V / SoC) |
| --- | ---: | --- | ---: |
| 103 · 20.94 | 2.884 / 55.27 | Knee · 47.16 / 2.8% | 47.15 / 2.8% |
| 105 · 24.96 | 3.915 / 76.15 | Knee · 46.56 / 2.8% | 47.13 / 7.1% |
| 111 · 20.48 | 2.777 / 54.76 | Broad bend · 39.80 / 15.0% | 35.00 / 3.9% |
| 115 · 24.98 | 3.841 / 76.09 | Broad bend · 41.87 / 20.0% | 35.00 / 4.2% |

**Tattu and flight 105.** The first-cell limit is **3.35 V at ≥0.5C**, equivalent to 46.90 V for a balanced pack (Grepow GRPA9A6232, §2.3.5). Flight 105 landed at **47.91 V and 81.8 A**. Cell 2, the weakest, measured **3.398 V**, just **48 mV** above cutoff. The BMS showed **13%**. The curve placed touchdown at **2.4%**, below the modeled **7.1%** cutoff. The cell remained above its voltage limit at touchdown, which shows the uncertainty in the 3.9 min prediction.

**Longshot.** The **35.00 V** cutoff assumes 14 balanced groups at 2.50 V each. Counting from 95% (111) and 100% (115) gives estimated landing SoCs of 31.6% and 30.6%. Both reserve times are extrapolated. [BAK 65E cell specification, §4](https://bto.pl/files/Karty%20katalogowe/Karta-katalogowa-N21700CX-65E-BAK-1.pdf#page=7)

**42 V reference.** The common 12S LiPo knee (3.50 V/cell) is an unverified reference for the X6 Plus minimum voltage. From 25% SoC in cruise, the 14S Longshot reaches **42 V** (3.00 V/group) after **1.9 min (111, 21.4% SoC)** or **1.8 min (115, 20.4% SoC)**.

# Appendix

## Why the energy readings differ

**Tattu.** The pack shunt (`BATT2_MONITOR = 8`, DroneCAN) measures the whole aircraft. Discharge current is negative on 103/105 and positive on 107. The separate BMS capacity counter feeds `BAT[1].CurrTot` and `BAT[1].EnrgTot`. On 3 September the charger returned 23.889 Ah, the shunt gave 22.80–22.95 Ah including estimated ground use, and the counter gave 25.476 Ah, at least 6.6% high on that comparison. The study allows for shunt-based energy to read 0–5% low. [Charger check and adopted method](https://github.com/Arrow-air/project-quiver/issues/250#issuecomment-7487802888)

**Longshot.** Both monitors (`BATT_MONITOR` and `BATT2_MONITOR`, type 9) read the same ESCs. September’s ESC-to-shunt energy ratio of 0.917–0.921 supports dividing by 0.92, giving a pack estimate 8.70% above the raw ESC value. At calibration, a higher shunt reading would lower the ratio for the same ESC energy. With 0.92 fixed, the Longshot estimate tracks its own ESCs. Neither installation meters auxiliary loads separately. In 105 cruise, the four ESCs agree with `BAT[0]` to 0.006 A and the pack shunt reads 5.04 A above `BAT[0]`. Simultaneous currents at the pack, ESC feeds and auxiliary feed would separate auxiliary load from meter error (Figure 6).

**Counter check at about 25 kg.** Using `3,600 × ΔBAT[0].EnrgTot / Δt` (seconds), short hover gave 3,717 W at the ESCs for 105 and an estimated 4,016 W at the pack for 115 after division by 0.92. The **299 W difference (8.04% relative to 105)** compares different measurement points over only 1.50 and 5.00 s. On the same whole-aircraft basis, the short-hover means are 4,109 W (105) and 4,014 W (115).

| Figure 5. Raw and reported current and power by phase |
| :---: |
| ![Dashed lines show the raw readings, and solid lines show reported discharge. The two series coincide on 107. Flight colors, symbols and mass labels match Figures 1–3.](images/t03-meter-adjustments-by-phase.png) |

### Measurement points

| Figure 6. Battery, propulsion and auxiliary measurement points |
| :---: |
| ![Flight 105 compares a pack shunt with four ESCs. The September Tattu ESC-to-shunt energy ratio sets the divisor for the Longshot estimate. On 115, both BAT slots share the ESC sensors. Leaders identify calibration checks and independent meter locations.](images/t03-electrical-measurement-points.png) |

### Tattu low-stage cross-check

At the 30 Ah pack’s 7,500 mAh alarm, the project’s September conversion gives about 7.0 Ah on the charger basis and 6.7 Ah on the shunt basis. Divide by the flight’s mean cruise current and multiply by 60. This gives **7.6 / 7.3 min** at **20.94 kg** (103, 55.27 A) and **5.5 / 5.3 min** at **24.96 kg** (105, 76.15 A), charger / shunt. This approximately 5% spread applies to the charge represented by the counter. The conversion was checked down to 15% indicated charge. Figure 4 starts at 25% modeled SoC and ends at loaded cell cutoff. Longshot has no pack counter. [Project lead’s conversion](https://github.com/Arrow-air/project-quiver/issues/250#issuecomment-7487802888)

# Remarks 

This document is directed and supervised by KBM and most of the text and charts were prepared by ChatGPT-6.2 Astra in Codex. 

(End of document)
