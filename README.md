<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0F294A,50:1D4ED8,100:0D9488&height=190&section=header&text=Aryan%20Hood&fontSize=48&fontColor=ffffff&fontAlignY=38&desc=Software%20%26%20Applied%20AI%20Engineer%20%E2%80%A2%20Pune%2C%20India&descSize=17&descAlignY=60&animation=fadeIn" alt="Aryan Hood Header Banner" width="100%" />
</div>

<p align="center">
  <a href="https://git.io/typing-svg">
    <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&weight=600&size=20&duration=3000&pause=1100&color=0D9488&center=true&vCenter=true&width=640&height=42&lines=Turning+noisy+sensor+and+video+signals+into+fast%2C+clear+software;Edge+ML+(35.8+KB+INT8+ONNX)+%E2%80%A2+C%2B%2B20+%E2%80%A2+Python+%E2%80%A2+TypeScript;Building+SpinCheck+%E2%80%94+browser+%26+edge+motor+health+diagnostics" alt="Typing tagline" />
  </a>
</p>

<p align="center">
  <a href="https://shm-bearing-dataset.vercel.app">
    <img src="https://img.shields.io/badge/Try_SpinCheck_Live-0D9488?style=for-the-badge&logo=vercel&logoColor=white" alt="Try SpinCheck Live" />
  </a>
  <a href="https://www.linkedin.com/in/aryanhood/">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="mailto:haaryan25@gmail.com">
    <img src="https://img.shields.io/badge/Email-1D4ED8?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <img src="https://img.shields.io/badge/Pune%2C_India-0F294A?style=for-the-badge&logo=googlemaps&logoColor=white" alt="Pune, India" />
  <img src="https://komarev.com/ghpvc/?username=aryanhood&label=Profile+Views&color=0D9488&style=for-the-badge" alt="Profile Views" />
</p>

---

### 👋 About Me

I'm **Aryan Hood**, a software and applied AI engineer based in **Pune, India**. I work across **Python, C++20, and TypeScript** to turn messy real-world signals—spinning machinery, noisy thermal sensors, broadcast video, and unstable control loops—into clean, verifiable software anyone can use right in a browser or on edge hardware.

---

## 🧭 What I'm Building

### ⚙️ [SpinCheck](https://github.com/aryanhood/shm-bearing-dataset) — Motor Bearing Health Diagnostics

Factory motors speed up and slow down all day. Standard plant vibration meters (ISO 20816-3) miss early bearing damage completely—all **36/36** faulty CWRU recordings sit inside "safe" Zone A—and standard neural nets get thrown off whenever motor RPM changes. **SpinCheck** locks vibration analysis to **shaft rotation angle** instead of clock time and packs the model down to **35.77 KB** so it runs natively on edge CPUs and directly inside your browser.

- **Physics-informed accuracy:** Resampling structural resonance envelopes by shaft rotation boosts unseen speed-ramp accuracy from **88.41% → 96.02%** across **100 real lab recordings** (CWRU & uOttawa, 5 seeds, `p < 1e-10`).
- **Kilobyte-scale edge deployment:** Width-elastic `MatryoshkaOrderCNN` quantized to **35.77 KB INT8 ONNX**, running live in browser WebAssembly and as a zero-Python **C++20** CLI at **`46.6 µs`** median CPU latency (`4.43e-9` max probability diff vs. Python).
- **Reliable under shift:** Combines zero-label Median/MAD high-frequency drift scoring (`1.0000` AUROC on CWRU) with Online Adaptive Conformal Inference (`93.93%–96.25%` coverage under speed/trial shifts).

> **Core question:** *How do you catch early bearing wear on a variable-speed motor inside 36 KB on CPU—without server calls or false alarms?*

[![SpinCheck live browser diagnostics showing bearing schematic, verdict, and rotation-locked shock pattern](assets/spincheck-live.png)](https://shm-bearing-dataset.vercel.app)

<p align="center">
  <em>SpinCheck running live in browser WebAssembly — zero server calls, instant bearing-part diagram, and rotation-locked shock spectrum.</em>
</p>

<p align="center">
  <a href="https://shm-bearing-dataset.vercel.app">
    <img src="https://img.shields.io/badge/Open_Live_App-0D9488?style=flat-square&logo=vercel&logoColor=white" alt="Open Live App" />
  </a>
  <a href="https://github.com/aryanhood/shm-bearing-dataset">
    <img src="https://img.shields.io/badge/Source_Code-0F294A?style=flat-square&logo=github&logoColor=white" alt="Source Code" />
  </a>
  <a href="https://github.com/aryanhood/shm-bearing-dataset/blob/main/paper/technical_report.pdf">
    <img src="https://img.shields.io/badge/Technical_Report_PDF-1D4ED8?style=flat-square&logo=adobeacrobatreader&logoColor=white" alt="Technical Report PDF" />
  </a>
</p>

---

### 🚀 Selected Work

<table>
  <tr>
    <td width="33%" valign="top">
      <h4>🔥 <a href="https://github.com/aryanhood/thermal-sentinel">HeatWatch</a></h4>
      <p>Watches factory temperature sensors, filters out single-frame sensor glitches, and reroutes an inspection robot to overheating bays <strong>17 s faster</strong> with <strong>73× fewer false alarms</strong>.</p>
      <p><code>FastAPI</code> · <code>SQLite WAL</code> · <code>React</code></p>
      <a href="https://thermal-sentinel-six.vercel.app">
        <img src="https://img.shields.io/badge/Live_Floor_Replay-0D9488?style=flat-square&logo=vercel&logoColor=white" alt="HeatWatch Live" />
      </a>
    </td>
    <td width="33%" valign="top">
      <h4>🎾 <a href="https://github.com/aryanhood/hawkeye-lite">CourtLine</a></h4>
      <p>Calibrates zoomed tennis broadcasts and reconstructs 3D ball bounces down to <strong>31.3 mm</strong> from 2–4 cameras—showing clearly why one camera cannot call tight lines accurately.</p>
      <p><code>OpenCV</code> · <code>3D DLT</code> · <code>TypeScript</code></p>
      <a href="https://hawkeye-lite.vercel.app">
        <img src="https://img.shields.io/badge/Live_3D_Replay-1D4ED8?style=flat-square&logo=vercel&logoColor=white" alt="CourtLine Live" />
      </a>
    </td>
    <td width="33%" valign="top">
      <h4>⚖️ <a href="https://github.com/aryanhood/self_balance_robot">Upright</a></h4>
      <p>Interactive two-wheeled self-balancing robot lab where you can push the robot live and compare Classic PID vs. Optimal LQR recovery (<strong>-37% wobble</strong>, <strong>-32% motor effort</strong>).</p>
      <p><code>Control Theory</code> · <code>LQR</code> · <code>React</code></p>
      <a href="https://aryanhood.github.io/self_balance_robot/">
        <img src="https://img.shields.io/badge/Live_Simulator-0F294A?style=flat-square&logo=githubpages&logoColor=white" alt="Upright Live" />
      </a>
    </td>
  </tr>
</table>

---

## 🛠️ Tech Stack

<p align="center">
  <a href="https://skillicons.dev">
    <img src="https://skillicons.dev/icons?i=py,cpp,ts,react,vite,tailwind,fastapi,pytorch,opencv,sqlite,docker,linux,git" alt="Tech Stack Icons" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-0F294A?style=for-the-badge&logo=python&logoColor=38BDF8" alt="Python" />
  <img src="https://img.shields.io/badge/C%2B%2B20-1D4ED8?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++20" />
  <img src="https://img.shields.io/badge/TypeScript-0D9488?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/React-0F294A?style=for-the-badge&logo=react&logoColor=38BDF8" alt="React" />
  <img src="https://img.shields.io/badge/FastAPI-0D9488?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/PyTorch-1D4ED8?style=for-the-badge&logo=pytorch&logoColor=white" alt="PyTorch" />
  <img src="https://img.shields.io/badge/ONNX_Runtime-0F294A?style=for-the-badge&logo=onnx&logoColor=white" alt="ONNX Runtime" />
  <img src="https://img.shields.io/badge/OpenCV-1D4ED8?style=for-the-badge&logo=opencv&logoColor=white" alt="OpenCV" />
  <img src="https://img.shields.io/badge/SQLite-0D9488?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Docker-0F294A?style=for-the-badge&logo=docker&logoColor=38BDF8" alt="Docker" />
</p>

---

## 📊 GitHub Activity

<div align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=aryanhood&show_icons=true&theme=transparent&title_color=0D9488&icon_color=1D4ED8&text_color=64748B&hide_border=true" height="175" alt="Aryan Hood GitHub Stats" />
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=aryanhood&layout=compact&theme=transparent&title_color=0D9488&text_color=64748B&hide_border=true" height="175" alt="Top Languages" />
</div>

<div align="center">
  <img src="https://streak-stats.demolab.com/?user=aryanhood&theme=transparent&ring=0D9488&fire=1D4ED8&currStreakLabel=0D9488&sideNums=64748B&sideLabels=64748B&dates=64748B&currStreakNum=0D9488&hide_border=true" alt="GitHub Streak" />
</div>

<br />

<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0D9488,50:1D4ED8,100:0F294A&height=95&section=footer" alt="Footer Wave" width="100%" />
</div>
