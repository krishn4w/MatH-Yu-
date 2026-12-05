<div align="center">
<img src="assets/math-yu-banner.svg" width="100%" alt="MatH-Yu — a native Android math workspace"/>
<p><strong>Calculate. Solve. Graph. Convert.</strong></p>
<p>Android 8+ · Java · Native widgets &amp; Canvas · No sign-in</p>
<p><a href="#workspace">Workspace</a> · <a href="docs/USER-GUIDE.md">User guide</a> · <a href="docs/VERIFICATION.md">Verification</a> · <a href="docs/RELEASE.md">Release checklist</a></p>
</div>

## Workspace

MatH-Yu brings mathematical tools and everyday instruments into one native Android application, with pitch-black surfaces, warm orange accents and a touch-first mathematical keyboard.

### 01 — Calculator

Basic and scientific modes, trigonometric functions, logarithms, powers, roots, factorials, constants, RAD/DEG and calculation history. Continue from the previous answer and copy numeric results.

### 02 — Solver

Searchable templates for equations, inequalities, derivatives, integrals, limits and sequences. A mathematical keyboard provides function, trigonometry and calculus panels. Supported problems return results or steps; copy a result or plot supported expressions.

### 03 — Interactive graph

Plot up to five Cartesian functions or implicit equations. Pan, pinch to zoom, trace curves, inspect value tables, adjust parameter `a`, analyze intercepts and symmetry, and shade a definite integral from Solver. Focus mode expands the plot.

### 04 — Conversion library

| Everyday | Science and engineering | Mathematics |
| :--- | :--- | :--- |
| Currency, GST, loans, discount, date, BMI | Length, mass, area, time, volume, speed, temperature, pressure, energy, power, force, dimensions | Numeral systems, angle, vectors, matrices, statistics |

Search tools, swap units and copy values. The currency converter fetches dated ECB reference exchange rates and can use a previously saved table offline.

### 05 — Compass & level

Magnetic heading, surface and edge tilt using supported device sensors. No location permission. Accuracy depends on the phone, calibration and surroundings; not intended for safety-critical navigation.

## Try it

| Tool | Example |
| :--- | :--- |
| Solver | Differentiate sin(x²), integrate x² from 0 to 2, solve x² − 4x + 3 = 0 |
| Graph | Plot x² + y² = 1 and trace the circle |
| Convert | 1 °C = 33.8 °F; compare N with kg·m/s² |

## Device gallery

Nine genuine device screenshots are preserved individually at 674 × 1536 in the local launch package. Original-resolution transfer to GitHub is pending; no compressed strips, simulated screens or broken image references are included here.

## Engineering & verification

| Suite | Checks passed |
| :--- | ---: |
| Calculator, math, graph and converter | 58 |
| Relations | 24 |
| Math pad and graph analysis | 47 |
| UI size | 100 |
| Converter keypad, value, GST, BMI and synthetic level | 30 |
| Graph viewport | 10 |
| Calculator continuation | 11 |
| **Total** | **280 / 280** |

All seven host-side suites passed during launch preparation. Independent Android rebuild was not performed because SDK Platform 35 and Build-Tools 35.0.0 were unavailable. Production APK and physical sensor checks are pending.

The complete Java source, native resource files, shell build scripts and tests are in the local launch package; transfer to this repository remains pending. See the [source map](docs/PROJECT-MAP.md).

## Version 1.0.0

| Property | Value |
| :--- | :--- |
| Platform | Native Android |
| Minimum API | 26 (Android 8.0) |
| Target API | 35 |
| Application ID | `io.mathyu.instruments` |
| Version code | 7 |
| Language | Java |
| Distribution | Signed APK pending |

Most tools operate offline. No account, AI service or paid API is required. MatH-Yu is not a general symbolic algebra system; graphing is Cartesian 2D, without polar, parametric, 3D or regression modes.

This repository is a private launch draft. No release download or project license has been published.

[Release notes draft](docs/RELEASE-NOTES-DRAFT.md) · [Release checklist](docs/RELEASE.md)

---

<div align="center"><strong>MatH-Yu · A native Android math workspace.</strong><br/><a href="https://github.com/Krishn4w">An independent project by Krishn4w</a></div>
