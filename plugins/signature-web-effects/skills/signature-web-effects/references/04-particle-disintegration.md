# 04 — Particle disintegration

**Seen on:** [igloo.inc](https://www.igloo.inc/) by Abeto and Bureaux.

## What it is

A solid-looking object breaks into thousands of particles as you scroll, the
particles drift and swirl, then reassemble into the next object (or into text).
Scrolling back reverses it exactly.

## When to use

A signature transition between two or three key forms: product → logo,
ice block → shards → wordmark. The forms must be meaningful to the story.

## Mechanism (GPU points, scroll-scrubbed)

1. Sample N points (20k–150k) from each target shape: mesh surface
   (`MeshSurfaceSampler`), or the alpha of an image / text drawn to a canvas.
   Store each set as a `Float32Array` attribute (`aFrom`, `aTo`).
2. Add a per-particle random attribute (`aSeed`) for delay and noise phase.
3. In the vertex shader, interpolate with a staggered progress and curl noise in
   the middle of the journey:

```glsl
uniform float uProgress;          // 0..1 from scroll
attribute vec3 aFrom; attribute vec3 aTo; attribute float aSeed;
void main() {
  float t = smoothstep(aSeed * 0.4, aSeed * 0.4 + 0.6, uProgress);
  vec3 p = mix(aFrom, aTo, t);
  float burst = sin(t * 3.14159);                     // 0 at ends, 1 mid-flight
  p += curlNoise(p * 0.8 + aSeed) * burst * 1.5;
  vec4 mv = modelViewMatrix * vec4(p, 1.0);
  gl_PointSize = (2.0 + burst * 2.0) * (300.0 / -mv.z);
  gl_Position = projectionMatrix * mv;
}
```

4. Drive `uProgress` from a ScrollTrigger with `scrub: true`. Because the vertex
   position is a pure function of progress, reverse scroll is automatic.
5. Crossfade a real mesh (or image) with the particles at progress 0 and 1, so
   at rest the object looks solid and sharp.

## Fallbacks

- **Mobile:** cut particle count by 4x; use a lower DPR (`renderer.setPixelRatio(Math.min(devicePixelRatio, 1.5))`).
- **Reduced motion:** cross-fade between the two forms.
- **No WebGL:** static images of each form.

## Performance

All animation on the GPU; the CPU only updates one uniform. Additive blending
with many overlapping points can fill-rate bound on large screens; cap point size.

## Pitfalls

- Different point counts per shape: resample all targets to the same N.
- Random sampling looks lumpy; use stratified or blue-noise sampling for text.
- Never simulate on the CPU per frame for this; it will not hold 60 fps.

## Verify

Scrub forwards, backwards and jump (Home/End): the shape is correct at every
position. Screenshot at progress 0, 0.5 and 1 on desktop and phone.
