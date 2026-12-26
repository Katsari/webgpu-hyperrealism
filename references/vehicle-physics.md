# Per-wheel vehicle physics and two-way terrain coupling

How to build believable, weighty, off-road and on-road per-wheel vehicle physics in WebGPU worlds, avoiding floaty arcade boxes and stiff spring-ray bugs.

## 1. Engine architecture: WASM rigid-body and WebGPU compute coupling

Do not write a full rigid-body solver from scratch in JS if you are building a game or multi-vehicle simulation. Run a proven WASM physics engine at a **fixed high-frequency timestep** and couple it cleanly to WebGPU:

- **Primary Choice (AAA Vehicles & Off-Road):** **JoltPhysics.js** (`jrouwe/JoltPhysics.js`, C++ -> WASM, same engine as *Horizon Forbidden West*).
  - Native `VehicleConstraint` + `WheeledVehicleController` (also supports tracked vehicles & motorcycles).
  - Built-in wheel **cylinder/sphere shapecasts** (prevents wheels snagging on curbs/rocks like thin raycasts do), anti-roll bars, engine torque curve, automatic/manual gearbox, clutch, and open/locked differentials.
- **Lightweight Alternative (Clean TS/ES Modules):** **Rapier** (`@dimforge/rapier3d-compat`, Rust -> WASM).
  - Built-in `DynamicRayCastVehicleController` with per-wheel suspension length, stiffness, damping, and friction slip. Ideal for fast prototyping or React Three Fiber / TypeGPU integrations.
- **Fixed Timestep & Interpolation:**
  - Step vehicle physics at **120 Hz to 240 Hz** (e.g., `dt = 1/120` or `2-4` substeps per 60 FPS frame) so stiff suspension springs and tire slip ratios never explode numerically.
  - Interpolate chassis and wheel transforms (`lerp`/`slerp` between `prevState` and `currState`) before uploading to WebGPU uniform/storage buffers.

## 2. Per-wheel suspension mechanics

Each wheel `i` independently evaluates its contact with the terrain (heightfield + deformation RT):

1. **Contact Query:** Cast a **cylinder or sphere sweep** (preferred) or multi-ray fan along the local suspension axis from hardpoint to `maxTravel`.
2. **Spring + Asymmetric Damper Force:**
   - Compression: `x = restLength - currentLength`
   - Compression velocity: `v = (x - prevX) / dt`
   - **Asymmetric damping is critical for realism:** Use softer damping on **bump** (`v > 0`, absorbing rocks/ruts) and stronger damping on **rebound** (`v < 0`, preventing pogo-stick bouncing):
     `F_susp = max(0.0, k_spring * x + (v > 0 ? c_bump : c_rebound) * v)`
   - Add a **bump-stop** progressive stiffness multiplier when `x > 0.85 * maxTravel` so the chassis never clips through the wheel arch.
3. **Anti-Roll Bars (Sway Bars):**
   - Pair left/right wheels on each axle: `F_antiRoll = k_arb * (compressionLeft - compressionRight)`.
   - Apply `-F_antiRoll` to the more compressed wheel and `+F_antiRoll` to the less compressed wheel. Keeps body roll crisp during cornering while allowing independent articulation off-road.

## 3. Tire model (Pacejka Magic Formula / Brush model + friction ellipse)

Realistic handling depends on **slip**, not instant velocity clamping:

- **Longitudinal Slip Ratio (`kappa`):**
  `kappa = (wheelAngularVel * wheelRadius - v_long) / max(abs(v_long), v_min)`
  (Use a small `v_min ~ 0.5 m/s` or low-speed relaxation length so tires don't oscillate at standstill.)
- **Lateral Slip Angle (`alpha`):**
  `alpha = -atan2(v_lat, max(abs(v_long), v_min))`
- **Pacejka Magic Formula (Simplified Per-Surface):**
  `F(s) = F_z * D * sin(C * atan(B * s - E * (B * s - atan(B * s))))`
  - **Asphalt:** High `B ~ 10-12`, `D ~ 1.0 - 1.15` (sharp grip peak, crisp drift breakaway).
  - **Dirt / Gravel:** Medium `B ~ 6`, `D ~ 0.75` (wide forgiving slip peak).
  - **Sand / Snow:** Low `B ~ 4`, `D ~ 0.55 - 0.65` (gradual buildup, high rolling resistance).
  - **Wet Mud:** Very low `B ~ 3`, `D ~ 0.35 - 0.45` (early wheelspin, heavy lateral slide).
- **Combined Slip (Friction Ellipse):**
  - A tire cannot deliver 100% braking/acceleration AND 100% cornering simultaneously. Normalize the combined slip vector `(kappa / kappa_peak, alpha / alpha_peak)` so longitudinal and lateral forces share the total available grip `mu * F_z`.
- **Load Sensitivity:** Grip does not scale perfectly linearly with vertical load `F_z`; slight sub-linear scaling (`F_z^0.9`) makes weight transfer during braking/turn-in feel authentic.

## 4. Two-way coupling with mud, sand, snow, and water

Two-way terrain coupling makes off-road vehicles respond naturally to surface depth and traction (similar to SnowRunner, MudRunner, and Forza Horizon):

1. **Terrain -> Wheel (CPU/WASM reads surface material & depth):**
   - Sample the terrain biome/material map and current deformation depth at each wheel's `(x, z)`.
   - **Sinkage & Rolling Resistance:** In soft mud, deep sand, or deep snow, lower the effective support plane by `sinkage = f(wheelLoad, surfaceSoftness, wheelSpin)` and add a quadratic drag force `F_drag = -c_roll * sinkage * v_wheel` opposing motion.
   - **Water Buoyancy & Hydrodynamic Drag:** When a wheel or chassis sample point dips below `waterHeight(x, z)`, apply upward Archimedes buoyancy (`rho * g * submergedVolume`) and velocity-squared water drag.
2. **Wheel -> GPU (Stamping Deformation & Particles):**
   - Each frame, upload a compact `WheelContact` storage buffer (position, forward dir, width, radius, vertical load `F_z`, slip ratio `kappa`, surface type).
   - **Deformation RT Stamp:** Stamp the tire footprint into the shared **2D Deformation RT** (`references/terrain-and-ground.md`). Higher `F_z` and `abs(kappa)` carve deeper ruts and push higher side rims in mud/snow/sand, and flatten grass along the travel vector.
   - **GPU Particle Spray:** When `abs(kappa) > threshold` or `speed > threshold` on mud/sand/snow/water, spawn GPU particles at the rear contact patch launched along the tire tangent velocity (`omega * R`), inheriting terrain wetness/color.
   - **Dynamic Vehicle Dirt/Wetness Coating:** Track per-wheel splash exposure to gradually blend mud/snow buildup and wet roughness onto the lower chassis and wheel wells in the vehicle PBR shader.

## Verified references and implementations

- **[jrouwe/JoltPhysics.js](https://github.com/jrouwe/JoltPhysics.js):** Official JavaScript/WASM port of Jolt Physics with full TypeScript definitions and vehicle demos.
- **[jrouwe/JoltPhysics](https://github.com/jrouwe/JoltPhysics):** Upstream C++ vehicle documentation and reference implementations (`WheeledVehicleController`, `VehicleConstraint`, tracked & 4WD setups).
- **[dimforge/rapier](https://github.com/dimforge/rapier):** Rust-to-WASM physics engine (`@dimforge/rapier3d-compat`) featuring `DynamicRayCastVehicleController`.
- **[kfarr/aframe-rapier-examples](https://github.com/kfarr/aframe-rapier-examples):** Clean standalone ES module vehicle setup (`rapier-vehicle/`) using Rapier's `DynamicRayCastVehicleController`.
- **[matsuoka-601/Particles4All](https://github.com/matsuoka-601/Particles4All):** Reference for two-way coupling between rigid bodies and WebGPU particle/fluid solvers.
