# Stavyansh Mishra

**Electronics & Embedded Systems | PCB Design | Firmware | Robotics**

I work where hardware meets firmware, and software meets copper. I simulate it, route it, flash it and probe it until it behaves.

Check out my portfolio at **[stavyansh.dev](https://stavyansh.dev)**.

<p>
  <a href="https://stavyansh.dev"><img src="https://img.shields.io/badge/Portfolio-stavyansh.dev-FF5722?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio: stavyansh.dev"/></a>
  <a href="https://www.linkedin.com/in/stavyansh-mishra29"><img src="https://img.shields.io/badge/LinkedIn-Stavyansh_Mishra-0A66C2?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2MtMS4xNDQgMC0yLjA2My0uOTI2LTIuMDYzLTIuMDY1IDAtMS4xMzguOTItMi4wNjMgMi4wNjMtMi4wNjMgMS4xNCAwIDIuMDY0LjkyNSAyLjA2NCAyLjA2MyAwIDEuMTM5LS45MjUgMi4wNjUtMi4wNjQgMi4wNjV6bTEuNzgyIDEzLjAxOUgzLjU1NVY5aDMuNTY0djExLjQ1MnpNMjIuMjI1IDBIMS43NzFDLjc5MiAwIDAgLjc3NCAwIDEuNzI5djIwLjU0MkMwIDIzLjIyNy43OTIgMjQgMS43NzEgMjRoMjAuNDUxQzIzLjIgMjQgMjQgMjMuMjI3IDI0IDIyLjI3MVYxLjcyOUMyNCAuNzc0IDIzLjIgMCAyMi4yMjIgMGguMDAzeiIvPjwvc3ZnPg%3D%3D" alt="LinkedIn"/></a>
  <a href="https://x.com/mishrastavyansh"><img src="https://img.shields.io/badge/X-@mishrastavyansh-000000?style=for-the-badge&logo=x&logoColor=white" alt="X: @mishrastavyansh"/></a>
  <a href="mailto:mishrastavyansh@gmail.com"><img src="https://img.shields.io/badge/Gmail-Email_me-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Gmail"/></a>
  <a href="https://drive.google.com/file/d/1NCVP-4QWQVSuofobpZSPMy_P6jobog8m/view"><img src="https://img.shields.io/badge/Resume-PDF-2E7D32?style=for-the-badge&logo=readdotcv&logoColor=white" alt="Resume (PDF)"/></a>
</p>

**Email:** mishrastavyansh@gmail.com

B.Tech ECE at VIT Vellore (2024–2028) · Senior Core, Electrical & Electronics, [Team Vyadh](https://teamvyadh.com) Mars rover team

**Tools:** Altium Designer, KiCad, STM32CubeIDE, MATLAB, Multisim, Fusion 360, Quartus · STM32 (HAL, DMA, FMAC), ESP32 · C, C++, Python, Verilog · ROS 2, Gazebo, PyTorch, OpenCV

---

## Mars rover autonomous navigation
[repo](https://github.com/Stavyansh/mars-rover-nav) · [interactive explainer](https://stavyansh.github.io/mars-rover-nav/) · ROS 2 Jazzy, Gazebo Harmonic, PyTorch, ONNX

A six-wheeled rover on a simulated Mars that picks its own science targets, finds its position without GPS, reads the ground in front of it and plans around sand. Built in 11 versions, one ability at a time, each measured on worlds it never trained on.

- terrain-segmentation U-Net: mean IoU **0.92** on 10 unseen worlds (a simple colour rule scores 0.35)
- terrain-aware planning: **2.5× less sand** driven (3.3 vs 8.1 m) for 11% more distance
- D* Lite replanning in **4.3 ms** vs 41.6 ms for A*, same routes
- camera-only navigation: **16 of 16** trips on 8 unseen worlds, about 560 m
- on real NASA Curiosity photos: IoU 0.22 trained on simulation only, **0.64** after training on real photos

<p align="center">
  <img src="https://raw.githubusercontent.com/Stavyansh/mars-rover-nav/main/docs/img/demo.gif" width="640"/>
</p>

---

## Pacemaker firmware on an STM32, and why it needs an RTOS
[repo](https://github.com/Stavyansh/g474-pacemaker-rtos) · [try it live](https://stavyansh.dev/projects/g474-pacemaker-rtos/#try) · STM32G474, FreeRTOS, C, Python

A pacemaker's pulse can never be late, even while the chip is busy with slow jobs. This one runs on a NUCLEO-G474RE and paces a heart simulated on the laptop, then runs the same code without an RTOS to show what goes wrong. A teaching project, not a medical device.

- pace timing error with the CPU 80 % busy: **12 µs** under FreeRTOS, 67 ms in a super-loop
- during ECG downloads: **no pauses** under FreeRTOS, two pauses of 2.4 s in the super-loop
- when the analysis code hangs: that task restarts in **1.0 s** and pacing carries on; the super-loop stops pacing for 5.2 s and the watchdog resets the chip
- 10-minute soak test: **801 paces**, worst error 21 µs, no pauses and no reboots

<p align="center">
  <img src="https://raw.githubusercontent.com/Stavyansh/g474-pacemaker-rtos/main/media/compare_download.gif" width="720" alt="The same pacemaker test side by side: FreeRTOS paces on time during a download, the super-loop leaves the heart 2.4 s without a beat"/>
</p>

---

## STM32 signal processing, measured on the board

- [**FMAC filter bench**](https://github.com/Stavyansh/g474-fmac-filter-bench): real-time FIR/IIR filtering on the STM32G474's FMAC hardware unit, with a self-test loop (DAC → ADC → FMAC → laptop) instead of an oscilloscope. Output is **bit-identical** to a Python model for all six filters, **3.7× fewer cycles** than the CMSIS-DSP software filter, **1.7 %** CPU load with DMA at 50 kS/s.
- [**SOC EKF bench**](https://github.com/Stavyansh/soc-ekf-bench): battery state-of-charge estimation with an extended Kalman filter (2-RC cell model), tested against a PyBaMM cell in simulated EV driving and run on a NUCLEO-G474RE. Worst-case error **0.9 % vs 2.3 %** for plain coulomb counting, and **3.8 % vs 9.0 %** with a biased current sensor.

<p align="center">
  <img src="https://raw.githubusercontent.com/Stavyansh/g474-fmac-filter-bench/main/docs/results/filter_working.gif" width="640"/>
</p>

---

## NFC card that runs on the phone's power
[repo](https://github.com/Stavyansh/nfc-card) · [numbered parts](https://stavyansh.dev/boards/nfc-card/#build) · KiCad, STM32L011, ngspice

A business card that is also a circuit board, the size of a bank card. Tap it with a phone and it opens my portfolio, while seven red LEDs light up as the Big Dipper. It has no battery: everything runs on power harvested from the phone's NFC field. This is a finished design, not made yet.

- in the weakest field the NFC standard allows, **44 %** of the available power is still spare in ngspice, worst case
- seven LEDs on four pins, only one lit at any instant, so more LEDs don't need more power
- 4-turn antenna drawn on the board, calculated to resonate near **13.7 MHz** with the chip (target 13.56 MHz)
- design rules, every net and the factory files checked: no errors, breaks or shorts

<p align="center">
  <img src="https://raw.githubusercontent.com/Stavyansh/nfc-card/main/images/front.png" width="640" alt="3D view of the blue NFC card: a traveller with a lantern before a full moon, and seven LEDs as the Big Dipper"/>
</p>

---

## MSPM0 black box, a motion recorder board for robots
[repo](https://github.com/Stavyansh/mspm0-black-box) · KiCad, ngspice, openEMS

A 48 × 40 mm two-layer board designed to record a robot's motion and GPS position on a microSD card. It has a TI MSPM0G3507 microcontroller, an LSM6DS3 motion sensor and a u-blox MAX-M10S GPS module with an SMA antenna connector, all powered over USB-C. This is a design project: checked and simulated, but not fabricated, and no firmware is written.

- GPS antenna line: under **0.4 %** of the signal power reflected, from a 3D field simulation of the board's copper
- 3.3 V supply holds **3.27 to 3.30 V** in ngspice while the SD card and GPS switch their loads
- one connected ground area covers **87 %** of the bottom layer, with ground beneath all but 0.04 mm of the 10.8 mm SD clock track
- Gerber files read back and compared with the schematic: **77 nets**, no shorts or breaks

<p align="center">
  <img src="https://raw.githubusercontent.com/Stavyansh/mspm0-black-box/main/images/board.png" width="640" alt="3D view of the MSPM0 black box board"/>
</p>

---

## Rover electronics, [Team Vyadh](https://teamvyadh.com)

- [**LoRa link**](https://github.com/Stavyansh/LoRa-low-latency-communication-link): STM32F103 (Blue Pill) + SX1278 RA-02 bidirectional low-latency link, STM32CubeIDE / HAL
- [**PCBs**](https://github.com/Stavyansh/PCB-Design):
  - [**Shakti V1**](https://github.com/Stavyansh/PCB-Design/tree/master/shakti-pdb): the rover's 24 V power distribution board, fabricated and powering six 20 A motor drivers on the bench: a 12-XT60 bus with six isolated current-sense channels (WCS1700 Hall sensors, ±70 A), powered from dedicated L7805 5 V supplies kept clear of motor noise
  - [**Sirius**](https://github.com/Stavyansh/PCB-Design/tree/master/power-distribution-board): the earlier 24 V rover PDB (rev 2): eight XT60 outputs, each with **high-side current sensing through a 0.1 mΩ shunt**, MOSFET reverse-polarity protection and an exposed-copper bus built up with solder
  - STM32F103 CAN node boards with TI eFuse protection
  - a LoRa + CAN-passthrough telemetry carrier for the Blue Pill
  - an 8-port CAN hub that feeds the rover's on-board laptop
  - a 3-in / 6-out power distribution splitter with a 1 mΩ current shunt on every channel (two revisions fabbed)
  - a 4-layer STM32F103 + RFM95W dev board with USB-C, CAN and a separate LoRa supply rail

<p align="center">
  <img src="https://raw.githubusercontent.com/Stavyansh/PCB-Design/master/stm32-lora-devboard/images/fabricated-1.jpg" width="640"/>
</p>

---

## Smaller builds

- [ESPNOW-BOT](https://github.com/Stavyansh/ESPNOW-BOT): two-ESP32 wireless rover over ESP-NOW with a flame-sensor alarm
- [Multimodal vibration detection](https://github.com/Stavyansh/Multimodal-vibration-detection-system): ADXL335 analog chain vs MPU6050 IMU on an Arduino Due, scored by a figure of merit
- [Line follower](https://github.com/Stavyansh/line-follower-lite): two-sensor IR line follower, Arduino Uno + L298N
- [Adaptive street lighting](https://github.com/Stavyansh/adaptive-street-lighting-system): LDR + IR motion sensors that brighten each zone's light

---

<sub>The ROS 2 projects and the battery model run in simulation; the STM32 results are measured on the board; the NFC card and the MSPM0 board are simulated and have not been built. Every number above comes from the linked repo.</sub>
