# Foliage, grass, trees, and bushes pipeline (Ghost of Tsushima style in WebGPU)

Achieves millions of ultra-fine, soft, wind-reactive grass blades plus dense volumetric trees, bushes, ferns, and undergrowth across multi-kilometer terrains at 60+ FPS without alpha-cutout overdraw or "thick plastic clump" artifacts.

---

## Part 1: Grass and pampas (compute-driven + `drawIndirect`)

Never store millions of blades on the CPU or draw static `InstancedMesh` clumps. Generate and cull blades on the GPU every frame.

### Pipeline stages

1. **World-Anchored Tile / Chunk Grid (Camera-Snapped):**
   - Divide the visible radius (60-120 m around camera) into fixed world-space tiles (`8m x 8m` or `16m x 16m`) snapped to world grid coordinates so blades never "swim" when the camera moves.
   - Dispatch compute threads over a jittered sub-grid (`0.06m - 0.12m` spacing -> 70 to 250 blades per m²).
2. **Compute Generation & Culling Pass (WGSL):**
   - Sample terrain heightmap + normal + moisture + canopy-shade + density mask at jittered `(x, z)`.
   - Discard immediately if `density < threshold`, slope too steep, underwater, or outside the 6 camera frustum planes.
   - **Distance-based thinning:** Beyond LOD distance, stochastically cull a smooth percentage using a stable per-blade hash (`hash(gridCell) > densityFalloff(dist)`) while compensating with screen-space width.
   - **Compact visible list:** Use `atomicAdd(&drawArgsHigh.instanceCount, 1u)` (and separate buffers for mid/far LOD) to pack surviving `BladeInstance` structs into contiguous storage buffers.
3. **Indirect Render Pass (`passEncoder.drawIndirect`):**
   - Reset `instanceCount = 0` at frame start; issue **one `drawIndirect` per LOD**.

```wgsl
struct DrawIndirectArgs {
  vertexCount: u32,
  instanceCount: atomic<u32>,
  firstVertex: u32,
  firstInstance: u32,
}

struct BladeInstance {
  posAndHeight: vec4<f32>,   // xyz = world root, w = height (0.18 - 0.85m; pampas 1.1 - 1.6m)
  dirAndTilt: vec4<f32>,     // xy = facing cos/sin, z = bend/tilt, w = width (0.02 - 0.045m)
  clumpAndHash: vec4<f32>,   // xy = clump tint/biome, z = stiffness, w = random seed
}
```

### Geometry: cubic Bezier blades in the vertex shader

Build each blade procedurally from a strip parameterized by `t` in `[0.0, 1.0]` (root to tip) and `side` in `{-1.0, +1.0}`:
- **Control Points:** `P0 = vec3(0)`, `P1 = (0, h*0.35, lean*0.15)`, `P2 = (0, h*0.75, lean*0.55) + wind*0.5`, `P3 = (0, h*cos(bend), h*sin(bend)) + wind`.
- **Analytical Tangent:** Evaluate the derivative `B'(t)` for smooth per-vertex normals; taper width smoothly: `w(t) = baseWidth * (1.0 - pow(t, 1.6))`.
- **LOD Vertex Counts:** `0-15m`: 13-15 vertices | `15-45m`: 7 vertices | `>45m`: 3 vertices fading into terrain albedo.

### Six techniques that make grass soft and dense (not thick plastic)

1. **Continuous Voronoi Clumping (No Empty Gaps):** Evaluate a 2D Voronoi cell in world `(x, z)` (~0.8 - 1.5 m). Blades in the same cell share 30-50% of facing direction, height multiplier, and hue shift while still covering 100% of the ground continuously.
2. **Multi-Octave Height Variation:** Modulate blade height by low-frequency biome noise (tall meadows vs short paths) + Voronoi clump height + per-blade jitter (`±20%`).
3. **Glancing-Angle View-Space Offset (Ghost of Tsushima Trick):** When a thin blade is viewed nearly edge-on, smoothly expand/rotate its side vector toward camera-right so 2-4 cm blades stay visually full from profile angles without making them physically thick.
4. **Screen-Space Minimum Width (Anti-Shimmer):** Clamp projected blade width in clip space to `>= 0.8 - 1.2 px` at distance and pair with **MSAA 4x** or **TAA**.
5. **Rounded + Terrain-Blended Normals + Backlit SSS:** Curve the normal across blade width (`side * 0.35`), blend strongly with `terrainNormal`, and add backlit translucency:
   `translucency = pow(saturate(dot(viewDir, -sunDir)), 3.0) * (0.25 + 0.75 * t) * sunColor * tipColor`
6. **Terrain Color Blending + Fake Root AO:** Mix ground colormap at `t = 0` into blade color (`smoothstep(0.0, 0.35, t)`) and multiply by fake root AO (`mix(0.25, 1.0, smoothstep(0.0, 0.65, t))`).

---

## Part 2: Trees (procedural generation, volumetric canopies, and 100k+ forest scaling)

Naive trees look like plastic lollipops or flat intersecting X-cards. Use this full pipeline:

### 1. Trunk and branch geometry
- **Procedural Generation:** Use **Weber-Penn** parametric branching or Space Colonization (`dgreenheck/ez-tree`, `SkyeShark/SeedThree`) so trunks taper organically with gnarliness, knot twists, and **flared roots** (critical so trunks look anchored in dirt, never stuck in like poles).
- **Bark Shading:** Triplanar or cylindrical UV bark PBR + **world-up moss/snow mask** (`smoothstep(0.55, 0.85, worldNormal.y)`) + cavity darkening at branch junctions + height-based wetness/mud near the soil.

### 2. Volumetric canopy shading (Ghibli / Ghost of Tsushima look)
- **Spherical / Dome Normal Transfer (Mandatory):** Replace raw flat leaf-card normals with vectors pointing outward from the crown (or sub-canopy cluster) center:
  `canopyNormal = normalize(mix(localLeafNormal, normalize(vertexLocalPos - crownCenter), 0.75))`
  Blending with the crown normal eliminates harsh per-card shadows and makes the whole tree light like a soft, sculptural volume.
- **Inner-Crown Ambient Occlusion:** Bake normalized distance from crown center (`ao = smoothstep(0.15, 1.0, length(pos - crownCenter) / crownRadius)`) into vertex color `A`. Darken interior leaves deeply so outer sunlit leaf clusters pop with depth.
- **Two-Sided Backlit Translucency (SSS):** Add warm golden-green transmission when looking through leaves toward the sun (`pow(saturate(dot(viewDir, -sunDir)), 4.0) * leafThicknessMask * sunColor`).
- **Transparency Without Sorting Artifacts:** Never use standard alpha blending for dense leaf cards. Use **Alpha-to-Coverage (`alphaToCoverageEnabled: true` with MSAA 4x)** or **Hashed Alpha Testing** (paired with TAA) so edges stay soft with exact depth writes.

### 3. Three-level hierarchical wind (vertex shader)
Drive all vegetation from the **exact same global 2D Wind Field** as the grass so gusts sweep visibly across grass, bushes, and treetops together:
1. **Trunk Sway (Low Freq):** Bend entire tree by `pow(heightRatio, 1.8) * gustStrength`, phased by tree world `(x, z)` so neighboring trees don't move in robotic sync.
2. **Primary Branch Bobbing (Med Freq):** Stored in vertex color `R` (branch distance from trunk) + phase offset in `B`.
3. **Leaf Cluster Flutter (High Freq):** Stored in vertex color `G` (outer leaf edge mask), oscillating along leaf normal.

### 4. Scaling to vast forests (100,000+ trees via GPU culling + Octahedral Impostors)
- **LOD0 (`0 - 40m`):** Full trunk/branches + high-detail leaf cluster cards.
- **LOD1 (`40 - 120m`):** Reduced branch mesh + larger leaf cards (50-70% fewer triangles).
- **LOD2 (`120m - Horizon`), Octahedral Impostors:** Replace the entire tree with **one camera-facing quad** sampling a pre-baked `8x8` (or `12x12`) **octahedral atlas** (albedo + world/view normal + depth) generated once per species at startup or build time. Blends the 3 nearest octahedral views smoothly as the camera orbits.
- **Dithered LOD Crossfade (Zero Popping):** Over a 10-15 m transition band, crossfade LODs using screen-space **Interleaved Gradient Noise / Blue Noise discard** so trees morph invisibly into impostors.

---

## Part 3: Bushes, shrubs, ferns, and layered ground cover

Real wilderness never jumps straight from short grass to tall trees. Layer **4 ecological strata** using one GPU compute scatterer:

1. **Ground Litter (`0 - 5cm`):** Moss patches, fallen leaves, pine needles, small pebbles (terrain splat + cheap instanced quads hugging the heightmap).
2. **Low Undergrowth (`5 - 25cm`):** Clover, wildflowers (subtle accent colors: white, pale yellow, lavender, red spider lilies), dead twigs.
3. **Mid Stratum (`25 - 150cm`):** Dense grass, ferns (curved pinnate fronds with backlit SSS), riverside reeds, tall pampas plumes (high-contrast bright tips catching rim light), and **multi-stem woody bushes/shrubs**.
   - **Bushes:** Apply the exact same **spherical canopy normal transfer** + inner-core AO + Alpha-to-Coverage as trees.
   - **Interactive Push-Aside:** Sample the shared **2D Deformation RT** (or nearest vehicle/player capsule) in the bush/fern vertex shader to push branches radially away from tires or footsteps with damped spring recovery.
4. **Wind-Borne Ambient Particles:** Spawn GPU particles (falling autumn leaves, cherry petals, pollen, dandelion seeds) advected by the exact same 2D/3D wind field and swirling in vehicle wakes.

### Ecological biome scattering rules (compute shader)

Never scatter vegetation with uniform `random()`. Drive placement from terrain channels:
- **Slope (`terrainNormal.y`):** Steep cliffs (`< 0.65`) -> bare rock + sparse cliffside shrubs; gentle slopes -> lush grass and trees.
- **Altitude:** Lowlands -> deciduous trees, reeds, tall grass; mid-elevation -> pines/conifers, ferns; alpine -> wind-stunted bushes, rocky tundra, snow.
- **Moisture / Distance to Water:** Near rivers/lakes -> reeds, ferns, mossy boulders, darker lush greens; dry ridges -> golden/amber dry grass.
- **Canopy Shade Mask (Tree-to-Grass Coupling):** Stamp tree crown footprints into a low-res biome/shade texture. Under dense canopies, reduce tall grass density and increase ferns, moss, and fallen leaves so bright meadow grass never clips unnaturally through dark forest floors.

---

## Verified references and implementations

- **Eric Wohllaib (Sucker Punch, GDC 2021):** *"Procedural Grass in 'Ghost of Tsushima'"*: compute generation, cubic Bezier blades, Voronoi clumping, glancing-angle offset, fake root AO, vertex LODs.
- **Jahrmann & Wimmer (2017):** *"Responsive Real-Time Grass Rendering for General 3D Scenes"*: compute culling + Bezier + indirect draw.
- **[CIS565-Fall-2022/Project5-Vulkan-Grass-Rendering](https://github.com/CIS565-Fall-2022/Project5-Vulkan-Grass-Rendering):** Clean GPU implementation of Jahrmann & Wimmer (1:1 portable to WGSL/TypeGPU).
- **[toji/webgpu-bundle-culling](https://github.com/toji/webgpu-bundle-culling):** Canonical WebGPU frustum culling + `drawIndirect` buffer setup.
- **[dgreenheck/ez-tree](https://github.com/dgreenheck/ez-tree):** Procedural tree generator (trunk tapering, gnarliness, branching, bark PBR, leaf distribution, multi-tier LOD).
- **[SkyeShark/SeedThree](https://github.com/SkyeShark/SeedThree):** Open-source WebGPU procedural tree & plant generator (38+ species, Weber-Penn & L-systems, wind, LODs, glTF export).
- **[agargaro/octahedral-impostor](https://github.com/agargaro/octahedral-impostor):** Massive forest rendering (100k+ trees) using Octahedral Impostors + `meshoptimizer` + distance culling.
- **[CK42BB/procedural-landscapes-threejs](https://github.com/CK42BB/procedural-landscapes-threejs):** WebGPU compute shader terrain + slope-based instanced vegetation scattering.
- **[software-mansion/typegpu-kit](https://github.com/software-mansion/typegpu-kit):** TypeScript-native WebGPU compute utilities for typed foliage/particle compute pipelines.
