# Garage Kitchen

**Living well on basic kit.** Real portions, measured energy, honest changelogs.

📖 Write-ups and photos: **[garage.42moto.com/publications/garage-kitchen](https://garage.42moto.com/publications/garage-kitchen/)**

This isn't a recipe collection. It's about eating enough, not wasting energy or money, not ending the evening hungry and restless, and keeping things simple enough to actually do. Every recipe is a component, every cook is a release, and every failure gets logged.

## Design constraints

- **Real portions.** A batch is a meal plus leftovers, weighed after trimming. Factory programmes are sized for side dishes, so we work around them.
- **Normal kit.** No buying a bigger microwave to fix a recipe.
- **Cook once, reheat later.** Reheating a cooked portion takes minutes, against a whole new cook.
- **Time to table.** Written for someone cooking after a working day. Every run is judged on how long it takes from starting to cook until you can actually eat, including cooling and handling time, not just the cooking time.

## The workshop

| Tool | Spec |
|---|---|
| Microwave | Samsung MC28H5015AK, 28 L: microwave 900 W out (1400 W in), grill 1500 W, convection up to 2100 W |
| Hob | Orin electric, solid plates: slow to warm up, slow to cool down |
| Other | One glass bowl with lid, [kitchen scales with tare](kit/scales.md), kettle |

## How it works

- `kit/` holds one file per appliance: specs, quirks and known issues.
- `recipes/<name>/` has one file per method (`microwave.md`, `hob.md`) plus a `CHANGELOG.md` summary.
- `runs/` holds one file per cook, with the full log: settings, times, pauses, hood and verdict.
- `SAFETY.md`, `ENERGY.md` and `CHALLENGES.md` are shared across everything.
- `main` holds only what works. Experiments, such as a new appliance, live on `feature/*` branches until they're proven.
- Releases are tagged `<recipe>-vX.Y`.
- Fork it, run it on your own microwave, and open an issue with your results.

Photos and write-ups live on 42moto: [Garage Kitchen publications](https://garage.42moto.com/publications/garage-kitchen/). This repo holds text only.
