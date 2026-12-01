# Aryan Hood

**Building software that connects real sensors, state estimation, safety guardrails, and live actuation.**

Software & Physical AI engineer in **Pune**. I work across Python, C++20, and TypeScript.

## What I'm building

### SpinCheck

Browser and edge diagnostics for industrial motor bearings. Standard ISO 20816-3 plant meters only track slow vibration (`10–1,000 Hz`) and call all **36/36** faulty CWRU recordings safe, while fixed-time neural models break whenever motor speed changes.

[![SpinCheck running live in browser](assets/spincheck-live.png)](https://shm-bearing-dataset.vercel.app)

- Resamples high-frequency resonance bands by **shaft rotation angle** (computed order tracking), lifting accuracy on unseen speed ramps from **88.41% to 96.02%** across 100 real lab recordings (`95.29%` across unseen motor loads on CWRU).
- Compresses a width-elastic 1D-CNN to **35.77 KB INT8 ONNX**, running live in browser WebAssembly and as a zero-Python **C++20** streaming edge daemon (`46.6 µs` median latency, verified N-of-M hysteresis, `Dockerfile.edge`).
- Wraps predictions in split conformal uncertainty sets so the operator sees `CLEARED`, `INSPECT_SOON`, or `STOP_AND_INSPECT`.

[Try SpinCheck](https://shm-bearing-dataset.vercel.app) · [Source code](https://github.com/aryanhood/shm-bearing-dataset)

### Other projects

- **[FlightTriage](https://github.com/aryanhood/uav)** — Post-flight airworthiness triage for binary **PX4 ULog (`.ulg`)** drone logs (`EKF2` NIS innovation divergence, GNSS loss, IMU vibration/clipping, failsafe flags, and motor saturation), shipping grounded PX4 v1.14 notes, fleet batch CLI (`GROUND_AIRCRAFT` gating), and Dockerized FastAPI upload.
- **[HeatWatch](https://github.com/aryanhood/thermal-sentinel)** — Thermal monitoring service and robot inspection planner using EWMA, Page's CUSUM, and a 3-state Bayesian HMM with SQLite WAL persistence, `X-API-Key` auth, Prometheus `/metrics`, retry-bounded webhooks, MQTT CLI ingestion, and battery-safe return-to-dock (**17.01 s faster**, **73× fewer false alarms**). · [Live demo](https://thermal-sentinel-six.vercel.app)
- **[Upright](https://github.com/aryanhood/self_balance_robot)** — Coupled nonlinear RK4 balancing robot stack with exact ZOH `dlqr` and a 5-state Kalman LQG gyro-bias estimator (verified across `14/14` payload mass, loop-delay, and gyro-bias sweeps) plus a zero-allocation **C++17** firmware header checked to `< 1e-10` gain parity (**-95.7% wheel drift**, **-48.9% motor effort**). · [Live demo](https://aryanhood.github.io/self_balance_robot/)
- **[CourtLine](https://github.com/aryanhood/hawkeye-lite)** — Multi-view 3D localization and line-calling system combining `SO(3)`-constrained homography-to-pose calibration, Hartley-normalized DLT triangulation, SORT tracking, and RK4 aerodynamic ballistics (**31.3 mm** median 3D error vs. `2.7 m` monocular parallax). · [Live demo](https://hawkeye-lite.vercel.app)

## Tools

**Languages:** Python · C++20 · TypeScript · SQL  
**Estimation & vision:** PyTorch · ONNX Runtime · OpenCV · SciPy  
**Systems & deployment:** FastAPI · SQLite WAL · PX4 ULog · Docker · React · Linux

---

[LinkedIn](https://www.linkedin.com/in/aryanhood/) · [Email](mailto:haaryan25@gmail.com)
