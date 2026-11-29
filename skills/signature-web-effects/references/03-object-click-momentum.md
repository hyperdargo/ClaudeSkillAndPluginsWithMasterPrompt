# 03 — Object click momentum

**Seen on:** [lusion.co](https://lusion.co/) by Lusion.

## What it is

A cluster of 3D objects floats in the hero. Clicking (or moving fast through)
them applies a physical impulse: they scatter, spin, collide with each other and
drift back to rest, attracted to the centre. It feels tactile because it obeys
mass, damping and collision.

## When to use

Studios, creative tools and playful brands whose identity can be expressed as a
set of objects. The objects should be brand material (logo pieces, product
parts), not generic spheres.

## Mechanism

- **Renderer:** three.js with `InstancedMesh` for many identical shapes.
- **Physics:** Rapier (`@dimforge/rapier3d-compat`, WASM) or cannon-es. Zero
  gravity, linear and angular damping ~0.6–0.9.
- **Attraction:** each step, add a force toward the origin proportional to
  distance (a soft spring) so the cluster re-forms.
- **Click:** raycast from the camera; on hit, `applyImpulseAtPoint` along the ray
  direction. Also push a kinematic "pointer body" around that bumps objects on
  fast moves.

```js
// per physics step (fixed 60 Hz)
for (const body of bodies) {
  const p = body.translation();
  body.applyImpulse({ x: -p.x * K, y: -p.y * K, z: -p.z * K }, true); // pull home
}
world.step();
bodies.forEach((b, i) => {                      // copy to instances
  const t = b.translation(), r = b.rotation();
  dummy.position.set(t.x, t.y, t.z); dummy.quaternion.set(r.x, r.y, r.z, r.w);
  dummy.updateMatrix(); mesh.setMatrixAt(i, dummy.matrix);
});
mesh.instanceMatrix.needsUpdate = true;

canvas.addEventListener('pointerdown', (e) => {
  raycaster.setFromCamera(ndc(e), camera);
  const hit = raycaster.intersectObject(mesh)[0];
  if (!hit) return;
  const dir = raycaster.ray.direction.clone().multiplyScalar(STRENGTH);
  bodies[hit.instanceId].applyImpulseAtPoint(dir, hit.point, true);
});
```

Run physics on a fixed timestep with an accumulator; render at display rate.

## Fallbacks

- **Touch:** tap applies the impulse; there is no hover push.
- **Reduced motion:** static, well-lit arrangement; clicks do nothing, or a short
  scale press feedback only.
- **No WebGL / slow device:** a pre-rendered still or short looping video.

## Performance

Lazy-load the WASM after first paint. Keep under ~60 bodies with convex or
primitive colliders. Pause the loop when the hero is off-screen and when all
bodies are asleep.

## Pitfalls

- Variable timestep makes the simulation explode on frame drops.
- Huge impulses tunnel objects through each other; clamp velocity.
- Canvas that captures the wheel or touchmove blocks page scroll; only listen to
  `pointerdown`/`pointermove`.

## Verify

Rapid clicking never ejects objects permanently; cluster always returns;
scrolling past the hero works on touch; CPU idle when settled.
