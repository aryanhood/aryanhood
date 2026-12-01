# Aryan Hood

**Building software that turns noisy sensor, flight, video, and control signals into clear, usable tools.**

Software & applied AI engineer in **Pune**. I work across Python, C++20, and TypeScript.

## What I'm building

### SpinCheck

Browser and edge diagnostics for industrial motor bearings. Standard plant meters only watch slow vibration (10–1,000 Hz) and miss early bearing wear completely, while regular neural networks break as soon as motor speed changes.

[![SpinCheck running live in browser](assets/spincheck-live.png)](https://shm-bearing-dataset.vercel.app)

- Resamples vibration by **shaft rotation angle** instead of clock time, lifting accuracy on unseen speed ramps from **88.41% to 96.02%** across 100 real lab recordings.
- Packs a width-elastic CNN down to **35.77 KB INT8 ONNX**, running live in browser WebAssembly and as a zero-Python **C++20** streaming edge daemon (`46.6 µs` median latency, N-of-M hysteresis, `Dockerfile.edge`).
- Catches early inner-ring, outer-ring, and rolling-ball wear even when standard ISO 20816-3 meters call all 36/36 faulty CWRU recordings safe.

[Try SpinCheck](https://shm-bearing-dataset.vercel.app) · [Source code](https://github.com/aryanhood/shm-bearing-dataset)

### Other projects

- **[HeatWatch](https://github.com/aryanhood/thermal-sentinel)** — Thermal monitoring service and robot inspection planner with FastAPI, SQLite WAL, optional API-key auth, Prometheus `/metrics`, webhook retries, MQTT bridge, and battery-aware return-to-dock (**17 s faster**, **73× fewer false alarms**). · [Live demo](https://thermal-sentinel-six.vercel.app)
- **[FlightTriage](https://github.com/aryanhood/uav)** — Post-flight fault diagnosis service for binary **PX4 ULog (`.ulg`)** drone logs detecting EKF2 position/velocity drift, GNSS loss, battery depletion, and propulsion failures with cited PX4 v1.14 notes and Dockerized FastAPI upload.
- **[Upright](https://github.com/aryanhood/self_balance_robot)** — Nonlinear RK4 two-wheeled balancing robot stack with discrete ZOH LQR, 5-state Kalman LQG gyro-bias estimator (tested under noisy IMU, 10 ms lag, and +15% mass mismatch), and a zero-allocation C++17 firmware header (**-96% wheel drift**, **-49% motor effort**). · [Live demo](https://aryanhood.github.io/self_balance_robot/)
- **[CourtLine](https://github.com/aryanhood/hawkeye-lite)** — Tracks tennis balls and court lines to reconstruct 3D bounces down to **31.3 mm** from 2–4 calibrated cameras, contrasting multi-view geometry against single-camera parallax error. · [Live demo](https://hawkeye-lite.vercel.app)

## Tools

**Languages:** Python · C++20 · TypeScript · SQL  
**ML & vision:** PyTorch · ONNX Runtime · OpenCV · scikit-learn  
**Robotics & systems:** FastAPI · SQLite · PX4 ULog · Docker · React · Linux

---

[LinkedIn](https://www.linkedin.com/in/aryanhood/) · [Email](mailto:haaryan25@gmail.com)
