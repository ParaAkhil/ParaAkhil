<p align="center">
  <img src="assets/banner-iso-v1.svg" width="100%" alt="Isometric 3D HBM4-on-GPU stack with liquid-cooled cold plate; thermal, signal integrity, power integrity and fabrication light up in turn"/>
</p>

<p align="center">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=20&pause=1200&color=FF6B35&center=true&vCenter=true&width=760&lines=Chiplets+%26+3D+Heterogeneous+Integration;HBM+%26+Die-to-Die+Interconnects;Electro-Thermal+Co-Design;Signal+%26+Power+Integrity;Liquid+Cooling+for+AI+Hardware;TSV+Fabrication+%26+Process+Development" alt="Typing intro"/>
</p>

<p align="center">
  <a href="https://github.com/ParaAkhil?tab=repositories"><img src="https://img.shields.io/badge/Projects-0d1117?style=for-the-badge&logo=github&logoColor=white" alt="Projects"/></a>
</p>

---

## 🧱 The stack-up

<table>
<tr>
<td width="50%" valign="top">
<img src="assets/thermal-cooling-v3.svg" width="100%" alt="Side view of an HBM-on-GPU stack: two GPU hotspots flare at different times; liquid cooling switches on and the stack cools from the cold plate down, with Tmax and TGI falling"/>

**🔥 Thermal:** liquid cooling of 3D HBM-on-GPU stacks: hotspots, thermal gradients (TGI) and how cooling reshapes them.
</td>
<td width="50%" valign="top">
<img src="assets/si-skew-card-v3.svg" width="100%" alt="Animated NRZ eye closing as the 3D stack heats, and four data lanes lagging by different amounts so fixed clock samples slip onto wrong bits"/>

**📡 Signal Integrity:** how heat closes the eye in 3D HBM stacks, and how lane-to-lane thermal lag pushes samples onto the wrong bits. S-parameters, insertion and return loss, and eye analysis in HFSS and SIwave.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<img src="assets/pdn-impedance.svg" width="100%" alt="PDN impedance vs frequency under target impedance"/>

**⚡ Power Integrity:** PDN impedance against Z<sub>target</sub> with series and anti-resonances, VDD droop and ground bounce.
</td>
<td width="50%" valign="top">
<img src="assets/fab-tsv-v1.svg" width="100%" alt="Animated TSV process flow: lithography, DRIE Bosch etch, liner, Cu seed, electroplating, CMP and backside reveal"/>

**🏭 Fabrication:** hands-on TSV fabrication in the cleanroom: lithography, DRIE Bosch etch, liner, Cu fill, CMP and backside reveal.
</td>
</tr>
</table>

---

## 🔬 What I'm working on

- **[M.Tech thesis](https://github.com/ParaAkhil/HBM4-GPU-Cooling-Aware-Codesign):** cooling-aware electrical co-design of 3D HBM4-on-GPU stacked memory systems
- **TSV fabrication (supports the thesis):** cleanroom-built TSV test structures to measure how thermal gradients cause signal skew

---

## 📂 Projects

| Project | What I did | Tools |
|---|---|---|
| [**Co-Packaged Optics for 800G Networking: NVIDIA Quantum-X800 Q3450-LD**](https://github.com/ParaAkhil/CPO-800G-Networking-Q3450LD) | Ge-on-Si photodetector at 1550 nm; liquid-cooled ASIC cold-plate study (inlet limit, channel width, counter-flow) | Icepak · Lumerical FDTD · CHARGE |
| [**Thermal & Voiding Analysis of Large-Size FCBGA Packages**](https://github.com/ParaAkhil/FCBGA-Thermal-Voiding-Analysis) | TIM BLT, conductivity, power, airflow and coverage sweeps; random TIM voids generated in MATLAB and simulated for hot spots | Icepak · MATLAB · SolidWorks |
| [**Power Performance Thermal Management on Chip**](https://github.com/ParaAkhil/Power-Performance-Thermal-Management-on-Chip) | Worst-case junction temperature of a passively cooled package; optimum graphene TIM coverage | Icepak |
| [**High-Speed PCB Signal Integrity Analysis**](https://github.com/ParaAkhil/High-Speed-PCB-SI-Analysis) | Single-ended, coupled and differential lines: impedance, insertion/return loss, NEXT/FEXT | SIwave |

---

## 🛠️ Toolchain

<p>
  <img src="https://img.shields.io/badge/Ansys_HFSS-FFB71B?style=for-the-badge" alt="Ansys HFSS"/>
  <img src="https://img.shields.io/badge/Ansys_SIwave-3FA9F5?style=for-the-badge" alt="Ansys SIwave"/>
  <img src="https://img.shields.io/badge/Ansys_Icepak-FF6B35?style=for-the-badge" alt="Ansys Icepak"/>
  <img src="https://img.shields.io/badge/PyAEDT-3DDC84?style=for-the-badge&logo=python&logoColor=black" alt="PyAEDT"/>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python"/>
  <img src="https://img.shields.io/badge/Altium_Designer-A5915F?style=for-the-badge&logo=altiumdesigner&logoColor=white" alt="Altium Designer"/>
  <img src="https://img.shields.io/badge/Cleanroom_Fab-B57BFF?style=for-the-badge" alt="Cleanroom fabrication"/>
</p>

---

<p align="center"><i>Moving heat out · keeping signals clean · holding the rails steady</i></p>
