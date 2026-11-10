<h1 align="center">Two-Stage CMOS Op-Amp in 45 nm</h1>

<p align="center">
Designed, simulated, laid out and verified in <b>Cadence Virtuoso</b> on the <b>gpdk045</b> process.<br>
Eight transistors, one capacitor, 62 dB of gain, and a layout that passes DRC and LVS.
</p>

<div align="center">

| Open-loop gain | Unity-gain bandwidth | Phase margin | –3 dB bandwidth | DRC | LVS |
|:---:|:---:|:---:|:---:|:---:|:---:|
| **62 dB** | **39.79 MHz** | **66.71°** | **36.81 kHz** | **0 errors** | **Match** |

</div>

---

## Contents
1. [Why I built this](#1-why-i-built-this)
2. [What I was aiming for](#2-what-i-was-aiming-for)
3. [How the circuit works](#3-how-the-circuit-works)
4. [Sizing it on paper](#4-sizing-it-on-paper)
5. [Then the simulator had its say](#5-then-the-simulator-had-its-say)
6. [Building a fair test](#6-building-a-fair-test)
7. [Did it work?](#7-did-it-work)
8. [Drawing the layout](#8-drawing-the-layout)
9. [Passing the checks](#9-passing-the-checks-drc--lvs)
10. [What I learned](#10-what-i-learned)
11. [What can be done next](#11-what-can-be-done-next)
12. [What's in this repo](#whats-in-this-repo) · [Open it yourself](#open-the-design-yourself) · [References](#references)

---

## 1. Why I built this

Op-amps are everywhere in analog chips: filters, sensors, data converters, power regulators. Building one from scratch is a good way to learn what analog design is really like.

On paper, an ideal op-amp has infinite gain, infinite bandwidth, zero offset and draws no input current. Real ones don't. They have finite gain, limited speed, and only so much room for the output to swing. At 45 nm, with low supply voltages and short transistors, those limits are even tighter.

<p align="center">
  <img src="docs/images/opamp-pin-configuration.png" width="720" alt="Op-amp symbol and pin configuration"><br>
  <em>An op-amp: two inputs, one output, two supply pins</em>
</p>

A single-stage amplifier is simple and low-power. But it struggles to give high gain and a wide output swing at the same time, especially when driving a capacitive load. So I went with the classic answer, a **two-stage op-amp**. The first stage gives most of the gain and the second stage adds more gain and drives the output. The catch is that two stages can oscillate, so I have to compensate it to keep it stable.

## 2. What I was aiming for

| | |
|---|---|
| Supply | VDD = 2 V, VSS = 0 V |
| Load | C<sub>L</sub> = 1 pF |
| Slew-rate target | 50 V/µs |
| Phase-margin target | at least 60° |
| Bias reference | 10 µA |
| Technology | Cadence gpdk045 (generic 45 nm PDK) |
| Tools | Virtuoso Schematic XL, ADE L + Spectre, Layout XL, Assura (DRC/LVS) |

My plan followed the standard Cadence flow, one step at a time:

<p align="center">
  <img src="docs/images/methodology-flow.png" width="640" alt="Design flow"><br>
  <em>Library setup → schematic → symbol → testbench → simulation → layout → DRC → LVS</em>
</p>

## 3. How the circuit works

<p align="center">
  <img src="docs/images/block-diagram.png" width="600" alt="Two-stage op-amp block diagram"><br>
  <em>The big picture</em>
</p>

The whole thing is 8 transistors and 1 capacitor, in four parts:

- **Stage 1, differential amplifier (M1–M4).** Two NMOS input transistors (M1, M2) compare INP and INN. A PMOS current mirror (M3, M4) acts as their load and turns the difference into a single-ended voltage with high gain.
- **Stage 2, gain stage (M6, M7).** A PMOS common-source amplifier (M6) boosts the signal again. An NMOS current source (M7) is its load. This stage also drives the 1 pF output load.
- **Bias (M5, M8).** M8 takes the 10 µA reference current. M5 (the tail of the input pair) and M7 copy it.
- **Miller capacitor (C<sub>C</sub>).** Placed between the outputs of the two stages. It slows the first stage down on purpose so the amplifier stays stable when feedback is applied. This is called pole splitting.

<p align="center">
  <img src="docs/images/reference-circuit-diagram.png" width="380" alt="Two-stage op-amp circuit"><br>
  <em>The topology I used, with the device names used throughout this page (after ref. [4])</em>
</p>

## 4. Sizing it on paper

Before touching the tool, I worked out starting sizes by hand using the textbook square-law procedure (refs. [2], [3]):

1. **Compensation cap.** For about 60° phase margin, C<sub>C</sub> ≥ 0.22 · C<sub>L</sub> = 220 fF. I rounded up to **C<sub>C</sub> = 250 fF**.
2. **Tail current.** The slew rate is set by how fast the tail current can charge C<sub>C</sub>: I<sub>5</sub> = SR · C<sub>C</sub> = 50 V/µs × 220 fF ≈ **11 µA**.
3. **Each transistor's W/L**, from the current it carries and the voltage headroom it has.

<details>
<summary><b>Show the hand-calculation equations</b></summary>

<br>

Input pair (NMOS), from the transconductance I need:

$$\left(\frac{W}{L}\right)_{1,2} = \frac{g_{m1}^2}{\mu_n C_{ox}\, I_5} \approx 14.32$$

Mirror load (PMOS), from the maximum input common-mode voltage:

$$\left(\frac{W}{L}\right)_{3,4} = \frac{I_5}{\mu_p C_{ox}\left[V_{DD} - V_{in,max} - |V_{th3}| + V_{th1}\right]^2} \approx 0.1135$$

Tail and bias devices (NMOS), from the saturation voltage I allow:

$$\left(\frac{W}{L}\right)_{5,8} = \frac{2 I_5}{\mu_n C_{ox}\, V_{DS5,sat}^2} \approx 1.632$$

Second-stage driver, scaled from the mirror load by the g<sub>m</sub> it needs:

$$\left(\frac{W}{L}\right)_6 = \left(\frac{W}{L}\right)_4 \frac{g_{m6}}{g_{m4}}$$

Second-stage current source, scaled from the tail by its current:

$$\left(\frac{W}{L}\right)_7 = \left(\frac{W}{L}\right)_5 \frac{I_7}{I_5} \approx 8.477$$

</details>

## 5. Then the simulator had its say

This is where it got interesting. The square-law equations are a good place to start, but they don't describe 45 nm transistors well (short-channel effects, velocity saturation and so on). So once the schematic was in Virtuoso, I kept adjusting sizes and re-simulating until the gain was high and the phase margin was stable.

Two choices made the biggest difference:
- **Fix L = 750 nm** for most devices. Longer transistors give more gain and match better.
- **Make M6 short and wide** (10 µm / 150 nm). The second stage needs a large g<sub>m</sub> to push the second pole far out, and that's what protects the phase margin.

I also used the **multiplier (m)**, which puts identical transistors in parallel (effective width = m × W), on the input pair, the mirror and M6.

<p align="center">
  <img src="docs/images/virtuoso-schematic-editor.png" width="760" alt="Cadence Virtuoso schematic editor"><br>
  <em>Where it all happened: Virtuoso schematic editor</em>
</p>

<p align="center">
  <img src="docs/images/schematic.png" width="760" alt="Final transistor-level schematic"><br>
  <em>My final schematic in gpdk045</em>
</p>

**Final sizes**

| Device | Role | Type | W | L | m |
|:---:|---|:---:|:---:|:---:|:---:|
| M1, M2 | Input pair | NMOS | 1.5 µm | 750 nm | 2 |
| M3, M4 | Current-mirror load | PMOS | 465 nm | 750 nm | 2 |
| M5 | Tail current source | NMOS | 1.09 µm | 750 nm | 1 |
| M6 | Second-stage driver | PMOS | 10 µm | 150 nm | 2 |
| M7 | Second-stage current source | NMOS | 6.88 µm | 750 nm | 1 |
| M8 | Bias (takes the 10 µA reference) | NMOS | 1.09 µm | 750 nm | 1 |
| C<sub>C</sub> | Miller compensation | MOS cap (`g45pcap2`) | | | 250 fF |

**Paper vs. final.** Here's how far the simulator moved my hand numbers (effective W/L = m × W / L):

| Device | Hand calc | Final |
|:---:|:---:|:---:|
| M1, M2 | 14.32 | 4.0 |
| M3, M4 | 0.11 | 1.24 |
| M5, M8 | 1.63 | 1.45 |
| M6 | 0.30 | 133 |
| M7 | 8.48 | 9.17 |

Some numbers barely moved and others changed by orders of magnitude. That gap is the most useful thing this project taught me.

## 6. Building a fair test

First I wrapped the schematic into a reusable **symbol** (`opamp2stage`) with six pins: INP, INN, OUT, VBIAS, VDD and VSS.

<p align="center">
  <img src="docs/images/symbol-creation.png" width="640" alt="Op-amp symbol"><br>
  <em>The op-amp as one block, ready to drop into any testbench</em>
</p>

Then I built the testbench around it:

<p align="center">
  <img src="docs/images/testbench.png" width="760" alt="Testbench schematic"><br>
  <em>Testbench: 1 pF load, 10 µA bias, and a 100 MΩ / 10 µF feedback loop</em>
</p>

- **Input:** 1 V DC with a tiny **10 µV, 1 kHz** sine on top
- **Load:** C<sub>L</sub> = 1 pF
- **Bias:** 10 µA into VBIAS
- **Feedback:** a **100 MΩ resistor** from OUT back to INN, with a **10 µF capacitor** from INN to ground

That feedback loop is the clever part. An op-amp with 62 dB of gain left fully open would simply slam into a supply rail. The huge RC (time constant of 1000 seconds) closes the loop **only at DC**, so the amplifier biases itself correctly, like a unity-gain buffer. At any real signal frequency the capacitor shorts INN to ground, so the loop is effectively **open**. That lets me measure the true **open-loop** gain.

All the analyses were set up in ADE L and run with Spectre:

<p align="center">
  <img src="docs/images/ade-l-window.png" width="760" alt="ADE L window"><br>
  <em>ADE L: where every simulation was configured</em>
</p>

## 7. Did it work?

I ran three simulations, and they all agree.

### DC: is it biased right?

The input was swept from 0 to 2 V with the DC loop closed, so the op-amp should simply follow it.

<p align="center">
  <img src="docs/images/ade-dc-setup.png" width="300" alt="DC analysis setup">
  &nbsp;
  <img src="docs/images/result-dc.png" width="620" alt="DC sweep result"><br>
  <em>Output (red) tracks the input (green)</em>
</p>

The output follows the input from roughly **0.2 V up to about 1.95 V**, which is most of the 2 V supply. That tells me every transistor is biased properly.

### Transient: does it really amplify?

I applied the 10 µV, 1 kHz sine on top of 1 V and simulated for 5 ms.

<p align="center">
  <img src="docs/images/ade-transient-setup.png" width="300" alt="Transient analysis setup">
  &nbsp;
  <img src="docs/images/result-transient.png" width="620" alt="Transient result"><br>
  <em>Bottom: 10 µV input. Top: the amplified output.</em>
</p>

The input moves by only ±10 µV. The output swings from about **0.989 V to 1.015 V**, roughly **25 mV peak-to-peak**. That's a gain of about **1270×**, or **62 dB**, which matches the AC result below almost exactly. Two different simulations giving the same answer is a good sign.

### AC: how much gain, how fast, how stable?

Frequency was swept from 10 Hz to 10 GHz (logarithmic, 10 points per decade).

<p align="center">
  <img src="docs/images/ade-ac-setup.png" width="300" alt="AC analysis setup">
  &nbsp;
  <img src="docs/images/result-bode-plot.png" width="620" alt="Bode plot"><br>
  <em>Bode plot: phase on top, gain in dB below</em>
</p>

| What I measured | Value | In plain words |
|---|---|---|
| Open-loop gain | **62 dB** (≈ 1259×) | How much it amplifies slow signals |
| –3 dB bandwidth | **36.81 kHz** | Where the gain starts falling (the dominant pole from C<sub>C</sub>) |
| Unity-gain bandwidth | **39.79 MHz** | Where the gain drops to 1× |
| Phase at UGB | **–113.29°** | |
| Phase margin | **180° – 113.29° = 66.71°** | Comfortably above 60°, so it stays stable in feedback with very little ringing |

A quick sanity check: gain × bandwidth = 1259 × 36.81 kHz ≈ 46 MHz. The measured 39.8 MHz is slightly lower, which is what you'd expect once the second pole starts to kick in. The numbers hang together.

## 8. Drawing the layout

A schematic is just a drawing. The layout is the actual geometry that would be made on silicon: every transistor, every wire, every contact. I drew it in Virtuoso Layout XL.

<p align="center">
  <img src="docs/images/layout-xl-window.png" width="760" alt="Virtuoso Layout XL"><br>
  <em>Virtuoso Layout XL</em>
</p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/layout-dark.png">
    <img src="docs/images/layout-light.png" width="520" alt="Final layout of the two-stage op-amp">
  </picture><br>
  <em>The final layout, about 16 µm × 17 µm</em>
</p>

What I paid attention to:
- **Matched devices side by side.** The input pair and the current mirror need to be as identical as possible, or the op-amp gets an offset.
- **Short critical wires** to keep parasitic capacitance low, and **wider metal** for the supply rails.
- **Routing in metal 1 to 3.** All six pins sit on metal 2: INN, INP and VBIAS on the left edge, VSS at the bottom, VDD at the top, and OUT on the right.
- Transistors with m = 2 were drawn as two real parallel devices.

## 9. Passing the checks (DRC + LVS)

A layout isn't finished until two checks pass. I ran both with Cadence Assura on 23 April 2025.

**DRC (Design Rule Check)** asks: *could a foundry actually make this?* It checks minimum widths, spacings and overlaps against the process rules.

> **8,601 rule checks · 0 errors**. See the full rule-by-rule table in [`DRC_report.txt`](docs/verification/DRC_report.txt).

**LVS (Layout vs. Schematic)** asks: *is the layout really the same circuit as the schematic?* It pulls a netlist out of the geometry and compares it device by device and connection by connection.

> **"Schematic and Layout Match"**. See [`LVS_report.txt`](docs/verification/LVS_report.txt).

```
Cell/Device          schematic  layout  →  reduced: schematic  layout
(g45n2svt) NMOS          5         7                    5        5
(g45p2svt) PMOS          3         5                    3        3
(g45pcap2) MOS cap       1         1                    1        1
Total                    9        13                    9        9
```

The layout shows 13 devices because the m = 2 transistors were drawn as separate parallel devices. LVS merges them back, and 9 = 9.

## 10. What I learned

- **Hand calculations are a compass, not a map.** They point you in the right direction, but at 45 nm the simulator has the final word.
- **Compensation is a trade-off.** A bigger C<sub>C</sub> buys phase margin but costs bandwidth and slew rate. Reaching a stable 66.71° without giving up too much speed took some back-and-forth with the sizes.
- **A good testbench is half the work.** The 100 MΩ / 10 µF trick gave me clean open-loop numbers without the output saturating.
- **Check one result with another.** The transient and AC simulations both said 62 dB. That agreement builds more confidence than any single plot.
- **Keep one source of truth.** My documented schematic ended up with M6 at m = 2, while the library version I laid out and ran LVS on has M6 at m = 1 (see [below](#open-the-design-yourself)). Small drift like this is easy to miss and worth guarding against.

## 11. What can be done next

There's plenty of room to take this further.

**Measure what I haven't yet**
- **Slew rate and settling time**, using a large step input. On paper, SR ≈ I<sub>tail</sub> / C<sub>C</sub> ≈ 10 µA / 250 fF ≈ 40 V/µs, a bit under my 50 V/µs target. A slightly higher bias current (~12.5 µA) or a smaller C<sub>C</sub> should close the gap.
- **CMRR, PSRR, input common-mode range, output swing, noise, offset and power.**

**Make it more robust**
- **Corner and Monte Carlo runs** across process, supply (1.8–2.2 V) and temperature (–40 to 125 °C), plus random mismatch.
- **Post-layout simulation.** Extract the parasitics from the layout and re-run everything to see how much the real wiring costs me.
- **Bring the layout up to the final schematic** (M6 at m = 2) and re-run DRC and LVS.
- **Better layout matching**: common-centroid or interdigitated input pair, dummy transistors, guard rings.
- **A nulling resistor** in series with C<sub>C</sub> to cancel the right-half-plane zero, for more phase margin or bandwidth.

**Grow the design**
- Re-size with the **g<sub>m</sub>/I<sub>D</sub> method**, which works much better than square-law at short channel lengths.
- **More gain** with a folded-cascode or gain-boosted first stage, and a class-AB output for heavier loads.
- **Use it in a real block**: an LDO regulator's error amplifier, a sample-and-hold buffer, or a switched-capacitor integrator.
- **Port it to an open-source PDK** (SkyWater SKY130 or GF180MCU) with open tools (xschem, ngspice, Magic, Netgen), so anyone can reproduce it without a Cadence licence and it could one day be fabricated.

---

## What's in this repo

```
.
├── README.md                   ← you are here
├── opamp_45nm_cadence.zip      the full Cadence project (see below)
└── docs/
    ├── images/                 all screenshots and figures used above
    └── verification/
        ├── DRC_report.txt      Assura DRC result (0 errors)
        └── LVS_report.txt      Assura LVS result (match)
```

Inside `opamp_45nm_cadence.zip`:

```
cadence/
├── cds.lib                     points Virtuoso at the library
├── opamp_45nm/                 the Cadence design library
│   ├── opamp/                  schematic, symbol and layout of the op-amp
│   ├── opamp_test_1/           transient testbench + saved ADE setup
│   └── opamp_test_ac/          AC / DC testbench + saved ADE setup
└── verification/               the same DRC and LVS reports
```

## Open the design yourself

You'll need **Cadence Virtuoso** (IC 6.1.x), **Spectre**, **Assura** and the **gpdk045** PDK, on a Linux machine.

1. Unzip `opamp_45nm_cadence.zip`, `cd` into the `cadence/` folder it creates, and start Virtuoso from there. The included `cds.lib` already defines the `opamp_45nm` library. Or add this line to your own `cds.lib`:
   ```
   DEFINE opamp_45nm /path/to/cadence/opamp_45nm
   ```
2. In the Library Manager, open `opamp_45nm`:
   - `opamp`: schematic, symbol and layout
   - `opamp_test_1`: transient testbench
   - `opamp_test_ac`: AC and DC testbench
3. Open a testbench in ADE L and use **Session → Load State → Cellview** to load my exact setup (`tran_state1` or `ac_state1`).

Heads-up: Cadence names the transistors in the order they were placed, so the library uses different instance names from this page. In the library, M6 also still has m = 1. Here's what you'll see when you open it:

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/library-schematic-dark.png">
    <img src="docs/images/library-schematic-light.png" width="720" alt="Schematic as stored in the Cadence library">
  </picture><br>
  <em>The schematic as stored in the library</em>
</p>

| This page | M1, M2 | M3, M4 | M5 | M6 | M7 | M8 | C<sub>C</sub> |
|---|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| **Library** | M3, M4 | M2, M0 | M8 | M1 | M7 | M5 | M6 |

## References

1. S. Vanaparthi, M. Mudavath, P. Rangaree, *Design and Implementation of 45nm Operational Amplifier*, IJRTI, Vol. 7, Issue 9, 2022.
2. Sonu Kumar et al., *Design of CMOS Operational Amplifier in 180nm Technology*, IJIRCCE, Vol. 5, Issue 4, 2017.
3. R. Bharath Reddy, Shilpa K. Gowda, *Design and Analysis of CMOS Two-Stage Op-Amp in 180nm and 45nm Technology*, IJERT, Vol. 4, Issue 5, 2015.
4. Praful Ranjan et al., *Design and Analysis of Two-Stage Op-Amp for Bio-Medical Application*, IJ Wearable Device, Vol. 3, No. 1, 2016.
5. Shruthi Suman, *Two-Stage CMOS Operational Amplifier: Analysis and Design*, MU International Journal of Computing and Engineering Research, 2019.
