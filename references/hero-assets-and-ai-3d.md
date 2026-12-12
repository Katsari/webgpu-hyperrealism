# Hero Assets, AI 3D Generation & Blender MCP Pipeline

Never ask an LLM to hand-code complex Hero assets (vehicles, characters, creatures, shrines, weapons, detailed rocks) out of raw geometric primitives in Three.js or WGSL. Procedural code is for terrain, grass, trees, water, and physics; **Hero assets belong to a 3-tier asset pipeline** outputting optimized `.glb` files.

---

## Tier 1: Free CC0 PBR Libraries (Fastest, Cleanest Topology, Highest Realism)

Check CC0 libraries first before generating anything from scratch:

- **PBR Materials & HDRIs:**
  - **[Poly Haven](https://polyhaven.com/):** 8K photorealistic PBR materials (Albedo, Normal, Roughness, Height/Displacement, AO), HDRIs, and scanned 3D models. 100% CC0, free REST API.
  - **[ambientCG](https://ambientcg.com/):** 2,000+ CC0 PBR materials and HDRIs with a free, no-key API for programmatic downloads.
- **Web-Ready `.glb` 3D Models:**
  - **[Open Source 3D Assets](https://opensource3dassets.com/):** ~1,000+ web-optimized `.glb` models (mostly CC0) with a built-in polycount/PBR inspector.
  - **[Grab3D](https://grab3d.com/):** 3,000+ free CC0 models in `.glb`/`.fbx` with no login required.
  - **[Quaternius](https://quaternius.com/) / [KayKit](https://kaylousberg.com/) / [Kenney](https://kenney.nl/):** 100% CC0 stylized, cleanly rigged & animated packs ideal for rapid game prototyping.
  - **Sketchfab:** Filter strictly by **Downloadable + CC0** (verify individual license before bundling).

---

## Tier 2: Native AI 3D Generators (Much Better Than LLM Modeling Scripts)

When you need a bespoke Hero asset that doesn't exist in CC0 libraries, use dedicated **native-3D diffusion/O-voxel models** instead of having an LLM write Blender `bmesh` code:

- **Best Pipeline (Image -> 3D):** Generate a clean, evenly lit 3/4-view concept image on a neutral background first (using an image generator), then feed it to an Image-to-3D model:
  1. **Microsoft TRELLIS / TRELLIS.2 (4B, MIT License):** State-of-the-art open-source Image-to-3D using O-Voxels. Generates crisp geometry + full PBR maps (Base Color, Metallic, Roughness, Alpha) in ~3-17s and exports `.glb`. Runs locally on 12GB VRAM (e.g., RTX 3060) via **FP8 quantized ComfyUI nodes** at `512³` resolution, or via cloud/HF Spaces.
  2. **Tencent Hunyuan3D (v2.1+ Open-Weight):** Supports Text-to-3D, Image-to-3D, and Multi-View-to-3D with smooth meshes, configurable polycounts, and PBR `.glb` export (use ComfyUI offloading on 12GB GPUs or cloud runners).
  3. **Managed APIs (Zero Local GPU Setup):** Meshy, Tripo, or Hyper3D Rodin (direct `.glb` + PBR export).

---

## Tier 3: Where Blender + Blender MCP Actually Shines

Do **not** use Blender MCP to model organic heroes or cars from scratch via Python primitives. Use **Blender + MCP** (or headless `blender --background --python`) as an **automated 3D finishing, rigging, and baking factory**:

- **Best Uses of Blender MCP:**
  - Separating a generated/downloaded car `.glb` into distinct chassis + 4 centered wheel sub-meshes with exact pivot origins so Jolt/Rapier can spin and steer each wheel independently.
  - Decimation / LOD generation (`LOD0 -> LOD1 -> LOD2`), UV unwrapping, normal/AO baking, and baking **Octahedral Impostor** atlases for trees.
  - Fixing coordinate systems (`Y-up` glTF, forward `-Z` or `+Z`, real-world metric scale `1 unit = 1 meter`) and recalculating flipped normals.
  - Assembling modular architectural scenes and pulling Poly Haven materials directly into meshes.
- **Verified Blender MCP Repositories:**
  - **[ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender):** Popular interactive Blender MCP server connecting coding agents to Blender's viewport (with Poly Haven & Meshy integrations).
  - **[sandraschi/blender-mcp](https://github.com/sandraschi/blender-mcp):** Headless FastMCP Blender automation for batch mesh ops, VRM, and Gaussian splats.
  - **[dwgx/blender-copilot](https://github.com/dwgx/blender-copilot):** Broad Blender MCP toolset (scene inspection, mesh modifiers, materials, Poly Haven integration).

---

## Mandatory WebGPU Asset Optimization Step

Raw 3D downloads or AI-generated `.glb` files are often 20-80 MB with uncompressed 4K PNGs and 200k triangles. Always optimize before loading in WebGPU:

```bash
# Using @gltf-transform/cli (meshopt + KTX2/WebP texture resize)
npx @gltf-transform/cli optimize hero.glb hero-opt.glb \
  --compress meshopt \
  --texture-compress webp \
  --texture-size 1024
```

- **Texture sizes for WebGPU:** `1024x1024` (or `2048x2048` max for the main Hero vehicle/character), `512x512` for small props.
- **Single `.glb` container:** Pack geometry, skeleton/animations, and compressed PBR maps into one `.glb` to minimize draw/fetch overhead.
