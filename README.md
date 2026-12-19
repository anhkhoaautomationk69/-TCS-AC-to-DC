# 24 VDC Power Supply – LM317HVT

Linear AC–DC power supply: **220 VAC → isolation transformer → bridge rectifier → capacitor filter → LM317HVT regulator → 24 VDC**.
Power Electronics course project – schematic drawn in Altium Designer, verified with a digital multimeter (DMM).

![Schematic](images/schematic_AC_to_DC.png)

---

## 1. Specifications

| Parameter | Value |
|---|---|
| Input | 220 VAC ±10 %, 50 Hz |
| Transformer T1 | 220 VAC → 24 VAC, 12 VA |
| Output voltage | 24.0 VDC (adjustable via R2 / R3a + R3b) |
| Rated output current | ≈ 175 mA total (160 mA load + 14 mA divider) |
| Rated output power | ≈ 4.2 W |
| Equivalent load | RL1 = 150 Ω / 10 W (24 V / 160 mA ≈ 3.8 W) |
| Ripple at C1 | ≈ 3.2 – 3.7 V<sub>pp</sub> @ 100 Hz |
| Ripple at output | ≈ 2 mV (LM317 ripple rejection ≈ 65 dB) |

---

## 2. Block diagram

```
220 VAC ──► T1 12 VA ──► Bridge D1–D4 ──► C1 470 µF / C2 100 nF ──► U1 LM317HVT ──► C3 / C4 ──► +24 V load
            V2 = 24 VAC     Vp, Vdc           Vdc, ΔVpp (100 Hz)        D, Dmax                     Imax, Pmax
```

---

## 3. Bill of materials

| Ref | Value | Rating / Package | Function |
|---|---|---|---|
| T1 | 220 VAC / 24 VAC | 12 VA | Isolation transformer |
| D1–D4 | 1N5408 | 3 A / 1000 V | Full-wave bridge rectifier |
| D5 | 1N4007 | 1 A / 1000 V | Reverse protection (K → IN, A → OUT) |
| C1 | 470 µF | 63 V, 105 °C, electrolytic | Main filter capacitor |
| C2 | 100 nF (104) | 100 V, ceramic | HF decoupling at regulator input |
| R1 | 47 kΩ | 0.25 W, 1 % | Bleeder – discharges C1 (τ ≈ 22 s) |
| U1 | LM317HVT | TO-220, heatsink required | Adjustable regulator (60 V in–out) |
| R2 | 91 Ω | 0.5 W, 1 % | OUT–ADJ (reference resistor) |
| R3a | 1.5 kΩ | 1 W, 1 % | ADJ–GND (series with R3b) |
| R3b | 150 Ω | 1 W, 1 % | ADJ–GND (series with R3a) |
| C3 | 100 nF (104) | 100 V, ceramic | HF decoupling at output |
| C4 | 470 µF | 63 V, 105 °C, electrolytic | Output capacitor (stability, transient) |
| RL1 | 150 Ω | 10 W | Equivalent load (replaces indicator lamp HL1) |

**LM317HVT TO-220 pinout (facing the text):** 1 = ADJ, 2 = OUT, 3 = IN; metal tab = OUT.

### Nets

| Net | Connected pins |
|---|---|
| L_220VAC / N_220VAC | T1-1 / T1-2 (primary) |
| AC1 | T1-3, D1-A, D3-K |
| AC2 | T1-4, D2-A, D4-K |
| RAW+ | D1-K, D2-K, C1+, C2, R1, U1-IN, D5-K |
| +24V | U1-OUT, D5-A, R2, C3, C4+, RL1 |
| ADJ | U1-ADJ, R2, R3a |
| GND | D3-A, D4-A, C1−, C2, R1, R3b, C3, C4−, RL1 |

---

## 4. Design equations

Parameters used: V<sub>2</sub> = 24 VAC, f = 50 Hz, C1 = 470 µF, V<sub>F</sub> ≈ 0.85 V (1N5408), V<sub>out</sub> = 24 V, I ≈ 0.175 A, V<sub>dropout</sub> ≈ 2.5 V.
Ripple frequency of a full-wave bridge: **f<sub>r</sub> = 2f = 100 Hz**.

### 4.1 Voltage after the bridge (no capacitor)

$$V_{dc} = 0.9\,V_2 - 2V_F \qquad V_p = \sqrt{2}\,V_2 - 2V_F$$

Two diodes conduct in series each half-cycle, hence $2V_F$.
**Result:** $V_{dc} \approx 21.6 - 1.7 = 19.9\ \text{V}$, $V_p \approx 32.2\ \text{V}$.

### 4.2 DC voltage with capacitor filter

$$V_{dc} \approx V_p - \frac{I}{4fC}$$

No load: $V_{dc} \approx V_p$ (capacitor charges to the peak).
**Result:** loaded ≈ 30 – 32 V; no load ≈ 35 – 38 V (a small transformer runs above its 24 V rating at light load).

### 4.3 Ripple ΔV<sub>pp</sub> – theory

The capacitor discharges into the load between charging peaks:

$$Q = I\,t_{dis} = C\,\Delta V_{pp}, \qquad t_{dis} \approx \frac{1}{2f} \;\;\Rightarrow\;\; \Delta V_{pp} \approx \frac{I}{2fC}$$

$I$ is the **total** current drawn from C1: $I_{load} + I_{R2\text{–}R3} + I_{R1} \approx 160 + 14 + 0.7 \approx 175\ \text{mA}$.
**Result:** $\Delta V_{pp} = 0.175 / (2 \cdot 50 \cdot 470\,\mu) \approx 3.7\ \text{V}$ (≈ 3.2 V if the ≈ 1.5 ms diode conduction time is subtracted).

### 4.4 Measuring ΔV<sub>pp</sub> with a DMM

$$\Delta V_{pp} \approx 2\sqrt{3}\,V_{AC} \approx 3.5\,V_{AC}$$

The ripple is roughly a sawtooth, so $V_{rms} = \Delta V_{pp} / (2\sqrt{3})$. A True-RMS meter is recommended.
**Result:** $V_{AC} \approx 0.9 – 1.1\ \text{V}$ → $\Delta V_{pp} \approx 3.2 – 3.7\ \text{V}$.

### 4.5 Duty ratio D

$$D = \frac{V_{out}}{V_{dc,\,bridge}} \times 100\% \qquad V_{dc,\,bridge} = V_p - \frac{I}{4fC}$$

| Condition | V on C1 | D |
|---|---|---|
| No load | 36.5 V | 66 % |
| 175 mA, nominal mains | 30.3 V | **79 %** |
| 175 mA, mains −10 % | 27.0 V | 89 % |
| Bridge only, no capacitor | 19.9 V | > 100 % → cannot regulate |

For a linear regulator, efficiency $\eta \approx D$ and $P_{U1} = V_{dc} \cdot I \cdot (1 - D)$.

### 4.6 Maximum duty (dropout limit)

$$D_{max} \approx \frac{V_{out}}{V_{out} + 2.5 + \Delta V_{pp}/2} = \frac{24}{24 + 2.5 + 1.85} \approx 85\%$$

LM317 needs $V_{in} \ge V_{out} + 2.5\ \text{V}$ at the ripple valley. D above ≈ 85 – 90 % means the regulator is about to drop out (the max-current point).

### 4.7 Maximum current

$$I_{max} \approx I_{meas} \cdot \frac{V_p - 26.5}{\Delta V_{pp,\,meas}} \qquad (26.5\ \text{V} = V_{out} + 2.5\ \text{V dropout})$$

The overall limit is the smallest of:

| Limit | Formula | Value |
|---|---|---|
| Ripple / dropout | $2fC\,(V_p - V_{out} - 2.5)$ | 0.27 A (nominal mains), 0.11 A (mains −10 %, conservative) |
| Transformer | $S / (1.7\,V_2)$ | ≈ 0.29 A |
| LM317 thermal | $(T_{Jmax} - T_A) / [\theta\,(V_{dc} - V_{out})]$ | ≈ 0.5 A with 10 °C/W heatsink, ≈ 0.15 A without |

**Practical result:** $I_{max} \approx 0.175 – 0.2\ \text{A}$.

### 4.8 Maximum output power

$$P_{out,max} = V_{out} \cdot I_{max} \qquad P_{U1} = (V_{dc} - V_{out}) \cdot I$$

**Result:** $P_{out,max} \approx 24 \times 0.175 \approx 4.2\ \text{W}$ (≈ 4.8 W at 0.2 A). U1 dissipates ≈ 1.1 – 2 W → **heatsink required** (≤ 15 °C/W).

### 4.9 Output voltage setting

$$V_{out} = 1.25\left(1 + \frac{R_{3a} + R_{3b}}{R_2}\right) + I_{adj}\,(R_{3a} + R_{3b}) = 1.25\left(1 + \frac{1650}{91}\right) + 0.08 \approx 24.0\ \text{V}$$

The R2–R3 divider current (≈ 14 mA) also satisfies the LM317 minimum-load requirement.

---

## 5. Output capacitors and inductors

**Output ripple is set by the regulator, not by the output capacitor:**

$$\Delta V_{out,pp} = \Delta V_{in,pp} \cdot 10^{-RR/20} \approx 3.7\ \text{V} \times 10^{-65/20} \approx 2\ \text{mV}$$

**Output capacitors (C3, C4):**
- Keep the LM317 feedback loop stable (datasheet: ≥ 1 µF tantalum or ≈ 10 µF aluminium).
- Supply load steps before the regulator responds: $\Delta V \approx \Delta I \cdot ESR + \Delta I \cdot t_{resp} / C_4$ ≈ 11 mV for a 0.1 A step.
- C3 (ceramic, low ESR) filters high-frequency noise that C4 cannot.
- D5 lets C4 discharge through the diode instead of through U1 if the input is shorted.

**Output inductor (not used in this design):**
- Advantages in general: blocks high-frequency noise / EMI, isolates loads, smooths current, LC gives 40 dB/decade.
- In a linear LM317 supply it adds little: an LC with C = 470 µF needs L ≈ 100 mH ($f_c \approx 23$ Hz) for only ≈ 25 dB at 100 Hz, versus 65 – 80 dB from the LM317.
- It sits outside the feedback loop, so it adds a DC drop $I \cdot R_L$ and can resonate with C4.
- Inductors are mainly designed in switching supplies (buck / boost): $\Delta I_L = \frac{(V_{in} - V_{out})\,D}{f_s\,L}$, $\Delta V_{out} = \frac{\Delta I_L}{8 f_s C}$.

---

## 6. DMM measurement procedure

| # | Quantity | Meter mode | Probes | Expected |
|---|---|---|---|---|
| 1 | V<sub>dc</sub> after bridge (C1, C2 lifted) | DCV | RAW+ → GND | ≈ 19.9 V |
| 1 | V<sub>2</sub> secondary | ACV | AC1 – AC2 | 24 – 28 V |
| 2 | V<sub>dc</sub> on C1 | DCV | RAW+ → GND | 30 – 32 V loaded, 35 – 38 V no load |
| 4 | Ripple on C1 | ACV | RAW+ → GND | 0.9 – 1.1 V → ΔV<sub>pp</sub> 3.2 – 3.7 V |
| 5 | V<sub>out</sub> | DCV | +24V → GND | 23.0 – 25.0 V |
| 5 | Duty D | DCV ÷ DCV | V<sub>out</sub> / V<sub>C1</sub> | ≈ 79 % |
| – | Output ripple | ACV (mV) | +24V → GND | a few mV |
| 7 | Load current | DCV | across RL1, $I = V/150$ | ≈ 160 mA |
| 8 | U1 drop | DCV | IN → OUT | 6 – 8 V |

**Max-current bench test:** step the load 150 Ω → 120 Ω → 100 Ω (≥ 10 W). Stop when V<sub>out</sub> falls more than 0.24 V, output ripple jumps from mV to > 50 mV, secondary current exceeds 0.5 A, or the U1 tab exceeds ≈ 90 °C.

Diode conduction angle and peak diode current (≈ 2.5 A) cannot be measured with a DMM. Calculate them from V<sub>p</sub> and ΔV<sub>pp</sub>, or use an oscilloscope.

![Design equations slide](images/LM317HVT_24V_design_equations_slide.png)

---

## 7. Safety

- The primary side carries **220 VAC**. Mount it in an insulated enclosure with a fuse on the primary.
- Discharge C1 (≈ 2 min through R1) before any resistance or continuity check.
- Never measure voltage with the probe in the A / mA jack.
- U1 must be mounted on a heatsink. The tab is connected to OUT (+24 V).

---

## 8. Project files

```
PSU_24V_LM317HVT/
├── PSU_24V_LM317HVT.PrjPcb    Altium project
├── PSU_24V_LM317HVT.SchDoc    Schematic (A3)
images/
├── schematic_AC_to_DC.png
└── LM317HVT_24V_design_equations_slide.png
README.md
```
