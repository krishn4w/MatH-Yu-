# MatH-Yu

**A native Android math workspace.** Calculate, solve, graph, and convert on your phone. The compass and level use the device's sensors. There is no sign-in, AI service, or paid API.

## Quick start

| Section | Try this |
| --- | --- |
| **Calc** | In Basic, enter `2+3`, press **=**, then enter `×2` and press **=** for 10. Scientific mode adds logs, roots, powers, trig, constants and **Ans**. Long-press a numeric result to copy it. |
| **Solver** | Choose **Derivative** for `sin(x²)`, **Definite ∫** for `x²` from 0 to 2, or **Equation** for `x²−4x+3=0`. Templates are searchable and keep their separate drafts while the app is open. Use **Hide keys** for more room and the copy icon to copy a solution. |
| **Graph** | Add `y=x²−4x+3` and `x²+y²=1`. Drag or pinch, tap a curve or marked point, and open an expression's menu for **Analyze**. Press **Focus** to give the graph more space. The **⋯** menu toggles the grid and copies or shares expressions. |
| **Convert** | Search for a tool. Try 1 °C → °F (33.8 °F) or m³ → cm³. Swap units and long-press a value to copy it. Includes engineering and everyday units, dimensions, currency, GST, loans, discounts, dates, BMI, bases, vectors, matrices and statistics. |
| **Compass** | Hold the phone flat for a magnetic heading. Switch to **Level** for surface or edge tilt. No location permission is requested. |

## Scope and privacy

- The calculator's percent key divides by 100. For a 10% increase, use `200×(1+10%)`. Calculus and graph trig use radians; the calculator offers RAD and DEG.
- Solving supports linear and quadratic equations and inequalities, exact antiderivatives for supported forms, and numerical definite integration for intervals where a finite domain can be verified. It is not a general symbolic algebra system.
- The Cartesian graph supports up to five explicit functions or implicit equations, a slider for `a`, value tables for functions, and integral shading from Solver. Some points and implicit contours are approximations. Polar, parametric, 3D, regression and shaded inequalities are not supported.
- The app only uses the network to fetch [ECB exchange reference rates](https://www.ecb.europa.eu/stats/policy_and_exchange_rates/euro_reference_exchange_rates/html/index.en.html). It shows the rate date, can use the saved table offline after a successful refresh, and does not claim to quote transaction prices.
- Compass needs a magnetometer and accelerometer; Level only needs an accelerometer. Headings are magnetic, not true north. Do not rely on it as a safety or navigation instrument.
- The app stores calculator history and graph expressions locally. The standalone phone test has separate data from older previews and the public package.

## Build and test

Android 8+ (API 26), target and compile API 35. The project uses Java and native Android widgets and Canvas; no dependencies need to download at build time once the Android SDK and JDK are installed.

```sh
export ANDROID_HOME="/path/to/android-sdk"
bash test.sh
bash build.sh
```

Install Android platform 35 and build-tools 35.0.0. Use a JDK on PATH; optionally provide ECJ via `ECJ_JAR` if `javac` is not available. The build outputs an aligned **unsigned** release APK (`io.mathyu.instruments`) and a **test-signed** phone APK (`io.mathyu.install`). Test keys are not source files and must not be committed. See [Release checklist](RELEASE.md) before public distribution.

These build instructions refer to the complete local source package, which is awaiting repository upload.
