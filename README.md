# ESE 123 Lab 2: The Digital Multimeter (DMM)

**Interactive page:** https://cad281.github.io/ese123-lab2/

All labs: [⌂ Home](https://cad281.github.io/ese123-fall2026/) · [Lecture notes](https://cad281.github.io/ese123-fall2026/lecture/) · [Lab 1: DC Power & Ohm's Law](https://cad281.github.io/ese123-lab1/) · [Lab 2: Digital Multimeter](https://cad281.github.io/ese123-lab2/) · [Lab 3: SPICE & Soldering](https://cad281.github.io/ese123-lab3/) · [Lab 4: Function Generator & Scope](https://cad281.github.io/ese123-lab4/) · [Lab 5: Capacitors & Scope](https://cad281.github.io/ese123-lab5/) · [Lab 6: Operational Amplifiers](https://cad281.github.io/ese123-lab6/) · [Lab 7: Assembly Language & Buzzer](https://cad281.github.io/ese123-lab7/) · [Lab 8: SOS in C](https://cad281.github.io/ese123-lab8/) · [Lab 9: Stopwatch & Timer](https://cad281.github.io/ese123-lab9/) · [Lab 10: Crystal & Clock](https://cad281.github.io/ese123-lab10/) · [Lab 11: ADC & USB Charger](https://cad281.github.io/ese123-lab11/) · [Lab 12: USB-C & Final Assembly](https://cad281.github.io/ese123-lab12/)

A TA-written guide for ESE 123 students. It explains **what** you do in Lab 2, **why** it matters and **how** to do each step on the bench. The interactive page animates the DMM hookups, KVL, 2-wire vs 4-wire measurement and meter loading.

---

## What this lab is about

| You will… | Using… |
|---|---|
| Measure DC voltage, DC current, resistance and continuity | Keysight 34461A 6½-digit DMM |
| Verify **Kirchhoff's voltage law** with two supplies in series | E36312A channels stacked, 300 Ω resistor |
| Measure resistors alone, in **series** and in **parallel** | 100 Ω and 200 Ω resistors |
| Compare **2-wire and 4-wire** resistance measurement | 1 Ω resistor |
| See how the meter's own **10 MΩ input** changes a circuit | Two 10 MΩ resistors on 5 V |
| Build the **voltage divider** you designed in the pre-lab | Your chosen resistors |

## Why it matters

- The DMM is the most accurate instrument you have (better than 0.0035% on DC volts). Whenever a number has to be right, you use it.
- The **voltage and current inputs are completely different**. The voltage input is ~10 MΩ (barely touches the circuit). The current input is ~1 Ω (behaves like a wire). Using the wrong one can destroy a circuit; the fuse only protects the meter.
- **KVL** and **series/parallel rules** are the basic tools for analysing every circuit in this course.
- **No meter is perfect.** Its input resistance and the test leads' resistance can change the reading. Knowing when that matters is a key engineering skill.

## How to do it, step by step

### Part 1: voltage sources in series (steps 1–11)
1. Build Figure 4: channel A set to **1 V** stacked on channel B set to **2 V**, both + up, driving a **300 Ω** resistor (orange-black-brown-gold). Outputs off for now.
2. Set **both current limits to 100 mA**. The circuit needs only 10 mA; the limit protects against wiring mistakes.
3. On the 34461A press **DCV**. Leads in **Input VΩ HI** (red) and **LO** (black).
4. HI to the resistor end connected to the 1 V supply's +, LO to the end connected to the 2 V supply's −. Enable outputs. **Expect ≈ 3.000 V.**
5. **Swap the leads.** Expect ≈ **−3.000 V** (same voltage, opposite reference).
6. Outputs off. Move the red lead to the **I** input (lower right). **Break the circuit** and insert the meter: I toward the 1 V supply's +, LO toward the resistor. Press **Shift → DCI** and check the display shows µADC/mADC.
7. Outputs on. **Expect ≈ 10 mA.** Outputs off, take it apart.

### Part 2: continuity (steps 12–13)
Leads back in VΩ/LO, press **Cont**, touch the probes together: it beeps. Use this to check wires and solder joints for the rest of the semester.

### Part 3: resistance (steps 14–23)
1. **Ω2W**: measure 100 Ω, 200 Ω, then the two in **series** (≈ 300 Ω) and in **parallel** (≈ 66.7 Ω).
2. Hold one bare lead in each hand: **your body resistance** (typically hundreds of kΩ to a few MΩ; a firmer grip lowers it).
3. Measure a **10 MΩ** resistor with clips, without touching. Then hold both ends: the reading **drops**, because your body is now in parallel with it.
4. Measure the **1 Ω** resistor in 2-wire mode (reads high, ~1.1 Ω), then add the two **Sense Ω4W** leads to the same resistor legs and press **Shift → Ω4W** (reads ≈ 1.00 Ω).

### Part 4: powered circuits (steps 24–26)
1. Two 10 MΩ in series across 5 V. Try measuring one with **Ω2W while powered**, then swap the leads. The readings are nonsense and change with lead order.
2. Switch to **DCV**. Measure V_S and the voltage across each resistor. **Expect ≈ 1.67 V each, not 2.5 V**, and they don't add up to 5 V.

### Part 5: voltage divider (step 27)
Build your pre-lab divider and measure V_out. If a value isn't available, combine two resistors in series or parallel.

## What you should observe, and why

| Observation | Why it happens |
|---|---|
| 3.000 V, then −3.000 V when leads swap | The DMM displays V(HI) − V(LO). |
| ≈ 10 mA in series | I = 3 V / 300 Ω. The meter's ~1 Ω barely changes it. |
| Parallel R is smaller than either resistor | Two paths share the current, so it's easier for current to flow. |
| 10 MΩ reads lower when you hold it | Your body (~0.2–3 MΩ) is in parallel with it. |
| 1 Ω reads ~1.1 Ω in 2-wire, ~1.00 Ω in 4-wire | 2-wire includes both leads' resistance; 4-wire senses voltage right at the part with leads carrying ~0 A. |
| Ω readings in a powered circuit are garbage | The ohmmeter assumes the only voltage present comes from its own test current. |
| 1.67 V + 1.67 V ≠ 5 V | The meter's 10 MΩ in parallel with a 10 MΩ resistor makes 5 MΩ, changing the divider during each reading. |

## Formula sheet (what, when, example)

### Kirchhoff’s voltage law (KVL)

```
Σ V around any closed loop = 0
```

**Use it when:** Finding an unknown voltage in a loop: add rises (− to + through a source), subtract drops (+ to − across a resistor carrying current).

- `Σ V`: sum of voltages, with signs, going once around

**Example:** Figure 4: +1 V + 2 V − Vout = 0 → Vout = 3 V.

### Sources in series

```
Vtotal = V1 + V2  (same orientation)
Vtotal = V1 − V2  (opposing)
```

**Use it when:** Stacking power supply channels to get a bigger voltage.

**Example:** 1 V on top of 2 V, both + up → 3 V.

### Ohm’s law

```
I = V / R
```

**Use it when:** Predicting the current the ammeter should read.

**Example:** 3 V / 300 Ω = 10 mA.

### Tolerance → current range

```
Imin = V / Rmax,  Imax = V / Rmin
```

**Use it when:** Checking if a measured current is plausible given a ±5% resistor.

**Example:** 300 Ω ±5% = 285–315 Ω → 9.52–10.53 mA at 3 V.

### Series resistors

```
Rs = Ra + Rb + …
```

**Use it when:** Parts connected end to end with one path for current. Use measured values for the best prediction.

**Example:** 99.6 Ω + 200.9 Ω = 300.5 Ω.

### Parallel resistors

```
Rp = RaRb / (Ra + Rb)
1/Rp = 1/Ra + 1/Rb + …
```

**Use it when:** Parts connected across the same two nodes. The result is always smaller than the smallest resistor.

**Example:** 100 Ω ∥ 200 Ω = 20000/300 = 66.7 Ω.

### Power absorbed by a meter

```
P = V² / Rin
```

**Use it when:** Seeing why the voltage input is safe and the current input across a source is not.

- `Rin`: 10 MΩ for the voltage input, ~1 Ω for the current input

**Example:** 25 V: 25²/10⁷ = 63 µW (safe) vs 25²/1 = 625 W (fuse blows).

### 2-wire resistance reading

```
Rread = R + 2Rwire
```

**Use it when:** Understanding why small resistors read high in Ω2W mode.

**Example:** 1 Ω + 2 × 0.06 Ω = 1.12 Ω (12% high).

### Lead resistance from 2W and 4W

```
Rwire = (R2W − R4W) / 2
```

**Use it when:** Question 11: the 4-wire reading removes the leads, so the difference is the two leads.

**Example:** (1.118 − 1.002)/2 = 0.058 Ω per lead.

### Voltage divider

```
Vout = Vin · Rbottom / (Rtop + Rbottom)
```

**Use it when:** Designing or checking a divider, and seeing how a meter’s Rin in parallel with Rbottom lowers the reading.

**Example:** 5 V, two 10 MΩ: 2.5 V ideal; with the 10 MΩ meter across one: 5 × 5M/15M = 1.667 V.

### Designing Rtop

```
Rtop = Rbottom · (Vin − Vout) / Vout
```

**Use it when:** Pre-lab divider design: pick Rbottom, compute Rtop, round to the nearest standard value.

**Example:** 5 V → 3.3 V with 10 kΩ bottom: 5.15 kΩ → use 5.1 kΩ (gives 3.31 V).

### Percent difference / error

```
(measured − expected) / expected × 100%
```

**Use it when:** Every comparison question in the report.

**Example:** Measured 2.998 V vs 3 V → −0.07%.


## Practice questions

Same concepts and formulas as the Brightspace quiz, with new numbers (not the real quiz questions). Try each one before opening the answer.

**Q1.** Find the series and parallel resistance of 150 Ω and 330 Ω.

<details><summary>Show answer</summary>

**480 Ω and 103 Ω**. Series: 150 + 330 = 480 Ω. Parallel: 150 × 330 / 480 = 103.1 Ω (smaller than 150 Ω, as it must be).

</details>

**Q2.** Find the equivalent of 1 kΩ, 2.2 kΩ and 4.7 kΩ all in parallel.

<details><summary>Show answer</summary>

**≈ 600 Ω**. 1/R = 1/1000 + 1/2200 + 1/4700 = 0.001 + 0.000455 + 0.000213 = 0.001667 S → R = 600 Ω.

</details>

**Q3.** A 5 V and a 2 V source are in series but opposing (+ to +) across a 1 kΩ resistor. Find the resistor voltage and current.

<details><summary>Show answer</summary>

**3 V, 3 mA**. Opposing sources subtract: 5 − 2 = 3 V. I = 3 V / 1 kΩ = 3 mA.

</details>

**Q4.** A 9 V source drives R1 and R2 in series. R1 drops 4.2 V. What is across R2? What does the DMM show if HI is on the bottom of R2 and LO on the top?

<details><summary>Show answer</summary>

**4.8 V, then −4.8 V**. KVL: 9 − 4.2 − VR2 = 0 → VR2 = 4.8 V. Swapping HI/LO flips the sign: −4.8 V.

</details>

**Q5.** A 12 V supply drives a 330 Ω ±5% resistor. What current range should you expect?

<details><summary>Show answer</summary>

**34.6 mA to 38.3 mA**. R ranges 313.5–346.5 Ω. Imin = 12/346.5 = 34.6 mA, Imax = 12/313.5 = 38.3 mA.

</details>

**Q6.** A divider has Rtop = 6.8 kΩ and Rbottom = 3.3 kΩ on 9 V. Find Vout.

<details><summary>Show answer</summary>

**2.94 V**. Vout = 9 × 3.3/(6.8 + 3.3) = 9 × 0.3267 = 2.94 V.

</details>

**Q7.** Design a divider from 12 V to 5 V with Rbottom = 10 kΩ. What Rtop, and which standard value would you use?

<details><summary>Show answer</summary>

**14 kΩ exact; 15 kΩ → 4.80 V or 13 kΩ → 5.22 V**. Rtop = Rb(Vin − Vout)/Vout = 10k × 7/5 = 14 kΩ. Not an E24 value, so pick 15 kΩ or 13 kΩ, or put two resistors in series (e.g. 12k + 2k).

</details>

**Q8.** The 2-wire reading of a small resistor is 2.236 Ω and the 4-wire reading is 2.118 Ω. What is the resistance of one test lead?

<details><summary>Show answer</summary>

**0.059 Ω**. Two leads = 2.236 − 2.118 = 0.118 Ω, so one lead = 0.059 Ω.

</details>

**Q9.** Two 1 MΩ resistors in series on 10 V. A DMM with 10 MΩ input is put across the bottom one. What does it read?

<details><summary>Show answer</summary>

**4.76 V (not 5 V)**. Bottom becomes 1M ∥ 10M = 0.909 MΩ. V = 10 × 0.909/(1 + 0.909) = 4.76 V. The error is smaller than with 10 MΩ resistors because 1 MΩ ≪ 10 MΩ.

</details>


## Report guide

1. KVL for Figure 4: +1 + 2 − V_out = 0 → V_out = 3 V.
2. % error vs your step-7 reading.
3. Redraw Figure 4 with V_out's polarity as measured in step 8.
4. Current range with ±5%: 3/315 to 3/285 A. Is your step-10 value inside?
5. Expected series R from measured parts; % difference vs step 17.
6. Expected parallel R from measured parts.
7. V = 10 mA × body resistance (a big number; skin breaks down earlier, and never touch > 42 V).
8. Difference between steps 20 and 21 and what caused it.
9–10. % difference of the 1 Ω readings (2-wire, 4-wire) vs nominal.
11. Lead resistance = (2W − 4W)/2.
12. Were powered Ω readings believable? Why not?
13. KVL with V_S, V_R1, V_R2 and the role of the meter's 10 MΩ.
14. Divider schematic with values, target and measured V_out.

---
*Made for ESE 123 students by a TA. Simulated values are typical; your bench readings will differ slightly.*

<!--XQ-START-->
## Lecture notes & exam practice

Read first (from the [ESE 123 lecture notes](https://cad281.github.io/ese123-fall2026/lecture/)):

- [2. Prefixes, ground & current direction](https://cad281.github.io/ese123-fall2026/lecture/#ground): Before measuring anything you need a reference. Heights are measured from sea level; voltages are measured from ground. And every current ne…
- [3. Ohm’s law, sign conventions & resistor power](https://cad281.github.io/ese123-fall2026/lecture/#ohm): A resistor turns voltage into a proportional current: V = I·R. The power it turns into heat is P = V·I = I²R = V²/R. Every resistor has a po…
- [6. Lumped circuits & Kirchhoff’s voltage law](https://cad281.github.io/ese123-fall2026/lecture/#kvl): KVL: around any closed loop, the voltage rises equal the voltage drops (they add to zero). It works because in the lumped-circuit model wire…
- [7. KCL, series & parallel, voltage divider](https://cad281.github.io/ese123-fall2026/lecture/#kcl): KCL: the currents into any node add to zero (what flows in flows out). With KVL and KCL you can derive the two most useful shortcuts: series…
- [8. Voltmeters, ammeters, ohmmeters & the DMM](https://cad281.github.io/ese123-fall2026/lecture/#meters): An ideal meter measures without disturbing the circuit: it uses zero power. That one rule tells you everything: a voltmeter must draw no cur…

### Exam-style questions for Lab 2

**Q1** (Final review Q11). Select all that are true for the DMM's ohms function.4-wire mode lets you measure resistance with any circuit, even ones that are powered onA built-in current source applies current through the test leadsHazardous voltages are present when the instrument indicates "Overload"You will get better accuracy using the four-wire mode with low resistances

<details><summary>Answer</summary>

**Built-in current source ✔ · Better accuracy with 4-wire for low R ✔**. The meter pushes a known current and reads the voltage. 4-wire removes lead resistance, which matters most for small R. Never measure ohms on a powered circuit; "Overload" just means out of range or open.

</details>

**Q2** (Practice Q10). What is true for the four-wire measurement technique?It provides better accuracy, especially when lead resistance is significant relative to the resistance you want to measureIt reduces the potential for fireIt will fail if the resistance is largeIt is used when the device under test is powered up

<details><summary>Answer</summary>

**Better accuracy when lead resistance is significant**. Two wires carry the current, two separate wires sense the voltage right at the part, so lead resistance drops out.

</details>

**Q3** (Final review Q12). For the circuit shown, V1 is 6.6 V, R1 is 29.6 kΩ, R2 is 15.8 kΩ. What is the potential of X relative to ground in volts?

![figure](https://cad281.github.io/ese123-fall2026/final/images/p29.jpg)

<details><summary>Answer</summary>

**2.2969 V**. Voltage divider: Vx = V1·R2/(R1+R2) = 6.6 × 15.8 / 45.4 = 2.2969 V.

</details>

**Q4** (Final review Q13). Same circuit: V1 is 2.6 V, R1 is 20.5 MΩ, R2 is 10.4 MΩ. What is the potential of X relative to ground in volts as measured by your 34461A DMM?

![figure](https://cad281.github.io/ese123-fall2026/final/images/p31.jpg)

<details><summary>Answer</summary>

**0.5178 V**. Trick question: the DMM's 10 MΩ input is in parallel with R2. R2‖10 MΩ = 10.4·10/20.4 = 5.098 MΩ. Vx = 2.6 × 5.098/(20.5 + 5.098) = 0.5178 V. Without the meter it would be 0.857 V. Megaohm resistors = think loading.

</details>

**Q5** (Practice set Q4 · Circuits). V1 = 4.2 V, R1 = 27.9 MΩ, R2 = 10.8 MΩ. Potential of X as measured by your 34461A DMM?

![figure](https://cad281.github.io/ese123-fall2026/practice/images/q4.jpg)

<details><summary>Answer</summary>

**0.6590 V**. DMM (10 MΩ) loads R2: R2‖10 M = 5.192 MΩ. Vx = 4.2 × 5.192/(27.9 + 5.192) = 0.6590 V.

</details>

**Q6** (Practice Q7). Two resistors form a divider. One is 10 kΩ; the other must be larger than 10 kΩ. Input is 11.00 V and the desired output is 8.00 V. What is the other resistor in ohms?

<details><summary>Answer</summary>

**26,667 Ω**. Output is taken across the larger resistor R: 8 = 11·R/(R + 10k) → 8R + 80k = 11R → R = 80k/3 = 26,667 Ω.

</details>

**Q7** (Midterm review · Lab 2). A 3 V and a 2 V source are in series (same direction) with 1 kΩ. Find the current. What if the 2 V source is flipped?

<details><summary>Answer</summary>

**5 mA; flipped: 1 mA**. Same direction: V = 3 + 2 = 5 V → I = 5/1000 = 5 mA
Flipped: V = 3 − 2 = 1 V → I = 1 mA

</details>

**Q8** (Midterm review · Lab 2). Find the series and parallel combinations of 220 Ω and 330 Ω.

<details><summary>Answer</summary>

**Series 550 Ω, parallel 132 Ω**. Series: 220 + 330 = 550 Ω
Parallel: 220·330/(220 + 330) = 72600/550 = 132 Ω
Check: 132 < 220 ✔

</details>

**Q9** (Midterm review · Lab 2). Three 3 kΩ resistors are in parallel. What is the total?

<details><summary>Answer</summary>

**1 kΩ**. Equal resistors in parallel: R/n = 3k/3 = 1 kΩ

</details>

**Q10** (Midterm review · Lab 2). 5 V is across a 470 Ω ±10% resistor. What are the minimum and maximum currents?

<details><summary>Answer</summary>

**9.67 mA to 11.82 mA**. R_min = 470 × 0.9 = 423 Ω → I_max = 5/423 = 11.82 mA
R_max = 470 × 1.1 = 517 Ω → I_min = 5/517 = 9.67 mA

</details>

**Q11** (Midterm review · Lab 2). A small resistor reads 0.52 Ω with the test leads, and 0.30 Ω after nulling the leads. What is the resistance of each lead?

<details><summary>Answer</summary>

**0.11 Ω each**. Both leads = 0.52 − 0.30 = 0.22 Ω
Each lead = 0.22/2 = 0.11 Ω

</details>

**Q12** (Midterm review · Lab 2). A divider of two 10 MΩ resistors is fed 10 V. What should V_out be? What does a 10 MΩ DMM actually read across the bottom resistor?

<details><summary>Answer</summary>

**Should be 5 V; DMM reads 3.33 V**. Ideal: 10 × 10/(10 + 10) = 5 V
DMM in parallel: 10M ∥ 10M = 5 MΩ
V = 10 × 5/(10 + 5) = 3.33 V. The meter loads the circuit.

</details>

**Q13** (Midterm review · Lab 2). Design a divider that turns 9 V into 3 V. R₁ (top) = 10 kΩ. Find R₂.

<details><summary>Answer</summary>

**R₂ = 5 kΩ**. 3 = 9·R₂/(10k + R₂)
3·10k + 3R₂ = 9R₂ → 30k = 6R₂ → R₂ = 5 kΩ

</details>

**Q14** (Midterm review · Lab 2). You put the DMM in current mode directly across a resistor that is connected to a supply. What happens?

<details><summary>Answer</summary>

**It shorts the resistor**. An ammeter is almost 0 Ω. In parallel it shorts the part, so a large current flows from the supply and can blow the meter’s fuse. An ammeter must go in series.

</details>

**Q15** (Midterm review · Lab 2). In a series loop, V_S = 6.00 V, V_R1 = 2.48 V, V_R2 = 3.50 V. Does KVL hold? What is the % difference?

<details><summary>Answer</summary>

**Yes, within 0.33%**. V_R1 + V_R2 = 5.98 V
(5.98 − 6.00)/6.00 × 100% = −0.33%: KVL holds within meter accuracy.

</details>

**Q16** (Midterm review · Lab 2). Why must you never measure resistance in a powered circuit?

<details><summary>Answer</summary>

**The ohmmeter uses its own current**. The DMM finds R by sending a small known current and measuring V. An outside source adds its own voltage and current, so the reading is wrong, and the meter can be damaged.

</details>

**Q17** (Midterm review · Lab 2). KVL — the idea: A charge goes once around a closed DC circuit and returns to its starting point. Why must the signed voltage changes add to zero?

<details><summary>Answer</summary>

**It returns to the same electric potential.**. Kirchhoff’s voltage law (KVL) is an energy balance for the circuit model used in these labs.
A voltage is an electric-potential difference. After a complete loop, the starting and ending points are the same, so the net potential change is zero.
Count a rise as positive and a drop as negative. The source’s rise balances the drops; the individual voltages do not all have to be zero.

</details>

**Q18** (Midterm review · Lab 2). KVL — missing drop: Going clockwise around one loop, you cross a 12 V source from − to +, then resistor drops of 3 V, 4 V, and Vx. Find Vx.

<details><summary>Answer</summary>

**Vx = 5 V.**. Predict: the three drops must total 12 V.
Write KVL in the stated direction: +12 − 3 − 4 − Vx = 0.
Vx = 12 − 3 − 4 = 5 V.
Check: +12 − 3 − 4 − 5 = 0 V. Do not add all four voltages as positive numbers.

</details>

**Q19** (Midterm review · Lab 2). KVL — opposing sources: In a clockwise loop traversal, a 9 V source is crossed from − to + and a 3 V source from + to −. Two series resistors are 1 kΩ and 2 kΩ. Assume clockwise current. Find the current and each resistor’s drop.

<details><summary>Answer</summary>

**I = 2 mA clockwise; drops are 2 V and 4 V.**. Predict: the sources oppose, so the available rise is 9 − 3 = 6 V.
Total resistance = 1 kΩ + 2 kΩ = 3 kΩ = 3000 Ω.
KVL: +9 − 3 − I(1000) − I(2000) = 0.
I = 6/3000 = 0.002 A = 2 mA, positive in the assumed clockwise direction.
Drops: I × 1 kΩ = 2 V; I × 2 kΩ = 4 V.
Check: +9 − 3 − 2 − 4 = 0 V.

</details>

**Q20** (Midterm review · Lab 2). KVL — a negative result: Going around a loop gives +5 V − 8 V + Vx = 0. Vx is defined as the voltage rise in your traversal direction. Find Vx. What would a negative value have meant?

<details><summary>Answer</summary>

**Vx = +3 V, a rise in the stated direction.**. Solve: 5 − 8 + Vx = 0, so Vx = +3 V.
Check: 5 − 8 + 3 = 0 V.
A negative Vx would mean an actual drop in the traversal direction, opposite to the assumed rise. A minus sign describes the reference polarity; it does not automatically mean a faulty component.

</details>

**Q21** (Midterm review · Lab 2). KCL — the idea: A steady DC current reaches a wire junction and splits into two branches. Does each branch have to carry half the incoming current? Explain.

<details><summary>Answer</summary>

**No. The branch currents must add to the incoming current, but they need not be equal.**. Kirchhoff’s current law (KCL) is charge balance: total current entering a node equals total current leaving it.
In a steady DC circuit, charge does not keep piling up at the junction.
For a 10 mA incoming current, 3 mA and 7 mA leaving satisfy KCL, just as 5 mA and 5 mA do.
How the current divides depends on the connected branches, not KCL alone.

</details>

**Q22** (Midterm review · Lab 2). KCL — missing branch: Currents of 8 mA and 3 mA enter a node. A 4 mA current and an unknown Ix leave it. Find Ix and check your answer.

<details><summary>Answer</summary>

**Ix = 7 mA leaving.**. Predict: total entering is 8 + 3 = 11 mA, so the two outgoing currents must total 11 mA.
KCL: 8 + 3 = 4 + Ix.
Ix = 11 − 4 = 7 mA leaving.
Check: 11 mA in = 4 + 7 = 11 mA out.
Keep all currents in the same unit before adding them.

</details>

**Q23** (Midterm review · Lab 2). KCL — a negative current: A node has 2 mA entering and 5 mA leaving. You draw Ix leaving too. Find Ix. Which way does that current actually flow?

<details><summary>Answer</summary>

**Ix = −3 mA relative to the drawn arrow; actually 3 mA enters.**. Use the arrows as drawn: 2 = 5 + Ix, with all values in mA.
Ix = 2 − 5 = −3 mA.
The negative sign means the actual current is opposite the assumed outgoing arrow: 3 mA enters.
Check using actual directions: 2 + 3 = 5 mA entering, matching the 5 mA leaving.
Do not change −3 to +3 without also reversing the direction.

</details>

**Q24** (Midterm review · Lab 2). KCL — check readings: In a steady DC circuit, you record 10.0 mA entering a junction and 6.0 mA and 3.0 mA leaving. Can these be exact values for all the branches? What should you check?

<details><summary>Answer</summary>

**No. There is a 1.0 mA imbalance; check for a missing branch and measurement issues.**. Total leaving = 6.0 + 3.0 = 9.0 mA.
Imbalance = 10.0 − 9.0 = 1.0 mA.
These cannot all be exact steady-state values for the complete node. KCL is not a rule that stops working when readings disagree.
Check whether a branch was omitted, the arrows and meter polarities are consistent, and the readings describe the same circuit state. Moving an ammeter can change the circuit.
Meter uncertainty could contribute, but its specifications are needed to decide whether a 1.0 mA difference is plausible. Turn the output off before rewiring a current measurement.

</details>

<!--XQ-END-->
