# Large-Scale Terrain & Ground Pipeline (WebGPU)

Renders multi-kilometer natural landscapes with crisp close-up ground detail, zero LOD popping, zero visible texture tiling, and a unified dynamic deformation system shared by snow, mud, sand, and grass.

## 1. Geometry LOD: CDLOD vs Geometry Clipmaps

Never render a single high-resolution static grid. Pick one of these two GPU-friendly LOD architectures:

### Option A: CDLOD (Continuous Distance-Dependent LOD) — Best for General Open Worlds
- **Structure:** Quadtree of terrain nodes over the world. Each visible leaf node renders a single reusable `NxN` grid mesh (e.g., `16x16` or `32x32` quads) via instancing or `drawIndirect`.
- **GPU Culling:** A compute shader traverses/evaluates quadtree nodes, performs frustum culling against each node's `(minY, maxY)` AABB, and appends visible nodes into an indirect instance buffer.
- **Vertex Morphing (Zero Popping):** In the vertex shader, compute `morphFactor = saturate((dist - morphStart) / (morphEnd - morphStart))`. Snap odd vertices smoothly toward their even parent-level neighbors before sampling the heightmap. Transitions become 100% invisible.

### Option B: Geometry Clipmaps — Best for Endless Worlds & Fast Sim Prototyping
- **Structure:** Nested concentric square rings (`L0` finest around camera, `L1` 2x scale, `L2` 4x scale, etc.) snapped to each ring's grid step size.
- **Advantage:** Constant vertex count every frame, trivial to implement in WGSL/TypeGPU, zero CPU quadtree management. Use the same vertex morphing near each ring's outer boundary.

## 2. Heightmap & Biome Data on the GPU

- Store terrain elevation in `r16float` or `r32float` heightmaps (either streamed tiles or generated in a compute shader via multi-octave fBm + ridged multifractal + domain warping + hydraulic erosion pass).
- Precompute or compute-bake a **normal + curvature + cavity map** from the heightmap so steep cliffs, gullies, and valleys automatically drive rock/mud/grass placement.

## 3. Killing Texture Tiling & Muddy Ground (Material Shading)

Visible repeating textures destroy realism faster than low polygon counts. Combine these 4 techniques in the terrain fragment shader:

1. **Height-Based Splat Blending (Never Naive Linear Alpha):**
   - Instead of `mix(dirt, rock, weight)`, weight each material by its own heightmap texture (`h_i`) plus its splat weight:
     `w_i = max(0.0, splat_i + heightTex_i - (maxHeight - blendDepth))`
   - Dirt and mud naturally settle *between* rocks and cobblestones instead of fading like translucent ghosts.
2. **Stochastic Texture Bombing (Hex-Tiling):**
   - Break the UV plane into a triangular/hexagonal grid, randomly offset and rotate UVs per cell, and blend the 3 nearest cells with contrast-preserving weights. Completely eliminates macro repetition across kilometers of grass, sand, or snow with only 3 texture taps.
3. **Triplanar Mapping on Steep Slopes:**
   - When `terrainNormal.y < 0.7`, blend X and Z planar projections (`abs(worldNormal)^k`) to prevent ugly stretched UVs on cliffs and ravines.
4. **Dual-Scale Detail (Macro + Micro):**
   - Multiply albedo by a low-frequency macro variation noise (subtle hue/value shifts over 20-80 m) AND blend a high-frequency micro-normal map close to the camera (`< 15 m`) so ground looks tactile right under the tires or feet.

## 4. Shared World-Anchored 2D Deformation Render Target

Unify snow tracks, mud ruts, sand trails, and crushed grass into **one single rolling 2D clipmap texture** (`1024x1024` or `2048x2048`, `rgba16float`) centered on the camera/vehicle (covering e.g. `64m x 64m` at `~3-6 cm/texel`):

- **Channel Layout:**
  - `R`: Surface depression depth (0 = untouched, >0 = rut/track depth)
  - `G`: Displaced side rim height (snow/mud/sand pushed outward to track edges)
  - `B, A`: Directional crush vector `(bendX, bendZ)` for grass blades
- **Scrolling without Smearing:** Snap the RT origin to integer texel steps; when the camera moves by `(dx, dy)` texels, shift/copy the valid region in a compute pass and clear only the newly exposed border strips.
- **Stamping Pass:** Each frame, vehicles stamp wheel contact capsules/quads (weighted by wheel load and slip ratio) and characters stamp foot positions into the RT.
- **Rim & Recovery Pass:** A lightweight compute shader pushes displaced mass outward into channel `G` around newly stamped edges and optionally decays `B, A` (grass slowly springing back up) over several seconds.
- **Consuming the RT:**
  - **Terrain Vertex Shader:** Displace `worldPos.y += (-R * maxDepth + G * maxRim)` and perturb surface normals from finite differences of `(G - R)`.
  - **Terrain Fragment Shader:** Darken albedo + drop roughness inside `R > 0` for wet mud or packed snow.
  - **Grass Vertex Shader:** Read `(B, A)` to bend/flatten blades along the exact wheel travel vector.

## Verified References & Implementations

- **[tschie/terrain-cdlod](https://github.com/tschie/terrain-cdlod):** WebGPU CDLOD terrain implementation using indirect draw calls.
- **[tschie/geo-clipmap](https://github.com/tschie/geo-clipmap):** WebGPU Geometry Clipmap terrain renderer.
- **[felixpalmer/lod-terrain](https://github.com/felixpalmer/lod-terrain):** Classic concentric-ring clipmap reference with vertex-shader snapping and morphing.
- **[loimabean/terrain-gen](https://github.com/loimabean/terrain-gen):** `wgpu` + WGSL GPU-computed fBm terrain generation.
- **[Noniv/snowflow_demo](https://github.com/Noniv/snowflow_demo):** WebGPU + WGSL procedural terrain with real-time dynamic surface deformation.
