# Legionfall

## 0.11 • Stormfront

Game checkpoint fd3d41cccac28100df5ad8db755a43d3a23bb38f

- Tap Routes to cycle between approach paths, a color map of movement costs and the normal view. Zoom to see numbers. Lower costs indicate easier paths to Oakhold.
- Orc squads split between equally cheap approaches. New frontier rings gain seeded rock shelves with openings. Existing saves keep their explored terrain.
- Arc strikes up to ten visible enemies along clear paths. It recharges in 19 seconds. A missed first target costs no cooldown.
- Oakhold shows colored roofs for the first twelve occupied plots, level markers and residents walking in battle.
- The renderer caches rock shelves and skips repeated draws between simulation steps. The terrain cache now holds nine chunks, up from six, trading memory for fewer rebuilds.

### Checks

Headless Chromium at 390 × 844, seed 12345. Wave 10 had no unreachable open cells on all four terrain types. The test battle on Thornwood ended with 210 orcs defeated and no observed units inside solid tiles. Separate checks covered wall collision, routing around a wall, saved removal after missed upkeep, fog rejection and a ten-target Arc. Physical phone performance and long campaigns remain unverified.

## 0.10

Centered Oakhold, four-direction expansion, attacks from all sides and per-round wall upkeep.
