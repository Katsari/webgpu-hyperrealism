# Physics Equations, Research Models & Engine Architecture (WebGPU + WASM)

Use battle-tested WASM physics engines for rigid bodies, vehicles, joints, and character collisions. Reserve custom WebGPU compute shaders for continuum media (fluids, sand, mud, snow, wind, foliage) and couple them cleanly without stalling the GPU.

---

## 1. Golden Rule: Existing Physics Engines First

Never hand-roll a 3D rigid-body collision detector, GJK/EPA solver, or multi-wheel constraint solver in JS/TS. Use an existing WASM engine and stream transforms to WebGPU:

| Need | Recommended Engine | Key Capabilities |
|---|---|---|
| **Vehicles, off-road, complex constraints, AAA scale** | **JoltPhysics.js** ([jrouwe/JoltPhysics.js](https://github.com/jrouwe/JoltPhysics.js)) | C++ -> WASM; `VehicleConstraint`, `WheeledVehicleController` (shapecast wheels, gearbox, differentials, anti-roll bars, tanks/motorcycles), soft bodies, rock-solid stacking. |
| **General 3D games, clean TS/ES bundles, determinism** | **Rapier** ([dimforge/rapier](https://github.com/dimforge/rapier), `@dimforge/rapier3d-compat`) | Rust -> WASM; `DynamicRayCastVehicleController`, kinematic character controller, clean TypeScript API, optional cross-platform determinism. |
| **Babylon.js projects** | **Havok WASM** (`@babylonjs/havok`) | Native Babylon integration, fast rigid bodies and constraints. |
| **Continuum fluids, mud, sand, snow, cloth, 100k+ particles** | **WebGPU Compute (TypeGPU / WGSL)** | MLS-MPM, XPBD/PBF, Shallow Water Equations (SWE), or FFT Ocean coupled two-way with the WASM rigid-body engine. |

---

## 2. Governing Equations & Research Models by Medium

### A. Unified Continuum Media — MLS-MPM (Hu et al., SIGGRAPH 2018)
*Paper:* Hu et al., *"A Moving Least Squares Material Point Method with Displacement Discontinuity and Two-Way Rigid Body Coupling"* (SIGGRAPH 2018).
*WebGPU Reference:* [matsuoka-601/Splash](https://github.com/matsuoka-601/Splash).

One single WebGPU compute pipeline (P2G -> Grid Update -> G2P) simulates **water, sand, snow, and mud** simply by swapping the constitutive stress function $\mathbf{P}(\mathbf{F}_p)$:

- **Deformation Gradient Update (G2P):**
  `F_new = (I + dt * C_p) * F_old` (where `C_p` is the APIC affine velocity matrix, `dt` is substep time).
- **Stress-to-Grid Momentum Transfer (P2G):**
  `stress = -dt * (4.0 / (dx * dx)) * V0 * P(F_p) * transpose(F_p)`
  Transfer `m_p * (v_p + C_p * (x_i - x_p)) + stress * (x_i - x_p)` using quadratic B-spline weights `w_ip` over the `3x3x3` grid stencil.

**Constitutive Models (Plug into `P(F_p)`):**
1. **Water (Weakly Compressible Tait Equation of State):**
   - Track scalar volume ratio `J = det(F)` (clamp `J >= 0.1` for stability).
   - Pressure: `p = K * (pow(J, -gamma) - 1.0)` with `gamma = 7.0`, bulk modulus `K` tuned to sound speed `c_s ~ 10 * v_max`.
   - Stress: `P = -p * J * inverseTranspose(F)` + small dynamic viscosity term `mu * (C + transpose(C))`.
2. **Sand (Drucker-Prager Granular Plasticity — Klár et al., SIGGRAPH 2016):**
   - *Paper:* Klár et al., *"Drucker-Prager Elastoplasticity for Sand Animation"* (SIGGRAPH 2016).
   - Compute SVD `F = U * diag(sigma) * V^T`; convert to Hencky strain `eps = log(sigma)`.
   - Project `eps` onto the **Drucker-Prager yield cone** governed by internal friction angle `phi` (`30° - 35°` for dry sand, `alpha = sqrt(2/3) * 2*sin(phi) / (3 - sin(phi))`).
   - Reconstruct `F = U * diag(exp(eps_projected)) * V^T`. Produces authentic avalanches, angle of repose, and wheel shear.
3. **Snow (Elasto-Plasticity — Stomakhin et al., SIGGRAPH 2013):**
   - *Paper:* Stomakhin et al., *"A Material Point Method for Snow Simulation"* (SIGGRAPH 2013, Disney *Frozen*).
   - Fixed Corotated Neo-Hookean elasticity with singular value clamping:
     `sigma_clamped = clamp(sigma, 1.0 - theta_c, 1.0 + theta_s)` (`theta_c ~ 0.025` critical compression, `theta_s ~ 0.0075` critical stretch).
   - Exponential hardening as snow compacts: `hardening = exp(xi * (1.0 - J_p))` (`xi ~ 10.0`, `J_p` = plastic volume ratio).
4. **Mud (Viscoplastic Herschel-Bulkley / Bingham Plastic):**
   - Combines a yield stress `tau_y` (stays solid/sticky under low shear) with shear-thinning viscosity `mu_eff = tau_y / max(shearRate, eps) + K * pow(shearRate, n - 1.0)` (`n ~ 0.4 - 0.7`). Under spinning tires, shear exceeds `tau_y` and mud liquefies/splatters.

---

### B. Constraint-Based Unified Physics — XPBD & PBF
*Papers:*
- Macklin, Müller & Chentanez, *"XPBD: Position-Based Simulation of Compliant Constrained Dynamics"* (MIG 2016).
- Macklin & Müller, *"Position Based Fluids"* (SIGGRAPH 2013).
*WebGPU Reference:* [matsuoka-601/Particles4All](https://github.com/matsuoka-601/Particles4All).

Best for **deformable tires, ropes, cables, cloth, soft bodies, and fast interactive fluids** without stiff-spring explosions:
- **Compliance-scaled Lagrange multiplier:**
  `alpha_tilde = alpha / (dt * dt)` (where `alpha = 1 / stiffness` in physical units).
  `dLambda = (-C(x) - alpha_tilde * lambda) / (sum(w_i * |grad_i C|^2) + alpha_tilde)`
  `dx_i = w_i * dLambda * grad_i C` (where `w_i = 1 / m_i`).
- **Why XPBD beats classic PBD:** Stiffness is completely independent of iteration count and timestep size.

---

### C. Large-Scale Water & Ocean Physics
*Papers:*
- Jerry Tessendorf, *"Simulating Ocean Water"* (SIGGRAPH 2001).
- Hasselmann et al. (1973) **JONSWAP** spectrum + Horvath (2015) *"Empirical Directional Wave Spectra for Computer Graphics"*.
- **Dispersion Relation (Deep + Shallow Water):** `omega(k) = sqrt(g * k * tanh(k * waterDepth))` (`g = 9.81 m/s²`, `k = |wavevector|`).
- **Shallow Water Equations (SWE — for interactive rivers, streams, ponds & vehicle wakes on a 2D grid):**
  - Mass conservation: `dh/dt + div(h * u) = 0`
  - Momentum conservation: `du/dt + (u · grad)u + g * grad(h + b) = -friction * u` (`h` = water depth, `b` = terrain bed elevation).
  - Extremely cheap in a 2D WGSL compute pass (`512x512` grid runs in `< 0.2 ms`) and interacts directly with moving vehicles/boats.

---

### D. Vehicle Dynamics & Off-Road Terramechanics
*Papers:*
- Hans Pacejka, *"Tire and Vehicle Dynamics"* (Magic Formula).
- M. G. Bekker / J. Y. Wong, *"Terramechanics and Off-Road Vehicle Engineering"*.

1. **Suspension Spring-Damper (Asymmetric):**
   - `F_susp = k * x + c * v` where critical damping is `c_crit = 2 * sqrt(k * m_corner)`.
   - Tune damping ratio `zeta = c / c_crit`: **bump** `0.25 - 0.45` (absorbs impacts smoothly), **rebound** `0.55 - 0.85` (kills bouncing).
2. **Pacejka Magic Formula (Per-Wheel Tire Grip):**
   - `F(s) = F_z * D * sin(C * atan(B * s - E * (B * s - atan(B * s))))`
   - Combine longitudinal slip ratio `kappa` and lateral slip angle `alpha` via the **friction ellipse** so accelerating/braking reduces lateral cornering grip naturally.
3. **Bekker-Wong Soft-Soil Sinkage (Mud, Sand, Deep Snow):**
   - Pressure-sinkage law: `p(z) = (k_c / b + k_phi) * pow(z, n)` (`b` = tire width, `z` = sinkage depth, `k_c, k_phi, n` = cohesive/frictional soil constants).
   - Compaction rolling resistance opposing wheel motion: `R_c = b * (k_c / b + k_phi) * pow(z, n + 1) / (n + 1)`.
   - Feed `z` directly into both the WASM wheel support height AND the GPU **2D Deformation RT** rut depth so visuals and handling match 1:1.

---

## 3. Numerical Stability & Non-Stalling CPU-GPU Coupling

Follow these four engineering rules so simulations never explode or stutter:

1. **Symplectic (Semi-Implicit) Euler:** Always update velocity first (`v += a * dt`), then position (`x += v_new * dt`). Never use naive explicit Euler (`x += v_old * dt`) for springs, suspensions, or particles.
2. **CFL Substepping for GPU Solvers:** Keep `dt <= 0.5 * dx / v_max`. For MLS-MPM, run **4 to 10 compute substeps per rendered frame** (`dt ~ 0.0002 - 0.0005 s`) inside a single command encoder before rendering.
3. **Fixed-Timestep Accumulator for WASM Physics:** Step Jolt/Rapier at **120 Hz or 240 Hz** (`fixedDt = 1/120`), clamp frame `deltaTime <= 0.05 s` (prevents spiral of death on tab switch), and interpolate visual poses by `alpha = accumulator / fixedDt`.
4. **Zero-Stall Two-Way Coupling (Never `mapAsync` Mid-Frame):**
   - **CPU/WASM -> GPU:** Upload vehicle chassis/wheel contacts, terrain heightfield deltas, and rigid-body collider proxies into a GPU storage buffer each frame (`queue.writeBuffer`).
   - **GPU -> CPU/WASM:** Never block the render loop waiting for `buffer.mapAsync()`. Instead, either:
     - Evaluate analytic/heightfield/SWE forces directly on CPU/WASM from a shared low-res CPU mirror (e.g., `256x256` terrain + water + mud depth grid), OR
     - Use a **double-buffered staging ring** (1-frame latency async readback of tiny aggregate force buffers, e.g., 4 buoyancy/drag `vec4` forces per vehicle) so the GPU stays 100% pipelined.
