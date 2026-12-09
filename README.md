# Garage Kitchen

Cooking, version-controlled. Every recipe is a component, every cook is a release, and every failure gets logged.

The aim is decent food for less energy, cooked by a car person with basic kit, not a chef.

## The workshop

| Tool | Spec |
|---|---|
| Microwave | Samsung MC28H5015AK, 28 L: microwave 900 W out (1400 W in), grill 1500 W, convection up to 2100 W |
| Hob | Orin electric, solid plates: slow to warm up, slow to cool down |
| Other | One glass bowl with lid, kitchen scales, kettle |

## How it works

- Each recipe lives in `recipes/<name>/`, with `recipe.md` holding the current version.
- `CHANGELOG.md` records each cook: settings, time, energy and the verdict.
- Releases are tagged `<recipe>-vX.Y`.
- Fork it, run it on your own microwave, and open an issue with your results.

Photos and write-ups live on 42moto, in the Garage Kitchen section. This repo holds text only.
