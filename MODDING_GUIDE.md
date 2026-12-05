# Tidewater modding guide

Tidewater is a browser fishing game: you walk an island, drive a boat, cast a line, and sell the catch.

This guide explains how the game starts and which files to edit for an Islamorada, Florida reskin (Bonefish, Permit, Tarpon, Snook, Snapper, Mahi-Mahi, and Sailfish). It does not change any game code by itself.

## File tree (`src/`)

```
src/
  main.js, App.js
  game/     Bites.js  CatchDisplay.js  CatchMinigame.js  Chandlery.js
            FishPortrait.js  FishStand.js  FishTable.js  FishingRod.js
            Game.js  GameHUD.js  GameMaterials.js  GameState.js  Gear.js
            Guide.js  Minimap.js  StallKit.js  Vendor.js
  world/    WorldLayout.js  Terrain.js  TerrainData.js  TerrainGPU.js
            Pier.js  Village.js  Vegetation.js  Reef.js  Rocks.js
            Fish.js  BoatModel.js  Debris.js  Gulls.js  Props.js
            Colliders.js  ShoreField.js
            terrain/   IslandShape.js  TerrainNoise.js  TerrainShading.js
                       TerrainBake.js  DetailTextures.js  RockGeometry.js
            village/   Buildings.js  Boardwalk.js  GeoBuilder.js
                       VillageMaterials.js  TextureBaker.js
            vegetation/ Scatter.js  PlantGeometry.js  GrassField.js
                        VegNodes.js  VegMaterials.js  LeafTextures.js
                        GeoBuilder.js  Impostors.js  InstanceLOD.js
            fish/      FishSpecies.js  FishGeometry.js  FishMaterial.js
                       FishProps.js  CreatureGeometry.js
            boat/      HullBuilder.js  HullLines.js  Wheelhouse.js
                       DeckGear.js  BoatMaterials.js  Running.js  GeoKit.js
            reef/      ReefBatch.js  ReefGeometry.js  ReefMaterials.js  ReefNoise.js
            wildlife/  Wildlife.js  Birds.js  Shorebirds.js  Crabs.js  Flight.js  …
            marine/    Whale.js  WhaleBrain.js  WhaleTextures.js
            debris/    DebrisPlacement.js  DebrisShapes.js  PebbleField.js  …
  ocean/    OceanFFT.js  WaterSurface.js  WaterMaterial.js  WaterQuery.js
            ShoreWaves.js  ShoreSim.js  Breakers.js  SurfFoam.js  WakeSim.js
            Caustics.js  SeaDetail.js  FoamTexture.js  UnderwaterLighting.js
            RefractionPass.js  WhaleWater.js  ComputeMips.js
  sky/      Sky.js  Atmosphere.js  Clouds.js  SkyProClouds.js  Environment.js
  player/   Player.js  BoatController.js  BoatSpray.js  FlyCamera.js
  ui/       UI.js  AppUI.js  ui.css  icons.js
  audio/    SoundScape.js  soundBank.js
  engine/   Engine.js  webgpu.js  index.js  constants.js
            gpu/  render/  scene/  geometry/  math/  loaders/
  materials/ Materials.js  SceneLighting.js  LocalLights.js  GroundBounce.js  LODFade.js
  post/     PostFX.js  Underwater.js  AirHaze.js  MotionBlur.js  LensDroplets.js
            LensFlare.js  AntiAlias.js  TemporalUpscale.js  GTAO.js  CameraVelocity.js
  fx/       Spray.js  AirMotes.js  MarineSnow.js
  core/     Engine.js (re-export)  Input.js  Globals.js  SceneRenderer.js
            CDLOD.js  DebugViews.js  Profiler.js  Bench.js  BenchSeed.js
  util/     Noise.js
```

`index.html` sits next to `src/`, not inside it. The browser loads that page, then the page loads `src/main.js`.

## 1. The Big Picture

Think of the browser as a movie projector that redraws the whole island about 60 times a second.

1. `index.html` paints a black page, a loading screen (“TIDEWATER”), and an empty box called `#app`. The last line of the page starts the game: `<script type="module" src="/src/main.js">`.
2. `package.json` says this is a Vite project. `npm run dev` serves the page at `http://127.0.0.1:5189`. Vite hands the browser the JavaScript files as you ask for them.
3. `src/main.js` creates the menus (`UI`) and the world (`App`), then calls `app.init(...)`. That builds the island, ocean, boat, and fishing rules while the loading bar moves.
4. When that finishes, `main.js` calls `app.start()` (unless the address bar has `?bench`, which is a test mode).
5. `App.start()` (`src/App.js` around line 556) hands control to `Engine.start()` (`src/engine/Engine.js` around line 80). That function asks the browser for the next frame with `requestAnimationFrame`, measures how much time passed, caps a hitch at 0.1 seconds, then calls `App.frame` → `App._frame`.
6. Each frame, `App._frame` (around line 598) does the day’s work in order: read keys and mouse, move the boat, move the player, run fishing and shops (`game.update`), stir the ocean and sky, then draw the picture and the on-screen text.

You play after the “click to start” overlay. `R` takes out the rod, hold and release the left mouse button to cast, click when the bobber goes under, and hold to reel. `E` boards the boat or talks to Joe and Marta. `I` opens the cooler.

## 2. Folder-by-folder tour

| Folder | Everyday analogy |
|---|---|
| `game/` | The rulebook: what bites, how hard it fights, what it pays, and the shop prices. |
| `world/` | The movie set: island, pier, houses, trees, the boat’s body, and the fish you can see swimming. |
| `ocean/` | The water: color, waves, surf on the beach, the wake behind the boat. |
| `sky/` | The weather ceiling: sun, time of day, clouds. |
| `player/` | You: walking, swimming, and driving. |
| `ui/` | The loading screen, buttons, and the debug “Ocean” sliders. |
| `audio/` | Surf, engine, and bite sounds. |
| `engine/` | The camera, the stage, and the projector. You rarely need this for an Islamorada reskin. |
| `materials/` | Paint and lamps (house lights, deck floods, flashlight). |
| `post/` | The lens: underwater tint, droplets, haze, blur. |
| `fx/` | Spray, dust in the air, and specks underwater. |
| `core/` | Keyboard/mouse and a few shared switches. |

`src/App.js` is the stage manager. It builds every piece in `init()` and ticks them in `_frame()`.

## 3. Islamorada modding cheat sheet

The island is a made-up tropical bay. South is `+z`, sea level is `y = 0`, and positions are meters. Mahi-mahi and tarpon are already in the catch list. Bonefish, permit, snook, and sailfish are not. The catch list has **18** species.

The easy path for a new fish is to copy an existing entry and change the name, weight, price, and colors. A brand-new stripe or spot pattern is drawn inside `src/world/fish/FishMaterial.js` by pattern number; recoloring `SKIN` does not require opening that file.

### Fish: names, bite zones, weights, looks

| What | File | Names and lines |
|---|---|---|
| Catch list (the 18 you can hook) | `src/game/FishTable.js` | `FISH` object, lines 15–34. Each entry: `name`, `habitat`, `kg`, `price`, `fight`, `stamina`, `time`, `rarity`, `model`. `fishValue` is lines 39–45. |
| Where a bite counts as shallow, reef, pier, bay, or deep | `src/game/Bites.js` | `habitatAt` lines 8–18. Under 0.25 m is dry sand. Shallows fade out by about 3.5 m. Bay is roughly 1.5–30 m. Deep starts around 16 m. `pickSpecies` lines 40–66. `rollWeight` lines 69–75. `biteDelay` lines 78–89. |
| Body shape and eye color | `src/world/fish/FishSpecies.js` | `PATTERN` lines 24–28 (ids 0–17 are the catchable fish; 18–20 are ray and turtle). `SPECIES` starts at line 33 (one block per fish: `top`/`bot`/`wid` are the body outline, `caudal` is the tail). `SKIN` lines 351–373 is back, flank, belly, fin, and fin-edge colors as hex numbers like `0x125c6a`. |
| Fish you see swimming (separate from what you can catch) | `src/world/Fish.js` | `BEHAVIOUR` entries lines 55–83 (`length` is meters, `band` is water depth). `layout` lines 340–418 places schools on the reef, in the bay (`x: 45, z: 70`), and on the pier. |
| Portrait and fish on ice | `src/game/FishPortrait.js`, `src/world/fish/FishProps.js` | They reuse `SPECIES` / `SKIN`. Change the species data and these follow. |

`habitat` weights in `FishTable.js` are “how much this fish likes that water.” A bonefish might be `{ shallows: 1, bay: 0.3 }`. A sailfish might be `{ deep: 1 }`. `model` must match a key in `SPECIES`.

Suggested stand-ins if you only rename and recolor at first:

| Islamorada fish | Copy this `model` |
|---|---|
| Bonefish | `tarpon` or `mullet` (silver, forked tail) |
| Permit | `jack` (deep body, forked tail) |
| Tarpon | already `tarpon` |
| Snook | `barracuda` or `redSnapper` (long body, big jaw) |
| Snapper | `yellowtail` or `redSnapper` |
| Mahi-mahi | already `mahi` |
| Sailfish | `needlefish` or `barracuda` for a long body; a real sail fin means editing that species’ `dorsal` in `SPECIES` |

### Island, dock, buildings, plants

| What | File | Names and lines |
|---|---|---|
| Map pins | `src/world/WorldLayout.js` | `WORLD` lines 6–36. `pier` (x 55, from z −64 to z 40), `boatDock`, `village`, `reef`, `start`, `swellDir`. |
| Hills and beach shape | `src/world/terrain/IslandShape.js` | `RIDGES` lines 8–25 (each point is x, z, height in meters). `SEA_STACKS` line 73. `PATHS` line 79. |
| Heightmap built from those ridges | `src/world/TerrainData.js` | imports `ridgeEnvelope` at line 4; `heightAt` around line 867. |
| Pier planks and piles | `src/world/Pier.js` | reads `WORLD.pier` at line 13. `buildPier` starts at line 37. Move the pier in `WorldLayout.js` first. |
| Houses, huts, sheds, boathouse | `src/world/Village.js` | `_layout` lines 141–194. Houses A–N around lines 145–163. Stilt huts S1–S3 lines 166–170. Boathouse line 190 (`x: 92.5, z: -57.5`). Wall colors are `wall: P.turquoise` and similar. |
| How a house is built (porch, roof, stilts) | `src/world/village/Buildings.js` | `buildHouse` line 207, `buildBoathouse` line 1042, `buildMarketStall` line 1174, `buildShed` line 1336. |
| Palms, forest, bananas | `src/world/vegetation/Scatter.js` | `scatterVegetation` line 329. Beach palms around line 389. Village palms around line 408. |
| Joe’s fish stand | `src/game/FishStand.js` | `STAND` line 15 (`x: 49.9, z: -74.6`). Name “Joe · Fish buyer” line 51. |
| Marta’s shop | `src/game/Chandlery.js` | `CHANDLERY` line 11 (`x: 85.5, z: -60.5`). Name “Marta · Chandlery” line 43. |

### Water color and wave size

Color is “how fast each color of light disappears in the water,” in `src/engine/render/Frame.js` lines 49–52:

- `waterAbsorption` starts at `(0.42, 0.075, 0.035)` — red fades fast, so the sea looks blue-green.
- `waterScattering` starts at `(0.012, 0.018, 0.024)` — milkiness.
- `windSpeed` starts at `7`.

Clearer Gulf Stream blue: lower those absorption numbers (especially red) and keep scattering small. Milky backcountry flats: raise scattering, and raise `turbidity` in `src/ocean/ShoreWaves.js` line 191 (default `0.16`). The Ocean panel in `src/ui/AppUI.js` `clarity()` (lines 79–85) scales the same two colors; if that panel is open it overwrites a hand edit to `Frame.js`.

Wave size:

| Knob | File | Lines |
|---|---|---|
| Presets Calm / Breezy / Choppy / Storm | `src/ui/AppUI.js` | `SEA` lines 7–11 (`wind`, `chop`, `swell`, `surf`) |
| Open-ocean wave energy | `src/ocean/OceanFFT.js` | `local` and `swell` lines 90–91. `choppiness` line 102 (default `0.9`). |
| Surf at the beach | `src/ocean/ShoreWaves.js` | `amplitude` line 181 (default `0.34`), `period` line 180 (default `9`) |
| Master wave-height dial | `src/ocean/WaterSurface.js` | `amplitude` line 40 (default `1`) |

`surf` / `shore.amplitude` is the beach breakers. `wind` and `swell` are the chop offshore.

### Boat speed, fuel, rod, and prices

| What | File | Names and lines |
|---|---|---|
| Engine push and top speed | `src/player/BoatController.js` | `maxThrust = 26000` line 99 (newtons). `pitchSpeed = 16` line 100 (meters per second; thrust fades out as you approach this). |
| Upgrade shop prices and what they do | `src/game/Gear.js` | `UPGRADES` lines 7–48. Rod `castM` 22 → 45. Reel `reelSpeed` 1.1 → 2.2. Engine `speedMul` 1 → 1.3. Tank 40 → 150 L. `FUEL_PRICE = 1.5` line 50 ($ per litre). `fuelBurn` lines 52–56 (litres per second from engine rpm). |
| How an engine upgrade changes the boat | `src/game/Game.js` | `applyGear` lines 61–75. Thrust is multiplied by `speedMul * speedMul`. |
| Buying and fuel | `src/game/GameState.js` | `buy` line 127, `refuel` line 162, starting `money` line 14. |
| Dollars per kilo of fish | `src/game/FishTable.js` | `price` on each `FISH` entry; payout math in `fishValue` lines 39–45. |
| Fight difficulty | `src/game/CatchMinigame.js` | Uses `fight` and `stamina` from `FishTable.js`, and `lineKg` from `Gear.js`. |
| Walking speed (not the boat) | `src/player/Player.js` | Walk about 3 m/s, sprint 6.2, around line 220. Swim around line 321. |

Raise `pitchSpeed` if the hull should go faster. Raise `maxThrust` if it should get there with more push. Raise `fuelBurn`’s `0.024` if a long run to the Gulf Stream should empty the tank sooner.
