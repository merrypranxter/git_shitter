# VOLUME 069 — ShaderForge 3: Mechanisms of Algorithmic Aesthetics

**MODE:** SINGLE · **FORMAT:** shader · **DATE:** 2026-12-09

**SOURCE:** [shaderforge3](https://github.com/merrypranxter/shaderforge3)

## 01 — Vibrational Palette Shifter

**BASIS:** The Style Pack system allows loading custom palettes and knob ranges, biasing generator outputs toward user aesthetics. The 'Vibe -> Shader' mechanism uses Gemini to generate GLSL.

**IMAGE / IMPLEMENTATION PROMPT:**

Create a GLSL fragment shader that takes a time input and a palette of 5-8 hex color strings as uniforms. The shader should interpret the time uniform to cyclically shift the hue or saturation of pixels based on a Perlin noise field. The noise field's parameters (frequency, amplitude, offset) should be controlled by a 'vibrancy' uniform (0.0 to 1.0). Implement a 'color_shift_speed' uniform (0.1 to 5.0) to control the rate of hue/saturation change. The output should be a mesmerizing, flowing color transformation, akin to watching a liquid spectrum ripple. Test behavior by observing how quickly and smoothly colors transition and how complex the resulting patterns become with increasing vibrancy. Ensure it runs at 60fps on a mid-range GPU.

**WHY IT'S WEIRD:** Instead of static palettes, this prompt forces a dynamic, time-based manipulation of color, turning static color choices into a kinetic, evolving visual phenomenon driven by noise, directly linking user-defined aesthetics to temporal distortion.

---

## 02 — Seeded Chaos Mixer Bloom

**BASIS:** The 'Seeded chaos mixer' feature allows deterministic re-rolling of knob values using xorshift32 PRNG. The core is generating GLSL from natural language prompts.

**IMAGE / IMPLEMENTATION PROMPT:**

Develop a GLSL fragment shader that visualizes the 'Seeded Chaos Mixer' concept. The shader should generate pseudo-random patterns using a seed uniform and a time uniform. For each pixel, its color should be determined by a chaotic function (e.g., a 2D logistic map or a discretized Henon map) whose parameters are derived from the seed and pixel coordinates. Introduce a 'bloom_intensity' uniform (0.0 to 1.0) that applies a bloom post-processing effect. The bloom's radius and threshold should be dynamically modulated by the output of a secondary, slower chaotic system driven by the same seed. The goal is to visualize the deterministic yet unpredictable nature of chaos, with a blooming effect that intensifies or recedes based on the underlying chaotic state. Performance constraint: maintain 60fps with bloom. Test behavior by observing pattern stability across different seeds and the bloom's reaction to parameter changes.

**WHY IT'S WEIRD:** This prompt directly embodies the 'deterministic chaos' of the mixer by using chaotic functions as the primary pattern generators, and then applies a bloom effect that is *itself* modulated by a slower chaotic system, creating a multi-layered, emergent visual feedback loop.

---

## 03 — Style Pack Interference Grid

**BASIS:** ShaderForge uses Style Packs to load custom palettes and knob ranges, biasing outputs. The Gemini prompt generates GLSL.

**IMAGE / IMPLEMENTATION PROMPT:**

Write a GLSL fragment shader that generates an interference grid pattern. The grid lines should be colored using a user-defined palette loaded from a Style Pack (passed as an array of vec3s or sampled from a texture). The spacing, thickness, and phase of the grid lines should be controlled by 'grid_density', 'line_width', and 'phase_shift' uniforms. Introduce a 'style_bias' uniform (0.0 to 1.0) that, when high, causes the grid lines to 'bleed' into neighboring colors from the palette, creating subtle chromatic aberration effects. The bleeding should be more pronounced for thinner lines and higher density. Performance constraint: 60fps. Test behavior by observing how the palette colors interact and how the bleeding effect manifests at different line widths and densities.

**WHY IT'S WEIRD:** This prompt transforms a standard interference grid into a 'style-aware' artifact. Instead of generic colors, it uses user-defined palettes, and the 'style_bias' introduces a controlled degradation (color bleeding) that is directly tied to the density and line width, making the *style itself* a source of visual distortion.

---

## 04 — Gemini-Driven Datamosh Texture Synthesis

**BASIS:** Gemini-powered GLSL shader generator with a 'Vibe -> Shader' system. The system generates live GLSL fragment shaders.

**IMAGE / IMPLEMENTATION PROMPT:**

Create a GLSL fragment shader that simulates datamoshing artifacts based on a Gemini-generated 'vibe' prompt. The shader should synthesize a base texture (e.g., procedurally generated noise or a simple geometric pattern) and then apply simulated datamosh effects. These effects include: blocky artifacts (macroblocks), frame reordering/smearing (using time and a 'smear_factor' uniform), and color channel separation (using a 'chroma_bleed' uniform). The specific character of these artifacts should be influenced by a hypothetical Gemini prompt that might have requested 'data corruption' or 'digital decay'. Implement a 'corruption_level' uniform (0.0 to 1.0) that controls the overall intensity of all datamosh effects. Performance constraint: 60fps. Test behavior by observing how different 'corruption_level' values impact the visual fidelity and how color bleed and blockiness interact.

**WHY IT'S WEIRD:** This prompt leverages the AI's generative capability to *define* the character of the datamoshing artifacts. Instead of fixed artifacts, the 'vibe' from Gemini would hypothetically guide the *type* and *intensity* of corruption, making the AI's interpretation of 'digital decay' the direct cause of the visual glitch.

---

## 05 — Reaction-Diffusion 'Vibe' Bloom

**BASIS:** The core mechanism is generating GLSL from natural language prompts. The 'Vibe -> Shader' system allows for complex descriptions.

**IMAGE / IMPLEMENTATION PROMPT:**

Implement a GLSL fragment shader that simulates a reaction-diffusion system (e.g., Gray-Scott model) whose parameters are dynamically influenced by a 'vibe' input. The shader should use two texture buffers for the reaction-diffusion simulation (A and B chemicals). The reaction rates and diffusion coefficients should be mapped to a 'complexity' uniform (0.0 to 1.0) and a 'pattern_speed' uniform (0.1 to 5.0). When 'complexity' is high, the reaction rates should encourage more intricate, branching patterns. Apply a bloom effect to the output, where the bloom's intensity and radius are directly proportional to the local concentration of chemical B. This creates a 'bloom' that seems to grow and recede with the diffusion process. Performance constraint: 60fps. Test behavior by observing the emergence of complex patterns at high complexity settings and how the bloom dynamically highlights high chemical B areas.

**WHY IT'S WEIRD:** This prompt directly links the abstract parameters of a reaction-diffusion system to a 'complexity' control and then uses the output of the diffusion (chemical B concentration) to drive the bloom effect, making the bloom itself a visual manifestation of the chemical simulation's state, rather than a post-processing effect applied uniformly.

---

## 06 — Lorenz Attractor 'Acid Rain' Shader

**BASIS:** Gemini generates GLSL from natural language prompts, with examples like 'Lorenz attractor in acid rain'.

**IMAGE / IMPLEMENTATION PROMPT:**

Create a GLSL fragment shader that visualizes a 3D Lorenz attractor projected onto a 2D plane, with added 'acid rain' visual effects. The attractor's parameters (sigma, rho, beta) should be controllable via uniforms, and its state should evolve over time. Render the attractor's path as a series of connected points or a faint trail. Overlay this with simulated 'acid rain' streaks: vertical, semi-transparent lines that have a slight jitter and color variation (using a palette of acidic greens and purples). The density and opacity of these streaks should be controlled by an 'acid_intensity' uniform (0.0 to 1.0). Introduce a 'rain_speed' uniform (0.5 to 3.0) for the vertical movement of streaks. The attractor itself should have a 'dissolve' effect controlled by a 'dissolve_factor' uniform (0.0 to 1.0), making parts of the trail fade out based on noise. Performance constraint: 60fps. Test behavior by observing the interplay between the stable/chaotic attractor and the dynamic rain, and how the dissolve effect interacts with both.

**WHY IT'S WEIRD:** This prompt combines a specific mathematical system (Lorenz attractor) with a descriptive 'vibe' ('acid rain') to create a hybrid visual. The attractor's path is not just rendered; it's subject to a 'dissolve' effect, and the 'acid rain' streaks are dynamically generated and colored, creating a layered, atmospheric effect where abstract math meets chaotic environment simulation.

---

## 07 — Hyperbolic Tiling Breathing Shader

**BASIS:** The 'Vibe -> Shader' system allows users to input descriptions like 'hyperbolic tiling that breathes'.

**IMAGE / IMPLEMENTATION PROMPT:**

Write a GLSL fragment shader that renders a hyperbolic tiling (e.g., based on the Poincaré disk model). The tiling should appear to 'breathe' by subtly modulating the size and curvature of its cells over time. Use a 'breathing_rate' uniform (0.1 to 3.0) and a 'breathing_amplitude' uniform (0.0 to 0.5) to control this effect. The color of the tiles should be derived from a user-defined palette (passed as uniforms or sampled from a texture). Introduce a subtle 'glitch' effect: occasionally, a small cluster of tiles might briefly invert their color or shift position based on a random seed and time, controlled by a 'glitch_chance' uniform (0.0 to 0.1). Performance constraint: 60fps. Test behavior by observing the organic 'breathing' motion and how the rare glitches interrupt the pattern without destroying the overall structure.

**WHY IT'S WEIRD:** This prompt imbues a mathematically precise structure (hyperbolic tiling) with an organic, biological quality ('breathing'). The 'breathing' is achieved through dynamic geometric modulation, and the 'glitches' add a layer of unpredictable, emergent behavior that contrasts with the underlying order.

---

## 08 — Style Pack 'Coral Reef' Dissolve

**BASIS:** Style Packs allow custom palettes and knob ranges to bias outputs. Gemini generates GLSL from natural language prompts.

**IMAGE / IMPLEMENTATION PROMPT:**

Create a GLSL fragment shader that simulates a 'coral reef dissolving into static'. The shader should use a color palette loaded from a Style Pack, interpreted as coral and oceanic colors. Implement a noise-based 'dissolve' effect that gradually breaks down the coral-like structures into static. Use a 'dissolve_progress' uniform (0.0 to 1.0) to control the transition. The static should not be uniform; it should manifest as increasing pixelation and color channel separation, controlled by a 'static_intensity' uniform (0.0 to 1.0). Introduce a 'wave_motion' uniform (0.1 to 5.0) to add subtle, undulating movement to the base coral structures before they dissolve. Performance constraint: 60fps. Test behavior by observing the smooth transition from organic forms to digital noise, and how the palette colors are affected by the dissolution process.

**WHY IT'S WEIRD:** This prompt forces a direct, visual translation of a complex metaphorical vibe ('coral reef dissolving into static'). The dissolution is not just a fade-out; it's a transformation from organic texture to digital artifact, with the user's chosen color palette dictating the initial organic state and influencing the final noisy output.

---

## 09 — Kinetic Chromatic Waveform Mixer

**BASIS:** The core technology is a Gemini-powered GLSL shader generator that turns natural language prompts into live shaders.

**IMAGE / IMPLEMENTATION PROMPT:**

Develop a GLSL fragment shader that generates kinetic chromatic waveforms. The shader should synthesize Lissajous-like curves or other wave patterns dynamically. Use three distinct color channels (R, G, B) whose waveforms are independently controlled by separate sets of phase and amplitude uniforms. Introduce a 'mix_frequency' uniform (0.1 to 5.0) that interpolates between the three waveforms over time, creating a shimmering, additive-color effect. The interpolation should be non-linear, creating 'beats' and harmonic interference. Add a subtle 'chromatic aberration' effect based on the overall wave amplitude, controlled by a 'chromatic_spread' uniform (0.0 to 0.1). Performance constraint: 60fps. Test behavior by observing the complex interference patterns and how the three independent waveforms combine and shift over time.

**WHY IT'S WEIRD:** This prompt merges the concept of waveform generation with additive color mixing and chromatic aberration. The 'kinetic' aspect comes from the time-varying parameters, and the 'mix_frequency' creates complex interference that goes beyond simple overlays, simulating a vibrant, almost optical-physical phenomenon.

---

## 10 — Temporal Datamosh Glitch Bloom

**BASIS:** The system generates GLSL from natural language prompts, allowing for description of complex visual effects like datamoshing.

**IMAGE / IMPLEMENTATION PROMPT:**

Create a GLSL fragment shader that simulates a temporal datamosh effect with a blooming glitch artifact. The shader should take a sampled texture (or procedurally generated one) and apply a time-based distortion that mimics frame drops and data corruption. Use a 'temporal_shift' uniform (0.0 to 0.5) to control how far past frames are sampled and blended, creating smear effects. Introduce a 'glitch_burst_intensity' uniform (0.0 to 1.0) that, when high, triggers localized, high-contrast 'glitch blooms' – areas where pixel values are randomly remapped or color channels are heavily separated for a brief duration. The bloom effect should be tied to the glitch burst, growing outwards from the corrupted pixels. Performance constraint: 60fps. Test behavior by observing the fluid temporal smearing and the sudden, intense blooming glitches. Ensure the bloom itself appears corrupted.

**WHY IT'S WEIRD:** This prompt combines temporal smearing (datamoshing) with a specific, emergent visual artifact ('glitch bloom'). The bloom isn't a standard post-process; it's a direct consequence of localized data corruption, growing and fading as the glitch event occurs, making the artifact the source of the visual expansion.

---

