# Atmosphere, volumetric clouds, lighting, and post-processing (WebGPU)

Even perfect geometry looks like a tech demo without physically coherent atmosphere, volumetric light transport, stable shadows, and calibrated HDR tone mapping.

## 1. Physically-based sky and atmosphere (Hillaire 2020)

Do not use static skyboxes or ad-hoc color gradients. Implement **Sébastien Hillaire's EGSR 2020** 4-LUT architecture in WebGPU compute shaders:

1. **Transmittance LUT (`256 x 64`, `rgba16float`, baked once at startup):**
   - Optical depth integration for Rayleigh scattering (blue sky), Mie scattering (sun halo/haze), and Ozone absorption (rich twilight blues instead of muddy yellow sunsets).
2. **Multiple-Scattering LUT (`32 x 32`, `rgba16float`, baked once or on atmosphere param change):**
   - Approximates infinite-order isotropic scattering so shadows and horizons stay luminous instead of turning black at sunset.
3. **Sky-View LUT (`192 x 108`, `rgba16float`, updated only when sun direction or camera altitude changes):**
   - Non-linear latitude mapping concentrating resolution near the horizon. The sky dome fullscreen pass samples this LUT in O(1).
4. **Aerial Perspective 3D LUT / Froxel Volume (`32 x 32 x 32`, `rgba16float`, updated per frame):**
   - Stores in-scattered sky light (`rgb`) and transmittance (`a`) per frustum slice.
   - **Critical rule:** Sample this exact same 3D LUT in your **terrain, grass, water, and vehicle shaders** so distant mountains naturally fade into atmospheric blue/gold haze matching the sky.

## 2. Volumetric clouds (Nubis / Schneider style in WebGPU)

1. **Startup Compute Bake (`noise.wgsl` -> `texture_storage_3d<rgba8unorm, write>`):**
   - **Base Shape 3D Texture (`128^3`):** `R` = Perlin-Worley blend (billowy cloud cores), `G/B/A` = multi-octave inverted Worley noise (cauliflower fBm).
   - **Detail Erosion 3D Texture (`32^3`):** High-frequency Worley fBm to carve wispy turbulent edges.
   - **2D Weather Map (`512x512`):** Controls cloud coverage (`R`), cloud type/height (`G`: stratus vs cumulus vs cumulonimbus), and rain darkness (`B`).
2. **Raymarching Pass (Quarter-Resolution + Temporal Reprojection):**
   - Intersect view ray against spherical cloud layer bounds (e.g., `1500m - 4500m` altitude).
   - Jitter ray start position using **animated Blue Noise** (eliminates banding at low step counts: 32-64 primary steps).
   - At each step where `density > 0`:
     - March 4-6 short steps toward the sun (`lightMarch`) with exponentially increasing step size to compute optical depth `tau`.
     - **Dual-Lobe Henyey-Greenstein Phase:** Combine forward scatter (`g1 ~ +0.8` for bright sunlit cloud rims) and back scatter (`g2 ~ -0.3`).
     - **Beer-Powder Energy Conservation:**
       `energy = max(exp(-tau), exp(-tau * 0.25) * 0.7) * (1.0 - exp(-tau * 2.0))`
       (The powder term gives thick cloud edges that bright "sugar-dusted" contrast against the sun.)
     - Tint ambient cloud bottoms from the Sky-View LUT so clouds match sunset/sunrise automatically.
   - **Temporal Reprojection:** Render clouds at 1/4 resolution (updating 1 pixel per `2x2` block per frame) and reproject with previous view-projection matrix + neighborhood clamping. Keeps volumetric clouds under `~1.0 - 1.5 ms`.
3. **Cloud Shadows on the World:**
   - Render a cheap top-down `256x256` cloud transmittance map around the camera and multiply direct sunlight on terrain, grass, and water by it. Moving cloud shadows sweeping over grass hills is one of the strongest Ghost of Tsushima visual cues.

## 3. Lighting, shadows, and ambient occlusion

- **Cascaded Shadow Maps (CSM):**
  - 3-4 cascades (e.g., splits at `12m`, `40m`, `120m`, `350m`) using logarithmic/practical split scheme.
  - **Texel Snapping (Mandatory):** Round each cascade's orthographic light-space origin to integer shadow-map texel increments (`floor(pos / texelSize) * texelSize`). Without this, grass and terrain shadow edges crawl and shimmer whenever the camera moves.
  - Use **PCF (Percentage-Closer Filtering)** with Poisson disk + blue-noise rotation for soft penumbras.
- **GTAO (Ground Truth Ambient Occlusion):**
  - Horizon-based screen-space AO compute pass at half/full res with bilateral spatial + temporal denoise. Grounds vehicles, rocks, and dense grass into the terrain.
- **IBL (Image-Based Lighting) from the Live Sky:**
  - Periodically bake a tiny `64x64` cubemap from the Sky-View LUT + clouds into a prefiltered radiance/irradiance envmap so metallic vehicles, wet mud, and water reflect the exact current sky and sunset.

## 4. HDR post-processing chain (linear to display)

Never render directly to an 8-bit sRGB swapchain without HDR tone mapping. Keep the main render target in `rgba16float`:

1. **Auto-Exposure (Compute Histogram):**
   - Build a 256-bin log-luminance histogram in a compute shader, compute weighted average ignoring extreme darks/brights, and smoothly adapt exposure over time (`exp(-dt * adaptSpeed)`).
2. **Physically-Based Bloom (Dual Kawase / Mip Chain):**
   - Downsample HDR buffer through 5-6 mips with Karis average on the first pass (prevents firefly flickering on specular grass/snow glints), then upsample with tent filter and blend softly (`bloomIntensity ~ 0.03 - 0.08`).
3. **Anti-Aliasing (Critical for Thin Grass & Snow Sparkle):**
   - **MSAA 4x** on the main geometry pass (simplest, crispest for TypeGPU / standalone WebGPU sims), OR
   - **TAA (Temporal Anti-Aliasing)** with Halton `(2, 3)` sub-pixel projection jitter, motion vectors, and YCoCg variance clipping (required when using deferred rendering or heavy screen-space effects).
4. **Tone Mapping (AgX or ACES Filmic):**
   - Use **AgX** (preferred for natural foliage, sunsets, and bright snow without ugly hue-shifting to yellow/magenta) or **ACES Filmic** before gamma encoding to `bgra8unorm` / `srgb`.

## Verified references and implementations

- **[JolifantoBambla/webgpu-sky-atmosphere](https://github.com/JolifantoBambla/webgpu-sky-atmosphere):** Clean WGSL implementation of Hillaire 2020 (Transmittance, Multi-Scattering, Sky-View, and Aerial Perspective 3D LUT).
- **[pmndrs/sky](https://github.com/pmndrs/sky):** Hillaire 2020 physically-based sky and atmosphere for Three.js WebGPU + TSL.
- **[hoffstadt/pl-sky](https://github.com/hoffstadt/pl-sky):** Readable WebGPU reference for Hillaire's planetary atmosphere LUT pipeline.
- **[joshbrew/webgpu_realtime_clouds](https://github.com/joshbrew/webgpu_realtime_clouds):** Pure WebGPU + WGSL volumetric clouds (`noise.wgsl`, `cloudCommon.wgsl`, compute 3D Perlin-Worley + raymarching).
- **[joshbrew/webgpu_noise_compute_textures](https://github.com/joshbrew/webgpu_noise_compute_textures):** 50+ procedural 2D/3D noise generators in WGSL compute shaders.
- **[vgpu.sh](https://vgpu.sh/):** Interactive WebGPU demo combining Hillaire 2020 atmosphere LUTs with Nubis-style volumetric clouds.
- **[software-mansion/typegpu-kit](https://github.com/software-mansion/typegpu-kit):** Built-in WebGPU post-processing modules (bloom, auto-exposure, FXAA/TAA, depth of field, tone mapping, ambient occlusion).
