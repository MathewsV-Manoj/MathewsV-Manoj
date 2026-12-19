<!--
  Mathews V Manoj — GitHub profile portfolio
  Animated SVGs are decorative and load from public image endpoints.
-->

<div align="center">

<img src="./assets/scifi-hero.svg" width="100%" alt="Cinematic animated crimson glass engineering portfolio banner">

<br>

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=500&size=18&duration=2800&pause=900&color=E7B7B7&center=true&vCenter=true&width=820&lines=ECE+Undergraduate+%7C+MITS+%7C+CGPA+9.28%2F10;Embedded+Systems+%E2%80%A2+FPGA+%E2%80%A2+RF+Engineering;Building+resilient+navigation+and+intelligent+systems;Founder+%40+Focuno+%7C+e-Yantra+Regional+Finalist" alt="Animated rotating introduction">
</a>

<br><br>

<a href="https://mathewvadakel.netlify.app"><img src="https://img.shields.io/badge/PORTFOLIO-302326?style=for-the-badge&logo=vercel&logoColor=E8C9B8" alt="Portfolio"></a>
<a href="https://www.linkedin.com/in/mathews-v-manoj"><img src="https://img.shields.io/badge/LINKEDIN-302326?style=for-the-badge&logo=linkedin&logoColor=E8C9B8" alt="LinkedIn"></a>
<a href="mailto:24ec357@mgits.ac.in"><img src="https://img.shields.io/badge/CONTACT-302326?style=for-the-badge&logo=gmail&logoColor=E8C9B8" alt="Email"></a>
<a href="https://github.com/MathewsV-Manoj"><img src="https://komarev.com/ghpvc/?username=MathewsV-Manoj&style=for-the-badge&color=7D3B45&label=PROFILE+VISITORS" alt="Profile visitor count"></a>

<br><br>

<img src="./assets/bat-signal.svg" width="100%" alt="Animated Bat Signal sweeping above Gotham as bats fly across the skyline">

</div>

<br>

<div align="center">

### I design systems where hardware meets intelligence

*From antennas and FPGA logic to resilient navigation and compact AI.*

</div>

I’m **Mathews V Manoj**, an Electronics and Communication Engineering student, researcher, and builder based in Kerala, India. My work spans RF and antenna design, embedded systems, digital hardware, and applied machine learning. I enjoy taking a problem from first principles through simulation and prototyping to a reproducible, working system.

<div align="center">

| **9.28 / 10** | **20 MHz–2.5 GHz** | **0.96M parameters** | **2028** |
|:---:|:---:|:---:|:---:|
| Engineering CGPA | Antenna research span | RestorationNet model | Expected graduation |

</div>

<div align="center"><img src="./assets/signal-trace.svg" width="100%" alt="Animated crimson signal divider"></div>

## 01 · About

I’m pursuing a **B.Tech in Electronics and Communication Engineering** at **Muthoot Institute of Technology and Science**, affiliated with **APJ Abdul Kalam Technological University**. I’m currently in my third year, with an expected graduation in 2028.

Alongside my studies, I founded **Focuno**, an AI-powered focus coaching platform. I lead its development from product thinking and feature design through implementation.

My broader interests include defense technology, resilient navigation, intelligent embedded devices, and engineering tools that make sophisticated systems more accessible.

### What I care about

- **Build with evidence:** simulate, measure, compare, and document the trade-offs.
- **Make systems useful:** connect algorithms to hardware, people, and operating constraints.
- **Keep learning across layers:** from electromagnetic fields and logic gates to data and product design.

<div align="center"><img src="./assets/batcomputer-telemetry.svg" width="100%" alt="Animated Batcomputer tactical telemetry HUD"></div>

## 02 · Featured work

### 🛰️ PRAMANA — NavIC spoofing resilience

**Array calibration by electromagnetic simulation for deception resilience in NavIC receivers**

A research project exploring whether CST-simulated embedded element patterns can support array-aided spoofing detection without anechoic-chamber calibration. The work combines a four-element NavIC L5 patch array, an HMM-based detector, and per-satellite null steering.

| Simulated result | Outcome |
|---|---:|
| Detection time under a power-matched attack | **63 seconds** |
| Position error after mitigation | **6 m** (vs. 2,400 m unprotected) |
| Spoofer geometries detected | **48 / 48** |
| Transmitters detected | **Up to 4** |

[View the project and reproducibility details →](https://github.com/MathewsV-Manoj/ISPA-antispoofing-project)  
*Submitted to ISpA, India International Space Conclave 2026.*

<div align="center"><img src="./assets/signal-trace.svg" width="100%" alt="Animated crimson signal divider"></div>

### 📡 Broadband blade monopole — airborne electronic warfare

Designed and simulated a broadband blade monopole spanning **20 MHz to 2.5 GHz**. The work focused on wideband impedance matching, miniaturization, solver trade-offs, and automated CST parametric sweeps.

- Extended the simulated low-frequency edge from **127 MHz to 80 MHz** within a 16 GB RAM constraint.
- Compared FEM, Time Domain, and Integral Equation solvers.
- Explored Wu-King resistive loading and benchmarked against Chu and Bode-Fano gain-bandwidth limits.
- Completed during an antenna research internship at **NIT Calicut**.

<div align="center"><img src="./assets/signal-trace.svg" width="100%" alt="Animated crimson signal divider"></div>

### 🧠 RestorationNet — semiconductor image restoration

A compact residual CNN for **joint denoising and 2× super-resolution** of semiconductor inspection images. Architecture selection followed controlled ablation against heavier attention and RRDB variants.

| Model | Validation quality | Inference |
|---|---:|---:|
| Parameters | **0.96M** | — |
| PSNR | **27.99 dB** | — |
| SSIM | **0.769** | — |
| Throughput | — | **54.6 images/sec** |

A key finding: noisy pixels outside the nominal `[0, 1]` range can contain useful signal, so clipping them can hurt restoration. The project includes an offline inference pipeline and reproducible dependencies.

[Explore the code and results →](https://github.com/MathewsV-Manoj/kla-restoration)

<div align="center"><img src="./assets/signal-trace.svg" width="100%" alt="Animated crimson signal divider"></div>

### ⚙️ Embedded systems, FPGA & IoT

I build across firmware, digital logic, sensors, and physical prototypes:

- **Hazard and fault detection on ZedBoard:** Verilog logic, simulation testbenches, onboard peripheral integration, and hardware validation.
- **FPGA digital clock:** clock division, time counters, binary-to-BCD conversion, and SSD1306 OLED character rendering.
- **Spoilage detection:** ESP32 and environmental sensors with threshold-based alerts for early prevention.
- **Obstacle avoidance robot:** Arduino, ultrasonic sensing, and autonomous motor control.
- **VigilLift:** sensor-fusion concept for elevator safety monitoring on the MYOSA ESP32 platform.

**Platforms:** ZedBoard · Basys 3 · Zynq-7000 · ESP32 · Arduino · Raspberry Pi

<div align="center"><img src="./assets/signal-trace.svg" width="100%" alt="Animated crimson signal divider"></div>

### 🎯 Focuno — focus coaching

I founded **Focuno**, an AI-powered productivity platform designed to help people maintain deep concentration through intelligent nudges and attention-management strategies. I manage the product end to end: user research, feature design, and technical development.

<div align="center"><img src="./assets/gotham-noir-divider.svg" width="100%" alt="Animated Gotham noir crest divider"></div>

## 03 · Research & experience

### Antenna Research Intern · NIT Calicut
Researched a broadband blade monopole for airborne electronic-warfare applications. Worked on CST simulation, wideband matching, miniaturization, and solver comparison.

### 5G Hybrid Internship · IIST, Trivandrum
Studied 5G network architecture, network functions, communication flows, and next-generation wireless systems.

### Founder & Developer · Focuno
Leading product development for an AI-powered focus coaching platform, from user research to implementation.

### Research preprint
**“Simulation-Based Embedded-Pattern Calibration for Array-Aided GNSS Spoofing Detection: A NavIC L5 Study.”**  
[Read the preprint →](https://doi.org/10.31224/8489)

<div align="center"><img src="./assets/signal-trace.svg" width="100%" alt="Animated crimson signal divider"></div>

## 04 · Skills & tools

<div align="center">

<img src="https://skillicons.dev/icons?i=python,c,arduino,matlab,linux,git&theme=dark" alt="Python, C, Arduino, MATLAB, Linux, and Git">

</div>

| Area | Tools and topics |
|---|---|
| **Programming** | Python · C · Embedded C · Verilog · VHDL |
| **Digital design** | Xilinx Vivado · Zynq-7000 · Basys 3 · FPGA verification |
| **RF & PCB** | CST Studio Suite · MATLAB · KiCad · antenna simulation |
| **Embedded & IoT** | ESP32 · Arduino · Raspberry Pi · sensors · real-time systems |
| **Data & ML** | NumPy · Pandas · CNNs · image restoration · ML fundamentals |
| **Core engineering** | Digital circuits · hardware/software integration · wireless systems |

<div align="center"><img src="./assets/signal-trace.svg" width="100%" alt="Animated crimson signal divider"></div>

## 05 · Education & recognition

### B.Tech · Electronics and Communication Engineering
**Muthoot Institute of Technology and Science** · APJ Abdul Kalam Technological University  
Kerala, India · Expected 2028 · **CGPA 9.28 / 10**

### Selected recognition

- **Samsung Fellowship** — ISWDP Cohort 9, India Semiconductor Workforce Development Program.
- **e-Yantra Innovation Challenge** — Regional Finalist, 2025–26.
- **Claude Superhuman Hackathon** — Top 5.
- **National Road Safety Hackathon 2025** — Advanced to Stage 2.
- **MYOSA** — Selected for Development Stage.
- **Mathematics Club Coordinator** — Muthoot Institute of Technology and Science.

### Certifications

NPTEL Elite: **Robotics** · **Microsensors and Nanosensors** · **Machine Learning and Deep Learning**  
NIELIT: **Python Programming** · **Embedded Systems**  
Intel: **Introduction to Semiconductors**

<div align="center"><img src="./assets/gotham-noir-divider.svg" width="100%" alt="Animated Gotham noir crest divider"></div>

## 06 · GitHub activity

<div align="center">

<img src="https://github-readme-stats.vercel.app/api?username=MathewsV-Manoj&show_icons=true&hide_border=true&bg_color=100D10&title_color=E8C9B8&text_color=F0E9E6&icon_color=C77B7E&ring_color=C77B7E" height="170" alt="GitHub profile statistics">
<img src="https://github-readme-stats.vercel.app/api/top-langs/?username=MathewsV-Manoj&layout=compact&hide_border=true&bg_color=100D10&title_color=E8C9B8&text_color=F0E9E6" height="170" alt="Most used programming languages">

<br>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=MathewsV-Manoj&bg_color=100D10&color=F0E9E6&line=C77B7E&point=E8C9B8&area=true&hide_border=true" width="95%" alt="Animated contribution activity graph">

</div>

<div align="center"><img src="./assets/signal-trace.svg" width="100%" alt="Animated crimson signal divider"></div>

## 07 · Let’s connect

I’m always glad to connect with people working on **embedded intelligence, RF systems, FPGA design, navigation resilience, and practical AI**.

<div align="center">

<a href="https://mathewvadakel.netlify.app"><img src="https://img.shields.io/badge/Explore%20my%20portfolio-302326?style=for-the-badge&logo=vercel&logoColor=E8C9B8" alt="Explore portfolio"></a>
<a href="https://www.linkedin.com/in/mathews-v-manoj"><img src="https://img.shields.io/badge/Connect%20on%20LinkedIn-302326?style=for-the-badge&logo=linkedin&logoColor=E8C9B8" alt="Connect on LinkedIn"></a>
<a href="mailto:24ec357@mgits.ac.in"><img src="https://img.shields.io/badge/Email%20me-302326?style=for-the-badge&logo=gmail&logoColor=E8C9B8" alt="Email"></a>

<br><br>

<img src="./assets/arkham-noir-footer.svg" width="100%" alt="Animated Gotham skyline noir footer">

<sub>KERALA, INDIA · ENGINEER WITH CURIOSITY · BUILD WITH PURPOSE</sub>

</div>
