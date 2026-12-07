<div align="center">
<img src="assets/math-yu-banner.svg" width="100%" alt="MatH-Yu: Mathematics, in your hands. Original launcher mark and a quadratic graph."/>
<p><strong>One workspace for mathematics, science and everyday calculations.</strong></p>
<p><a href="#interface-showcase">Showcase</a> · <a href="#instruments">Instruments</a> · <a href="#try-it">Examples</a> · <a href="docs/USER-GUIDE.md">User guide</a> · <a href="#release">Release</a></p>
<p><code>Android 8+</code> &nbsp; <code>Native Java</code> &nbsp; <code>1.0.1</code></p>

**[Download v1.0.1 APK · 119 KB](https://github.com/krishn4w/MatH-Yu-/releases/download/v1.0.1/MatH-Yu-1.0.1.apk)** (authorized repository users only)

SHA-256 (GitHub release asset metadata):

```text
3b91a18b63f392dfc9d935d5c801ac48453fbb222846d6aa22ea09f8700a8bb0
```

</div>

<img src="assets/overview.svg" width="100%" alt="Calculate, solve, graph and measure"/>

<sub>Feature illustration, not an app screenshot.</sub>

## Interface showcase

Six different design treatments of the mathematical instruments. The graphics are scalable feature illustrations, not installed-app screenshots or recorded sensor measurements.

<a href="assets/showcase/01-calculate.svg"><img src="assets/showcase/01-calculate.svg" width="100%" alt="Calculator — AMOLED / PRODUCT"/></a>

<a href="assets/showcase/02-solve.svg"><img src="assets/showcase/02-solve.svg" width="100%" alt="Solver — EDITORIAL / CALCULUS"/></a>

<a href="assets/showcase/03-graph.svg"><img src="assets/showcase/03-graph.svg" width="100%" alt="Graphing — TECHNICAL / GRID"/></a>

<a href="assets/showcase/04-convert.svg"><img src="assets/showcase/04-convert.svg" width="100%" alt="Converters — MODULAR / BENTO"/></a>

<a href="assets/showcase/05-compass.svg"><img src="assets/showcase/05-compass.svg" width="100%" alt="Compass — INSTRUMENT / DIAL"/></a>

<a href="assets/showcase/06-level.svg"><img src="assets/showcase/06-level.svg" width="100%" alt="Level — MINIMAL / SENSOR"/></a>

## Instruments

### 01 / Calculator
A focused basic calculator and a scientific keypad for advanced expressions.

- Arithmetic, percentages, powers, roots, logarithms and factorials.
- Trigonometry, mathematical constants and RAD/DEG modes.
- Calculation history, previous-answer continuation and copyable results.

### 02 / Mathematical solver
Choose a problem template, enter its components and see a supported result or solution steps.

- Equations and inequalities, derivatives, integrals, limits and sequences.
- Separate Basic, Functions, Trig and Calculus keyboard panels.
- Search templates, retain drafts when switching modes, hide the keypad and copy solutions.
- Send supported expressions directly to Graph.

### 03 / Graphing workspace
Explore up to five Cartesian functions or implicit relations on a movable coordinate plane.

- Drag, pinch to zoom, trace curves and inspect values.
- Analyze intercepts and supported symmetry; adjust parameter `a`.
- Plot an implicit circle, inspect a quadratic, or shade a definite integral.
- Focus mode gives the graph more room.

### 04 / Conversion library

| Everyday | Physics & engineering | Mathematics |
| :--- | :--- | :--- |
| Currency, GST, finance, discounts, dates, BMI | Length, mass, area, volume, speed, time, temperature, pressure, energy, power, force, dimensions, data | Angles, numeral systems, vectors, matrices, statistics |

Search tools, swap units and copy converted values. Currency uses dated [ECB reference rates](https://www.ecb.europa.eu/stats/eurofxref/eurofxref-daily.xml) with a saved-table fallback after a successful refresh.

### 05 / Compass
A sensor-driven magnetic heading, with cardinal directions and the ability to use a bearing in the calculator where available. Requires supported hardware and calibration. No location permission requested.

### 06 / Level
Inspect surface or edge tilt using your phone's accelerometer. A simple visual indicator shows the measured angle. Sensor accuracy varies by device; not a safety-critical instrument.

## Try it

| Input | Expected mathematical result |
| :--- | :--- |
| `x² − 4x + 3 = 0` | Roots: 1 and 3 |
| `d/dx sin(x²)` | 2x cos(x²) |
| Integrate `x²` from 0 to 2 | 8/3 |
| Plot `y = x² − 4x + 3` | Vertex (2, −1); x-intercepts (1, 0), (3, 0) |
| Convert 1 °C to °F | 33.8 °F |
| Compare N with kg·m/s² | Equivalent dimensions |

These are mathematical examples, not recorded benchmark or device-test outputs.

## Device gallery

The local launch package contains nine individual, original-resolution device captures: calculator, three solver keypads, graph, equation analysis, conversion library, compass and level. Image transfer is pending. No low-resolution collages or placeholder screenshots are used.

## Built for Android

| | |
| :--- | :--- |
| Interface | Native Android widgets and Canvas |
| Language | Java |
| Minimum OS | Android 8 (API 26) |
| Target API | 35 |
| Application ID | `io.mathyu.instruments` |
| Network | Currency rate refresh; core math tools work offline |

No sign-in, AI dependency or paid API. Graphing is Cartesian 2D; symbolic solving supports selected forms rather than a general CAS. See the [user guide](docs/USER-GUIDE.md) for supported operations and limitations.

## Verification

**280 / 280 host-side automated checks passed** during launch preparation.

[View all seven test suites and results](docs/VERIFICATION.md) · [Source map](docs/PROJECT-MAP.md)

The complete Java source and tests remain in the local publishing package pending transfer. The v1.0.1 release is now attached in GitHub. These 280 checks relate to the earlier v1.0.0 handoff; they have not been independently rerun on v1.0.1. Physical sensor checks and independent Android rebuild remain pending.

## Release

**MatH-Yu 1.0.1** · Private release

A signed build is reported in the [v1.0.1 release notes](https://github.com/krishn4w/MatH-Yu-/releases/tag/v1.0.1). Repository access is required. The previous v1.0.0 handoff documentation is retained as historical build context. [Release checklist](docs/RELEASE.md)

---

<div align="center">

**MatH-Yu — Calculate. Solve. Graph. Convert.**

An independent project by [Krishn4w](https://github.com/Krishn4w).

</div>


<sub>Part of the [KRISHN4W product collection](https://github.com/krishn4w#products). Documentation refreshed 7 December 2026.</sub>
