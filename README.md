# Traffic Signal Simulation (JavaFX)

A small JavaFX simulation of a 5×5 grid of city intersections. Each intersection has a traffic signal (red/green) and a vehicle. Normal vehicles move only on green; emergency vehicles move regardless of the signal. The grid updates once per second.

Built for the Data Structures & Algorithms Complex Computing Problem (CCP) at Iqra University, 2025.

![Simulation running](Output/1.jpg)

## How it works

- **Grid:** a `GridPane` of 25 cells; each cell holds a signal (`Circle`) above a vehicle (`Rectangle`).
- **State:** three 2D arrays — `Rectangle[][]` for vehicles, `Circle[][]` for signals, `boolean[][]` for green/red.
- **Emergency vehicles:** about 20% of vehicles are spawned red (emergency) and ignore red signals.
- **Animation:** a JavaFX `Timeline` with a 1-second `KeyFrame` calls `updateTraffic()`. Vehicles advance 5px per tick; when one crosses its cell, it resets, gets a new random type, and its signal is re-randomised.

| Colour | Meaning |
|---|---|
| Grey rectangle | Normal vehicle |
| Red rectangle | Emergency vehicle |
| Green / red circle | Signal state |

## Tech

Java · JavaFX (`javafx.controls`, `Timeline`, `KeyFrame`) · Eclipse

## Run it

Requires a JDK and the [JavaFX SDK](https://openjfx.io/).

**Windows:** edit the `JAVA_FX_LIB` path in `Traffic Simulation/run_simulator.bat`, then run it.

**Any OS:**

```bash
cd "Traffic Simulation"
javac --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls -d out src/simulator/Main.java
java  --module-path /path/to/javafx-sdk/lib --add-modules javafx.controls -cp out simulator.Main
```

## Repository contents

```
Traffic Simulation/
  src/simulator/Main.java     # the whole simulation
  run_simulator.bat           # compile + run on Windows
  report/project.docx         # project report (editable)
Output/                       # screenshots
Traffic Management Report - DSA CCP.pdf
```

## Report

The full write-up (problem statement, design, data structures) is in [`Traffic Management Report - DSA CCP.pdf`](Traffic%20Management%20Report%20-%20DSA%20CCP.pdf).

## Author

Syed Ibtihaj Ali — [LinkedIn](https://www.linkedin.com/in/syed-ibtihaj-ali-b44277248)
