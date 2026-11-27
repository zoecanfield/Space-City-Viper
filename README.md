# Space City VIPER Simulator 🛰️🤖

An object-oriented **C++17** flight telemetry and robotics software application modeled to simulate autonomous hazard avoidance workflows on a lunar rover exploration asset. Inspired by NASA's robotic planetary missions managed at **Johnson Space Center (JSC)** in Houston, TX.

## 🚀 Architectural Systems
* **Object-Oriented Sensing:** Built with modular C++ namespaces (`SpaceCityViperOS`) containing structured telemetry parameters tracking positional data and sensory state variables.
* **Sense-Plan-Act Pipeline:** Implements real-time cyclic sensor feedback loops (simulating LiDAR variance) mapped directly to autonomous motor responses.
* **Proactive Threshold Interceptors:** Includes automated threshold telemetry checks that immediately trigger emergency braking protocols to protect the rover chassis when lunar obstacles cross the critical safety floor (`<= 1.5m`).

## 🛠️ Built With
* **C++17:** Leverages strict modern object-oriented code architecture (`main.cpp`, `RoverApp.hpp`, `RoverApp.cpp`).
* **CMake & g++:** Configured with a cross-platform compilation script (`CMakeLists.txt`) and standard `g++` CLI compilation for immediate deployment in Linux environments.

## ⚙️ Quick Start (Compile & Run)
```bash
g++ -std=c++17 main.cpp RoverApp.cpp -o viper && ./viper
```

## 📊 Sample Telemetry Output
```text
==========================================
      SPACE CITY VIPER FLIGHT INTERFACE   
==========================================
[BOOT] VIPER_PROBE_HOUSTON | JSC Robotics Subsystem Active.
------------------------------------------
[NAV] Path clear. Driving forward... Grid X: 1
[TELEMETRY] Rover: VIPER_PROBE_HOUSTON | Core Motors: ACTIVE | LiDAR: 3.8m
------------------------------------------
[NAV] Path clear. Driving forward... Grid X: 2
[TELEMETRY] Rover: VIPER_PROBE_HOUSTON | Core Motors: ACTIVE | LiDAR: 2.6m
------------------------------------------
[WARN] CRATER WALL DETECTED! Distance: 1.4m. Engaging Emergency Braking System!
[TELEMETRY] Rover: VIPER_PROBE_HOUSTON | Core Motors: HALTED | LiDAR: 1.4m
------------------------------------------
[TELEMETRY] Rover: VIPER_PROBE_HOUSTON | Core Motors: HALTED | LiDAR: 0.2m
------------------------------------------
[TELEMETRY] Rover: VIPER_PROBE_HOUSTON | Core Motors: HALTED | LiDAR: -1m
==========================================
[MISSION] Sequence completed. Telemetry link closed.
```

## 📝 Author
Created by **Zoe Canfield** | Space City VIPER Project
