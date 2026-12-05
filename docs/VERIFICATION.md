# Launch preparation verification — 6 December 2026

`bash test.sh` executed during launch preparation with the available JDK and all suites passed:

| Suite | Checks passed |
|---|---:|
| Calculator, symbolic/numeric math, graph and converter | 58 |
| Relations | 24 |
| Math pad and graph analysis | 47 |
| UI size | 100 |
| Converter keypad, value, GST, BMI and synthetic level | 30 |
| Graph viewport | 10 |
| Calculator continuation | 11 |
| Total | 280 |

`bash build.sh` was not executed: Android SDK Platform 35 and Build-Tools 35.0.0 were not available in this environment. No APK is included in this repository draft. The unsigned APK supplied separately matched its expected SHA-256, but this is not evidence of release signing. Exact signed production APK testing, owner approval and release publication remain pending. No project license has been chosen.
