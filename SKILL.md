---
name: webgpu-hyperrealism
description: Use when building, designing, or upgrading realistic WebGPU simulations, natural environments, or 3D open-world games (grass, trees, bushes, vegetation, water, ocean, mud, sand, snow, terrain, per-wheel vehicle physics, sky, volumetric clouds, lighting, or post-processing) in TypeGPU, raw WGSL, Three.js WebGPU/TSL, or wgpu.
---

# WebGPU hyper-realism architecture and pipelines

Production-grade GPU pipelines, shading math, library skill-sync workflows, and verified GitHub reference implementations for photorealistic and painterly-realistic (Ghost of Tsushima style) WebGPU scenes, physics simulations, and full 3D open-world games.

## Step 0: Sync exact library skills first (`@tanstack/intent` + companion skills)

WebGPU, TypeGPU, TypeGPU Kit, and Three.js TSL evolve rapidly; relying on model memory causes deprecated imports (`three/nodes`, `timerGlobal`), broken WGSL layouts, and outdated APIs. **Before writing code in a project**, sync the exact version-matched skills for the installed packages:

1. **Auto-install versioned npm package skills via `@tanstack/intent`** (`tanstack/intent` scans `node_modules` for intent-enabled packages like `typegpu`, `@typegpu/kit`, etc. and wires their exact `SKILL.md` into `AGENTS.md` / `CLAUDE.md`):
   ```bash
   # Use the project's package manager (add --dry-run to preview, --map for explicit task routing)
   npx @tanstack/intent@latest install
   # or: bunx @tanstack/intent@latest install
   # or: pnpm dlx @tanstack/intent@latest install
   ```
2. **Pull community WebGPU / Three.js / Game-Dev skills** when using Three.js WebGPU/TSL or building a full game (for libraries that do not yet bundle `@tanstack/intent` skills in npm):
   - **Three.js WebGPU + TSL syntax:** `dgreenheck/webgpu-claude-skill` (`webgpu-threejs-tsl`: `WebGPURenderer`, `Fn`, `If`, `Loop`, storage buffers, compute nodes).
   - **Modern Three.js (`r186+`):** `npx skills add cloudai-x/threejs-skills` (`HDRLoader`, `Timer`, `RenderPipeline`) or `npx skills add full-stack-skills/threejs-skills` (18 modular skills).
   - **Game director and playable architecture:** `majidmanzarpour/threejs-game-skills` (`threejs-game-director`: decoupled gameplay loop, VFX, asset workflow, UI, visual debug loop).
   - **Procedural WebGPU nature & screenshot validation:** `linegel/threejs-complete-set-of-skill` (25+ WebGPU/TSL nature skills with automated screenshot verification).

## Core architectural rules

LLMs fail at WebGPU realism because they default to WebGL 1.0 habits: CPU-side loops, small `InstancedMesh` counts with thick flat geometry, naive flat normals, zero GPU culling, and uncalibrated lighting. Enforce these four rules:

1. **GPU-driven everything:** Generate, scatter, simulate, cull, and build `DrawIndirectArgs` in compute shaders. Never stream per-blade, per-tree, or per-particle transforms from JS each frame.
2. **Continuous visual cohesion:** Blend ground color into grass roots, transfer spherical normals onto tree/bush canopies, drive vegetation density from altitude/slope/moisture/canopy-shade masks, project cloud shadows onto the world, and sample the same Atmosphere Aerial Perspective 3D LUT across terrain, water, and foliage.
3. **Decoupled game-ready architecture:** Separate fixed-timestep physics/gameplay (`120-240 Hz`), GPU resource/compute management, render passes, audio/VFX, and UI so any prototype scales cleanly into a full game.
4. **Closed visual verification loop:** Always verify in a real WebGPU browser with automated screenshots at 3 angles + zero WebGPU/WGSL console validation errors.

## Stack selection matrix

| Goal | Recommended Stack | Why |
|---|---|---|
| Pure physics simulations (water, mud, sand, snow, particles) | **TypeGPU + TypeGPU Kit** (`software-mansion/TypeGPU`, `software-mansion/typegpu-kit`) | `'use gpu'` TypeScript shaders catch struct padding and CPU-GPU mismatches via `tsc`; Kit provides neighbor grids, radix sort, PBR, and post-processing. |
| Standalone zero-overhead graphics demos / custom renderers | **Raw WebGPU + WGSL** + `wgpu-matrix` | Zero engine abstraction; direct control over `drawIndirect`, 3D storage textures, and compute passes. |
| Full 3D games / open worlds (glTF, cameras, UI, ecosystem) | **Three.js `WebGPURenderer` + TSL** (`three/webgpu`, `three/tsl`) | Huge ecosystem + compute nodes. Always enforce synced `three/tsl` skills (`Fn`, `storage`, `If`, `time`, `deltaTime`). |
| Full games with heavy rigid-body / vehicle physics | **JoltPhysics.js** (`jrouwe/JoltPhysics.js`) or **Rapier** (`@dimforge/rapier3d-compat`) in WASM + **TypeGPU / WebGPU** | Fixed-timestep 120-240 Hz vehicle suspension and collision in WASM, synced to WebGPU storage buffers and two-way coupled to GPU terrain/fluid deformation. |
| Maximum native-speed sim compiled to browser | **Rust `wgpu`** or **C++ Dawn/Emscripten** -> WASM + WebGPU | Strictest compiler feedback; best for large custom engines. |

## Master frame graph (full world or game)

Execute passes in this exact order so every subsystem shares consistent lighting, deformation, wind, and shadows:

```text
1. CPU / WASM Fixed Timestep (120-240 Hz substepping)
   └─ Vehicle physics (per-wheel suspension, tire slip, chassis) + rigid bodies + gameplay state
   └─ Upload chassis/wheel poses + wheel/player contact stamps to GPU storage buffers

2. Compute Pass A: World State & Simulation
   ├─ Deformation RT update (2D world-anchored clipmap around camera/vehicle:
   │    snow depth, mud ruts, sand tracks, crushed grass/bush bend vectors)
   ├─ Fluid / Granular step (FFT Ocean butterfly IFFT OR MLS-MPM P2G -> Grid -> G2P)
   └─ Wind field update (2D scrolling gust texture + local vehicle/character wake)

3. Compute Pass B: Atmosphere & Culling
   ├─ Sky LUTs (Transmittance once; Multi-Scattering, Sky-View, Aerial Perspective 3D LUT per sun change)
   ├─ Terrain CDLOD / Clipmap patch culling -> Terrain DrawIndirectArgs
   ├─ Grass & Ground-Cover chunk generation + Frustum/Distance culling + atomicAdd -> DrawIndirectArgs
   └─ Trees & Bushes chunk culling + LOD assignment (Full -> Simplified -> Octahedral Impostors)

4. Shadow Passes
   ├─ Cascaded Shadow Maps (3-4 cascades with texel snapping to kill shimmer)
   └─ Cloud shadow map projection (2D low-res transmittance texture for terrain, grass & trees)

5. Main HDR Geometry Pass (RGBA16F color + Depth32F + MSAA 4x or Motion Vectors for TAA)
   ├─ Terrain (CDLOD/Clipmap, triplanar + stochastic hex-tiling, height splats, deformation displacement)
   ├─ Vehicles, rocks, structures (PBR + wetness/mud/snow coating from height & wheel splash)
   ├─ Trees, Bushes & Undergrowth (3-level wind, spherical canopy normals, hashed alpha / A2C, backlit SSS, impostors)
   ├─ Grass & Pampas (single drawIndirect per LOD, Bezier blades, rounded/terrain normals, backlit SSS)
   └─ Sky dome (samples Sky-View LUT)

6. Transparent & Volumetric Passes
   ├─ Water / Ocean (depth buffer refraction, Beer-Lambert absorption, caustics, Jacobian foam, SSR/sky reflection)
   ├─ Screen-Space Fluid Rendering (MLS-MPM splashes/mud/water: depth -> narrow-range filter -> shaded surface)
   ├─ Wind-borne ambient particles (falling leaves, petals, pollen, dust, vehicle tire spray)
   ├─ Volumetric Clouds (quarter-res raymarch + blue-noise jitter + temporal reprojection + upsample)
   └─ Aerial Perspective & Volumetric Fog froxel compositing

7. Post-Processing Compute / Fullscreen Chain
   ├─ GTAO / SSAO (grounding contact shadows)
   ├─ Auto-Exposure (luminance histogram compute pass)
   ├─ Physically-Based Bloom (dual Kawase / mip chain with Karis anti-firefly average)
   ├─ TAA Resolve (mandatory if using thin sub-pixel grass/foliage without MSAA 4x)
   └─ Tone Mapping (AgX or ACES Filmic) + subtle color grading LUT -> sRGB swapchain
```

## LLM failure modes to prevent

| Subsystem | Default LLM Mistake | Mandatory Fix |
|---|---|---|
| **Grass** | 20k thick flat triangles, random noise per blade, flat normals, hard root seam | Compute chunks + `drawIndirect`, cubic Bezier 2-3 LODs, 2-4 cm thin blades, continuous Voronoi clumping, glancing-angle offset, screen-space 1px widening, rounded + terrain-blended normals, fake root AO, backlit SSS, terrain color blend. |
| **Trees & Bushes** | Lollipop spheres/cones, flat leaf cards with harsh shadows, uniform scattering, sudden LOD pops | Procedural branching (`ez-tree` / Weber-Penn) with root flares, spherical/dome canopy normals + inner-crown AO + backlit SSS, Alpha-to-Coverage / hashed alpha, 3-level hierarchical wind, ecological biome scattering (altitude/slope/moisture/canopy-shade), Octahedral Impostors + dithered LOD crossfade. |
| **Water** | Flat scrolling normal map on a plane with fake sine waves | Large water: multi-cascade Tessendorf/JONSWAP FFT + Beer-Lambert absorption + depth refraction + Jacobian foam. Interactive water: MLS-MPM + Screen-Space Fluid Rendering (Narrow-Range filter). |
| **Mud / Sand / Snow** | Static flat texture with slightly different roughness | Shared 2D Deformation RT around camera/vehicle (ruts + displaced rim ridges) + material-specific micro-shading (snow SSS + micro-sparkle, wet mud roughness drop + specular sheen, sand aeolian ripples + Drucker-Prager MLS-MPM). |
| **Terrain** | Uniform high-poly grid with visible tiling textures | CDLOD or Geometry Clipmaps with vertex morphing + triplanar mapping + stochastic hex-tiling + height-based splat blending. |
| **Vehicles** | Box collider sliding on ground or stiff single-ray spring | Jolt/Rapier per-wheel shapecasts, asymmetric bump/rebound dampers, anti-roll bars, Pacejka/Brush friction ellipse, and two-way terrain coupling (sinkage/drag in mud/sand/snow). |
| **Sky & Clouds** | Static skybox gradient + alpha-blended billboard puffs | Hillaire 2020 4-LUT atmosphere + Nubis 3D Perlin-Worley raymarched clouds with Beer-Lambert, powder term, dual-lobe Henyey-Greenstein, temporal reprojection, and projected cloud shadows. |
| **Lighting / AA** | Raw linear output clipped to 1.0, shimmering thin foliage | Linear HDR (`rgba16float`) pipeline, CSM with texel snapping, AgX/ACES tone mapping, MSAA 4x or TAA. |

## Reference modules (load only what your scene needs)

1. **[references/physics-equations-and-engines.md](references/physics-equations-and-engines.md):** Existing WASM physics engines first (**JoltPhysics.js**, **Rapier**, **Havok**), exact governing equations and academic papers (**MLS-MPM** Hu 2018, **Drucker-Prager** sand Klár 2016, **Stomakhin** snow 2013, **Herschel-Bulkley** mud, **XPBD/PBF** Macklin 2016, **Tessendorf/JONSWAP** and **Shallow Water Equations**, **Pacejka** and **Bekker-Wong** terramechanics), CFL substepping, and zero-stall CPU-GPU two-way coupling.
2. **[references/foliage-and-grass.md](references/foliage-and-grass.md):** Ghost of Tsushima grass pipeline (compute culling, `drawIndirect`, cubic Bezier LODs, Voronoi clumping, glancing-angle offset, screen-space widening, shading, wind, interaction) plus full vegetation ecosystem: **trees, bushes, ferns, wildflowers, pampas grass, spherical canopy normals, 3-level wind, biome scattering, and Octahedral Impostors**.
3. **[references/fluids-and-granular.md](references/fluids-and-granular.md):** Water (FFT JONSWAP oceans and MLS-MPM + SSFR splashes), Sand (Drucker-Prager plasticity, ripples, sparkle), Mud (viscoplasticity, wetness, ruts), and Snow (real-time deformation tracks, rims, SSS, glints).
4. **[references/terrain-and-ground.md](references/terrain-and-ground.md):** CDLOD and Geometry Clipmaps, vertex morphing, triplanar and stochastic hex-tiling, height-blended splatmaps, micro-detail normals, and the shared GPU Deformation Render Target.
5. **[references/vehicle-physics.md](references/vehicle-physics.md):** Per-wheel suspension, Pacejka/Brush tire forces, JoltPhysics.js and Rapier WASM integration, fixed-timestep sync to WebGPU, and two-way coupling with mud, sand, snow, and water.
6. **[references/atmosphere-lighting-post.md](references/atmosphere-lighting-post.md):** Hillaire 2020 sky LUTs, Nubis volumetric clouds, CSM texel snapping, cloud shadows, GTAO, volumetric fog, auto-exposure, bloom, TAA, and AgX/ACES tone mapping.
7. **[references/hero-assets-and-ai-3d.md](references/hero-assets-and-ai-3d.md):** 3-tier Hero asset pipeline (CC0 PBR libraries like Poly Haven and ambientCG, native AI 3D generators like TRELLIS.2 and Hunyuan3D, Blender MCP strictly for mesh prep, wheel-splitting, LODs, and baking, and `gltf-transform` optimization).
8. **[references/native-engines-and-bevy.md](references/native-engines-and-bevy.md):** Appendix comparing native engines (Bevy, Godot 4, Unity, UE5) vs WebGPU for AI coding agents, including full **Bevy + BRP MCP (`bevy_brp_mcp` + `bevy_manual_mcp`)** setup and verified Bevy nature and physics crates (`avian3d`, `bevy-grass`, `bevy_terrain`).

## Verification checklist before declaring done

- **Zero WebGPU validation errors:** Check browser console for WGSL compile errors, bind group mismatches, or unaligned uniform buffers (`16-byte` alignment rules in WGSL `uniform` address space).
- **Performance budget:** Target < 16.6 ms (60 FPS) at 1080p/1440p; inspect GPU timestamp queries per pass when supported (`timestamp-query`).
- **Visual inspection at 3 angles (mandatory screenshots):**
  1. Close-up at ground level (blade thinness, root-to-ground blend, bush/trunk grounding, snow/mud track rims, wheel contact).
  2. Mid-range glancing angle (grass fullness, tree canopy volume/SSS, anti-aliasing shimmer, wind wave coherence, water refraction).
  3. High overview / horizon (LOD transitions & octahedral impostor crossfade, terrain anti-tiling, aerial perspective, cloud shadows on terrain).
