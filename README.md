# Aryan Hood

**Building software that turns noisy sensor, video, and control signals into clear, usable tools.**

Software & applied AI engineer in **Pune**. I work across Python, C++20, and TypeScript.

## What I'm building

### SpinCheck

Browser and edge diagnostics for industrial motor bearings. Standard plant meters only watch slow vibration (10–1,000 Hz) and miss early bearing wear completely, while regular neural networks break as soon as motor speed changes.

[![SpinCheck running live in browser](assets/spincheck-live.png)](https://shm-bearing-dataset.vercel.app)

- Resamples vibration by **shaft rotation angle** instead of clock time, lifting accuracy on unseen speed ramps from **88.41% to 96.02%** across 100 real lab recordings.
- Packs a width-elastic CNN down to **35.77 KB INT8 ONNX**, running live in browser WebAssembly and as a native **C++20** CLI at **46.6 µs** median CPU latency.
- Catches early inner-ring, outer-ring, and rolling-ball wear even when standard ISO 20816-3 meters call all 36/36 faulty CWRU recordings safe.

[Try SpinCheck](https://shm-bearing-dataset.vercel.app) · [Source code](https://github.com/aryanhood/shm-bearing-dataset)

### Other projects

- **[HeatWatch](https://github.com/aryanhood/thermal-sentinel)** — Monitors facility temperature sensors, filters out sensor glitches, and routes an inspection robot to overheating bays **17 s faster** with **73× fewer false alarms**. FastAPI, SQLite WAL, and React. · [Live demo](https://thermal-sentinel-six.vercel.app)
- **[CourtLine](https://github.com/aryanhood/hawkeye-lite)** — Tracks tennis balls and court lines to reconstruct 3D bounces down to **31.3 mm** from 2–4 cameras, showing why a single broadcast camera cannot call tight lines accurately. · [Live demo](https://hawkeye-lite.vercel.app)
- **[Upright](https://github.com/aryanhood/self_balance_robot)** — Interactive two-wheeled self-balancing robot simulator where you can push the robot live and compare Classic PID vs. Optimal LQR recovery (**-37% wobble**, **-32% motor effort**). · [Live demo](https://aryanhood.github.io/self_balance_robot/)

## Tools

**Languages:** Python · C++20 · TypeScript · SQL  
**ML & vision:** PyTorch · ONNX Runtime · OpenCV · scikit-learn  
**Web & systems:** React · FastAPI · SQLite · Docker · Linux

---

[LinkedIn](https://www.linkedin.com/in/aryanhood/) · [Email](mailto:haaryan25@gmail.com)
