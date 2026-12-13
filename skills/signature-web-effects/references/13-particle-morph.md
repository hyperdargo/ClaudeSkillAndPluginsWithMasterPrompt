# 13 — Particle morph

## What it is

A cloud of points holds one shape (a logo, a product, a word), then flows into
the next shape as you scroll or click, and settles. Unlike 04 (disintegration),
the shapes are always particles; the morph between forms is the effect.

## When to use

A story told in 3–5 forms: logo → product → globe → wordmark. Each form must
mean something; random shapes are decoration.

## Mechanism

Same engine as [04](04-particle-disintegration.md), with N targets instead of two:

1. Sample every target to the **same** point count N (text via canvas alpha,
   meshes via `MeshSurfaceSampler`, SVG paths via `getPointAtLength`).
2. Sort each target's points (e.g. by angle around the centre, then radius) so
   point *i* in shape A lands near point *i* in shape B. Unsorted morphs look
   like noise; sorted ones look like flow.
3. Store targets as attributes `aPosA`, `aPosB`; swap which two are bound as the
   scroll passes each stage, and pass a local `uProgress` 0..1.

```glsl
uniform float uProgress; uniform float uTime;
attribute vec3 aPosA; attribute vec3 aPosB; attribute float aSeed;
void main() {
  float t = smoothstep(aSeed * 0.3, 0.7 + aSeed * 0.3, uProgress);
  vec3 p = mix(aPosA, aPosB, t);
  p += vec3(sin(uTime + aSeed * 40.0), cos(uTime * 0.8 + aSeed * 30.0), 0.0) * 0.01; // idle shimmer
  p.z += sin(t * 3.14159) * (aSeed - 0.5) * 0.8;                                   // depth mid-flight
  vec4 mv = modelViewMatrix * vec4(p, 1.0);
  gl_PointSize = 2.0 * (300.0 / -mv.z);
  gl_Position = projectionMatrix * mv;
}
```

```js
const stages = targets.length - 1;
ScrollTrigger.create({ trigger: '.morph', start: 'top top', end: `+=${stages * 100}%`, pin: true, scrub: true,
  onUpdate: ({ progress }) => {
    const s = Math.min(stages - 1, Math.floor(progress * stages));
    if (s !== bound) { bindTargets(targets[s], targets[s + 1]); bound = s; }
    material.uniforms.uProgress.value = progress * stages - s;
  } });
```

## Fallbacks

- **Reduced motion:** show each form as a still at its stage; crossfade.
- **Mobile:** N / 4, DPR ≤ 1.5.
- **No WebGL:** SVG or image of each form.

## Performance

20k–80k points desktop. All motion in the vertex shader; rebinding attributes
only happens at stage boundaries (upload all targets once, use `setAttribute`
with pre-built buffers).

## Pitfalls

- Different N per shape → resample, never pad with zeros (they fly to the origin).
- Text needs enough points to read; test the smallest viewport.

## Verify

Every stage is legible at rest; morphs look like flow, not static; correct when
scrolling backwards and when jumping with Home/End.
