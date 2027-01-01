****Lanarius — Aerodynamic Test Rig****

Lanarius is a custom-built, instrumented 2.14 m wingspan RC motor glider designed as a flying aerodynamic and aeroelastic testbed. The project bridges theoretical modeling (flow5 panel-method CFD and Fusion 360 modal analysis) with real-world flight telemetry acquired via a custom ESP32 flight data recorder programmed in C++.
Status: Active Development — Avionics bench-tested & integrated; structural wing-root reinforcement and flight campaign underway.

**Aircraft Specifications**


Parameter	Value / Configuration
Wingspan (b)
	2.14 m
Aspect Ratio (AR)
	10.8
All-Up Weight (AUW)
	1.0 – 1.5 kg
Target Center of Gravity
	60 mm (~29% MAC)
Cruise Reference Speed
	~10 m/s
Wing Joiner & Spar
	10x6 mm carbon tube (6 mm solid core) + 1x4 mm carbon strips
Control Surfaces
	6-channel setup: Flaperons (CH1 + CH6), Flaps (CH5, +15°), Elevator (CH2), Throttle (CH3), Rudder (CH4) via fuselage torque rods
Propulsion & Power
	Brushless motor + folding prop, 3S LiPo



**Repository Structure**

lanarius-aerodynamic-test-rig/
 - aerodynamics/        # flow5 (.fl5) models, L/D polars, turn & flap simulations
 - structures-gvt/      # Ground Vibration Test (GVT) logs & Fusion 360 modal analysis
 - avionics-firmware/   # ESP32 C++ flight data recorder & Wi-Fi telemetry server
 - post-processing/     # C++ CSV filtering and polar reconstruction tools
 - flight-data/         # Raw and processed flight test logs (.csv)
 - LICENSE              # MIT License
 - README.md

**System Architecture**

1. Aerodynamic Modeling (flow5)

• 3D panel-method simulations evaluating baseline glide polars Cl/Cd, coordinated turns (n = 1.85g - 2.33g), and high-lift flap configurations (+15°).

2. Structural & Aeroelastic Validation (Fusion 360 + GVT)

• Experimental Ground Vibration Testing (GVT) used to measure wing bending eigenfrequencies (13 Hz baseline prior to root-box reinforcement) and calibrate material properties in Fusion 360 modal simulations to ensure flutter-free flight margins.

3. Onboard Avionics & Telemetry (ESP32 / C++)

• Sampling Rate: Deterministic 50 Hz (20 ms non-blocking loop) logging directly to exFAT SD storage via SdFat.
• Sensors (I2C Bus @ 400 kHz):
	• MPU6050: 6-axis IMU (complementary filter for Pitch/Roll attitude and load factor.
	• MS5611: High-resolution barometric altimeter (OSR_ULTRA_HIGH + low-pass filtering for sink rate.
	• SDP810-500PA: Differential pressure sensor paired with a custom coaxial Pitot-static probe for true airspeed.
	• 0.96" OLED (SSD1306): Pre-flight diagnostics and live status display.
• Radio Link & Wireless Retrieval:
	• CRSF Telemetry: Reads stick/switch channels (CH1–CH8) from the RadioMaster ER6 receiver.
	• On-Demand Wi-Fi Access Point: Activated post-landing (BOOT trigger) to serve .csv flight logs directly over HTTP without removing the SD card.

**Roadmap**
• [x] 3D aerodynamic modeling & polar generation in flow5
• [x] Baseline Ground Vibration Test (GVT #1) & modal model setup
• [x] ESP32 50 Hz data logger, OLED diagnostics, and Wi-Fi CSV download server
• [ ] Wing-root torsion box closure & post-reinforcement GVT #2
• [ ] Coaxial Pitot-static probe & SDP810-500PA / CRSF integration
• [ ] Maiden flight, glide polar data acquisition, and C++ CFD validation

**License**

This project is licensed under the MIT License — see the LICENSE file for details.
