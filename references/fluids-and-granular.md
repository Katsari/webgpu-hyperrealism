# Fluids and granular media: water, mud, sand, and snow

Use the right physical solver for the scale of the scene. Do not use particle solvers for a 10 km ocean, and do not use flat normal maps for interactive splashes or tire ruts.

## Solver selection matrix

| Medium | Large Open-World Scale | Close-Up / Interactive Physics |
|---|---|---|
| **Water / Ocean** | Multi-cascade **Tessendorf / JONSWAP FFT** on CDLOD/Clipmap mesh | **MLS-MPM** compute solver + **Screen-Space Fluid Rendering (SSFR)** |
| **Sand** | Heightmap + aeolian ripple detail + **2D Deformation RT** tire/foot tracks + micro-sparkle | **MLS-MPM** with **Drucker-Prager** granular plasticity |
| **Mud** | **2D Deformation RT** ruts & displaced rims + wetness roughness darkening + specular puddles | **MLS-MPM** with **Herschel-Bulkley** viscoplasticity / high viscosity + spray particles |
| **Snow** | **2D Deformation RT** deep tracks & raised rims + subsurface scattering + glint sparkle | **MLS-MPM** elasto-plastic snow (Stomakhin et al. / Disney *Frozen* model) |

---

## 1. Water and ocean (dual pipeline)

### A. Large water and oceans: multi-cascade FFT (Tessendorf / JONSWAP)
1. **Spectrum Compute Pass (`time_spectrum.wgsl`):**
   - Generate 3-4 wave cascades at different spatial scales (e.g., `250m`, `45m`, `8m`, `1.5m`) to completely eliminate visible tiling.
   - Use **JONSWAP** directional spectrum + TMA depth attenuation for realistic wind-driven swells and coastal behavior.
2. **Inverse FFT Compute Pass (`fft.wgsl`):**
   - Run 2D Stockham or Cooley-Tukey radix-2 butterfly passes in workgroup shared memory (`var<workgroup>`) to output displacement `(dx, dy, dz)` and surface slopes `(sx, sz)` textures (`rgba16float`).
3. **Shading & Optics (The Realism Multipliers):**
   - **Beer-Lambert Depth Absorption:** Compare scene depth buffer against water surface depth (`waterDepth = sceneLinearDepth - surfaceLinearDepth`). Attenuate transmitted color exponentially: `transmittance = exp(-waterDepth * vec3(0.45, 0.14, 0.06))` (red absorbs fastest, blue/teal deepest).
   - **Screen-Space Refraction:** Distort scene color UVs by surface normal scaled by `saturate(waterDepth * 0.5)`; clamp UVs to prevent leaking foreground objects above water.
   - **Fresnel Reflection:** Exact Schlick Fresnel (`F0 = 0.02` for water) blending refracted underwater color with SSR + Sky-View LUT reflection.
   - **Jacobian Crest Foam:** Compute the horizontal displacement Jacobian determinant `J = (1 + dDx/dx)(1 + dDz/dz) - (dDx/dz)(dDz/dx)`. Wherever `J < threshold` (folding crests) or `waterDepth < shoreFoamDepth`, blend animated foam texture with foam persistence decay.
   - **Underwater Caustics:** Project animated dual-layer Voronoi/wave caustics onto the submerged terrain depth position, faded by depth and sun angle.
   - **Sun Glitter:** Use LEAN/Toksvig roughness filtering so distant specular highlights sparkle softly instead of aliasing into harsh white blocks.

### B. Interactive water and splashes: MLS-MPM + Screen-Space Fluid Rendering (SSFR)
For rivers, puddles, vehicle water crossings, and splashing fluid:
1. **MLS-MPM Compute Loop (100k - 400k particles in WebGPU):**
   - **Clear Grid** (`vec4<atomic<i32>>` fixed-point or float atomics).
   - **P2G (Particle-to-Grid):** Transfer mass, momentum, and affine velocity (`C` matrix) + stress tensor to `3x3x3` B-spline grid neighbors.
   - **Grid Update:** Apply gravity, boundary conditions, and two-way rigid-body/wheel collision impulses.
   - **G2P (Grid-to-Particle):** Interpolate updated velocities, affine matrix `C`, and advect particle positions.
2. **Screen-Space Fluid Rendering (SSFR; never render raw spheres):**
   - Pass 1: Render particles as camera-facing quad sprites outputting eye-space sphere depth (`r32float`) and thickness (`r16float`).
   - Pass 2: Smooth the depth buffer with a **Narrow-Range Filter** (preserves silhouette edges while removing bumpy spheres, much faster and cleaner than Marching Cubes).
   - Pass 3: Reconstruct view-space normals from filtered depth derivatives (`dFdx`/`dFdy` or finite differences), then apply Beer-Lambert absorption (via thickness buffer), Fresnel sky reflection, and background refraction.

---

## 2. Sand (granular physics and desert/beach realism)

- **Interactive Simulation (MLS-MPM + Drucker-Prager):**
  - Track each particle's deformation gradient `F`. Perform SVD (`F = U * Sigma * V^T`) in WGSL and project singular values onto the **Drucker-Prager yield cone** (controlled by internal friction angle, ~30-35° for dry sand). Sand piles naturally at its angle of repose and shears cleanly under spinning wheels.
- **Large-Scale Sand Terrain Shading:**
  - **Aeolian Micro-Ripples:** Blend directional wind-ripple normal maps modulated by slope (ripples fade on steep slip faces).
  - **Anisotropic Glint / Sparkle:** Hash world-space micro-facets (voronoi/cell grid) to produce tiny view-dependent quartz glints in direct sunlight (faded with distance to prevent shimmer).
  - **Track Deformation:** Stamp depressed tire/foot tracks with raised side rims into the shared **2D Deformation RT** (see `references/terrain-and-ground.md`).

---

## 3. Mud (viscoplasticity, ruts, and wetness)

Mud looks fake when it is only brown dirt. Realistic mud combines **deformation + wetness optics + viscosity**:
- **Interactive Simulation:** High-viscosity MLS-MPM with **Herschel-Bulkley** yield stress (behaves solid under low stress, flows and splatters under spinning wheel shear) + GPU spray particle emitter triggered by wheel slip velocity.
- **Terrain Shading & Wetness Model:**
  - Sample a wetness mask (from puddles, water proximity, or rut depth).
  - **Porosity Darkening:** Wet mud/soil is much darker in albedo (`albedo = pow(albedo, mix(1.0, 1.8, wetness))`) because internal light scattering traps photons.
  - **Roughness Collapse:** Drop roughness sharply (`roughness = mix(0.85, 0.08, wetness)`) and flatten micro-normals inside water-filled ruts so they act like dark mirrors reflecting the sky.
  - **Raised Displaced Rims:** When a tire carves a rut in the Deformation RT, displace the outer rim upward (`+height`) with rougher, clumped normal detail while the rut floor is smoother and wetter.

---

## 4. Snow (deep deformation, rims, SSS, and sparkle)

Snow is one of the highest-impact visuals in WebGPU when shaded properly:
- **Real-Time Snow Deformation RT:**
  - World-anchored `1024x1024` or `2048x2048` `r16float` (or `rg16float`) render target following the camera/vehicle (`50m - 100m` window).
  - Stamp wheel/character silhouettes into the depth channel. Run a tiny blur/rim compute pass so compressed snow pushes up a **raised ridge rim** along the track edges.
  - Tessellate or use high-density CDLOD/clipmap vertices near the camera to displace vertices downward by `depth` and recompute perturbed normals from the Deformation RT gradient.
- **Snow Shading (Why Naive White Snow Looks Like Concrete):**
  - **Subsurface Scattering (Cool Shadows, Warm Highlights):** Snow shadows are never neutral grey; tint shadowed areas slightly cyan/blue from sky ambient + wrap lighting (`wrap = 0.5`), and push sunlit grazing edges slightly warm.
  - **Micro-Crystal Sparkle:** View-dependent stochastic micro-facet normal test (`dot(halfVec, randomMicroNormal) > 0.996`) with tiny cell size and distance fade.
  - **Pressed vs Powder Contrast:** Inside compressed tracks, lower roughness slightly (packed ice sheen) and darken ambient occlusion; untouched powder stays softer and higher roughness (`0.65 - 0.8`).

## Verified references and implementations

- **[matsuoka-601/Splash](https://github.com/matsuoka-601/Splash):** WebGPU MLS-MPM fluid simulation with Screen-Space Fluid Rendering (Narrow-Range depth filter, refraction, reflection).
- **[matsuoka-601/Particles4All](https://github.com/matsuoka-601/Particles4All):** WebGPU unified PBD/XPBD physics coupling fluids and rigid bodies.
- **[Noniv/web-ocean](https://github.com/Noniv/web-ocean):** Vanilla WebGPU + WGSL multi-cascade Tessendorf/JONSWAP FFT ocean, CDLOD quadtree, Jacobian foam, and LEAN sun glitter.
- **[owenyuwono/poseidon](https://github.com/owenyuwono/poseidon):** WebGPU + Three.js TSL Stockham butterfly FFT ocean with JONSWAP/Horvath spectrum and TMA depth correction.
- **[baditaflorin/threejs-water-free](https://github.com/baditaflorin/threejs-water-free):** Three.js WebGPU + TSL ocean with Beer-Lambert absorption, screen-space refraction, caustics, and foam.
- **[directed-games/directed-ocean](https://github.com/directed-games/directed-ocean):** Zero-dependency 3-cascade WebGPU FFT ocean.
- **[Majkejl/fft_water_sim](https://github.com/Majkejl/fft_water_sim):** C++23 + WebGPU (`time_spectrum.wgsl`, `fft.wgsl`) JONSWAP ocean.
- **[Noniv/snowflow_demo](https://github.com/Noniv/snowflow_demo):** WebGPU + WGSL real-time procedural snow rendering, dynamic snow deformation, wakes, and atmosphere.
- **[software-mansion/typegpu-kit](https://github.com/software-mansion/typegpu-kit):** Official TypeGPU Kit examples for Ocean, Falling Sand, and Fluid (double-buffering & atomics).
