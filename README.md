# Analog Active Noise Cancellation (ANC) Simulation

## Overview
This repository contains a purely analog, closed-loop Active Noise Cancellation (ANC) system designed and simulated in LTspice. The goal of this project was to model realistic electro-acoustic dynamics and tune an analog compensator to achieve stable broadband noise attenuation.

## System Architecture
The simulation goes beyond ideal op-amps by modeling real-world physical constraints:
* **Electro-Acoustic Plant:** Includes an 8Ω / 1mH / 100µF RLC network representing speaker voice-coil impedance.
* **Spatial Acoustic Delay:** Integrates a severe 150µs acoustic propagation delay between the speaker output and microphone input.
* **Controller:** Utilizes an LT1056 operational amplifier configured as a lead-lag phase compensator to fight transducer-induced phase shifts.

![Circuit Schematic](schematic.png)

## Control Theory & Stability Tuning
A major challenge in this design was the "waterbed effect" in control theory caused by the 150µs spatial delay. At higher loop gains, this physical delay introduces a 180° phase shift at higher frequencies, turning negative feedback into positive feedback and railing the op-amp. 

To guarantee strict closed-loop stability and prevent oscillation, the lead-lag compensator was carefully tuned with a **100nF lag capacitor**. This acts as an aggressive low-pass filter, sacrificing maximum theoretical attenuation in exchange for a mathematically robust, unconditionally stable system.

## Results
The system was validated using a 50ms transient SPICE analysis with an injected 0.5V white noise profile.
* **Input:** 0.5V ambient broadband noise.
* **Output:** Safely attenuated to ~0.36V without high-frequency oscillation or rail clipping.
* **Performance:** ~3dB of stable, continuous low-frequency noise reduction.

![Transient Response Plot](transient_response.png)

## How to Run
1. Download [LTspice](https://www.analog.com/en/design-center/design-tools-and-calculators/ltspice-simulator.html).
2. Clone or download this repository.
3. Open `Analog_ANC_System.asc` in LTspice.
4. Click the "Run" (Running Man) icon to execute the transient analysis.
