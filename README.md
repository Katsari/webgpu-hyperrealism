# webgpu-hyperrealism

Agent skill (`SKILL.md` + modular references) with production WebGPU pipelines, physics equations, and verified GitHub references for photorealistic and Ghost-of-Tsushima-style 3D simulations and worlds.

## Install

Copy into your global or project skills folder:

```bash
# Global (Antigravity, Claude Code, Codex, Gemini CLI)
git clone https://github.com/Katsari/webgpu-hyperrealism.git ~/.agents/skills/webgpu-hyperrealism
```

Or install into a specific repo under `.claude/skills/webgpu-hyperrealism/`.

## What is inside

- `SKILL.md`: `@tanstack/intent` library skill-sync step, stack selection (TypeGPU + TypeGPU Kit, WGSL, Three.js WebGPU/TSL, Jolt/Rapier WASM, `wgpu`), master frame graph, LLM anti-patterns table, and 3-angle visual verification checklist.
- `references/physics-equations-and-engines.md`: Existing WASM physics engines first (Jolt, Rapier, Havok), MLS-MPM (Tait water, Drucker-Prager sand, Stomakhin snow, Herschel-Bulkley mud), XPBD/PBF, Tessendorf/JONSWAP, Shallow Water Equations, Pacejka + Bekker-Wong terramechanics, and zero-stall CPU-GPU coupling.
- `references/foliage-and-grass.md`: Compute-driven `drawIndirect` cubic Bezier grass, Voronoi clumping, glancing-angle widening, backlit SSS, procedural trees, spherical canopy normals, 3-level wind, and Octahedral Impostors.
- `references/fluids-and-granular.md`: Multi-cascade FFT oceans, MLS-MPM + Screen-Space Fluid Rendering (Narrow-Range filter), snow deformation rims & sparkle, mud wetness & ruts, and sand ripples.
- `references/terrain-and-ground.md`: CDLOD and Geometry Clipmaps, vertex morphing, stochastic hex-tiling, triplanar cliffs, height-blended splats, and the shared 2D Deformation RT.
- `references/vehicle-physics.md`: Per-wheel suspension, asymmetric bump/rebound damping, anti-roll bars, Pacejka friction ellipse, and two-way coupling with deformable terrain.
- `references/atmosphere-lighting-post.md`: Hillaire 2020 4-LUT sky, Nubis volumetric clouds, CSM texel snapping, cloud shadows, GTAO, auto-exposure, Karis bloom, MSAA/TAA, and AgX/ACES tone mapping.
- `references/hero-assets-and-ai-3d.md`: 3-tier Hero asset pipeline (CC0 PBR -> TRELLIS.2 / Hunyuan3D -> Blender MCP finishing -> `gltf-transform`).
- `references/native-engines-and-bevy.md`: Appendix comparing WebGPU vs native engines (Godot 4, Bevy + BRP MCP, Unity, UE5) for AI coding agents.

## License

Licensed under the [MIT License](LICENSE).
