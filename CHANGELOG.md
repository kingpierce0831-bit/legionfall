# Legionfall

## 0.15 • The war horn

- The war chief now signals a two-second shockwave. Ward halves the damage. The tracking button brings the closest spotted threat into view.
- Hold and drag on the battlefield to aim a targeted spell. Release outside the map to cancel. The Guide lists keyboard shortcuts.
- Added survivor counts and battle duration to the result screen.
- Tested seven consecutive simulated Golden Delta battles in Chromium, with automatic supply upgrades and a reload after the third wave. The field expanded twice. No units occupied solid terrain at the sampled steps. At the expanded size, all open cells had routes across four maps and 24 seeds. A separate controlled shockwave dealt 19 damage under Ward.
- Browser tests used mobile-sized and desktop windows. Physical phone performance and extended late campaigns remain unverified.

## 0.14 • The marches

- Added four upgradeable kingdom projects, resource exchange, ring blueprints, a ten-battle record and a defense bonus for protecting the gate.
- Specialist waves feature cavalry, guards, archers or mages. Review the Army briefing before committing.
- New campaigns get irregular inner rock formations. Existing campaigns retain their earlier layout. Softened fog edges.
- Fixed food corruption when refunding walls. Checked manual and ring placement, undo, reload, trade, project output and kingdom loss.

## 0.13 • Field command

- Set a rallying point, recall orders, hold position or advance. Tap the minimap to reposition while zoomed.
- Train Arc, Mend, Ward, Repair and Rally through five ranks. Older saves start the new tracks at zero.
- Separated cover simulation from terrain painting. The renderer selects canvas sizes by zoom and caps cached terrain pixels. In one headless Chromium comparison on wave four, terrain buffers fell from 81 MB to 23 MB and setup went from 2.07 s to 1.02 s. This measurement depends on hardware and the selected view.

## 0.12 • Crown and timber

- Reworked forest layers, rivers, bridges, stone outcrops, roofs, banners and the command interface. Distant armies use compact squad markers. Zoom in to see individual soldiers.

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
