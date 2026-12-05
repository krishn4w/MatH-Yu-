# Source map

The following paths describe the complete local handoff, not files already published to this repository.

| Path | Responsibility |
| --- | --- |
| `AndroidManifest.xml` | App identity, launch activity, internet permission, and optional sensor feature. |
| `src/io/mathyu/app/Main.java` | Native tab navigation, calculator, graph UI, converter screens, and sensor screens. |
| `src/io/mathyu/app/Engine.java` | Expression parsing, numerical evaluation, and supported symbolic operations. |
| `src/io/mathyu/app/MathPad.java` | Solver templates, input slots, and keypad. |
| `src/io/mathyu/app/GraphMath.java`, `Relation.java`, `Conic.java`, `PlotViewport.java` | Plot features, sampled contours, conic analysis, and viewport state. |
| `src/io/mathyu/app/Units.java` and `PanelMath.java` | Unit conversion and instrument calculations. |
| `res/drawable/mark.xml` | Original launcher glyph; the repository banner uses the same path geometry. |
| `test/`, `test.sh` | Host-side checks for the engine, graph, converters, and responsive sizes. |
| `build.sh` | Android resource linking, Java-to-DEX build, ZIP alignment, and test signing. |

Production app ID: `io.mathyu.instruments`. Standalone phone-test ID: `io.mathyu.install`. Both are version 1.0.0, version code 7, min API 26, target API 35. The application is native Java, not a WebView app.
