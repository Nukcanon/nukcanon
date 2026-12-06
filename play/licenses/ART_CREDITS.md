# Environment art sources

Original map layouts, procedural architecture, weapons, equipment, material
shaders and modifications are maintained in this repository.

The following selected assets are distributed under CC0:

- [Poly Haven textures](https://polyhaven.com/license): brick wall, rock wall,
  cobblestone floor, wood planks, concrete floor, mud, plaster, sandstone,
  rusty corrugated iron, painted concrete and mossy sandstone. Exact asset IDs,
  download URLs, source checksums and conversions are recorded in
  `assets/textures/world/SOURCES.json`.
- [Kenney City Kit Industrial](https://kenney.nl/assets/city-kit-industrial):
  containers and tanks.
- [Kenney Car Kit](https://kenney.nl/assets/car-kit): sedan, taxi and van.
- [Kenney Nature Kit](https://kenney.nl/assets/nature-kit): oak, pine and rock.
- [Kenney Watercraft Kit](https://kenney.nl/assets/watercraft-kit): small fishing
  boat and tug.

Each selected model pack retains its license and archive checksum under
`assets/models/<pack>/`. Scale, placement, collision and material integration
are performed by the game's build tools. Web and Windows use the same gameplay
silhouettes; Web uses smaller world textures.

Character anatomy provenance is in `assets/human/CREDITS.md`. No DEADSHOT game
files or proprietary Counter-Strike map/texture files are included.

## Third-party assets added since 1.3 (all CC0 1.0)

CC0 asks for no attribution; these credits are given as thanks and as a record.

- **Quaternius** (https://quaternius.com), CC0 1.0:
  - "Ultimate Modular Men Pack" and "Ultimate Modular Women Pack" - the playable heroes (`assets/heroes`).
  - "Universal Animation Library" 1 and 2 (Standard) and the clips shipped with the modular packs - hero animations,
    retargeted by `tools/bake_heroes.gd` / `tools/clip_retarget.gd`.
  - "Universal Base Characters" (Standard) - reference bodies for the hero rig.
  - "Toon Shooter Game Kit" - weapons (`assets/weapons`) and environment props (`assets/props`).
  - "Zombie Apocalypse Kit" (2.2.6, https://quaternius.com/packs/zombieapocalypsekit.html, glTF from the pack's
    public Google Drive folder) - map props `assets/props/z_*.res` (road barriers, tyre stacks, traffic drum,
    containers, bin bags, fire hydrant, roadworks barrier, traffic light, wheel, breeze blocks, pallet), baked to
    vertex colours from the pack's swatch atlas by `tools/bake_props.gd` ("-- extra"). Note: the pack's own
    License.txt names "Ultimate Platformer Pack" in its first line (a copied header); the pack page and the
    licence text below it state CC0 1.0. Source kept in `.tools/map-assets/quaternius-zombie/`.
  - Horse, Fox and Stag statues, via poly.pizza (`assets/models/statues`, pages in `SOURCES.json`).
  Licence notices: `assets/heroes/LICENSE.txt`, `assets/props/LICENSE.txt`, `assets/models/statues/LICENSE.txt`
  (copied to `licenses/` in the release packages).
- **ambientCG** (https://ambientcg.com, licence https://docs.ambientcg.com/license/), CC0 1.0: 24 relief textures
  for walls, floors and roofs (Asphalt031, Concrete042A, Bricks075A/097/101/105, PavingStones070/146/151, Tiles107/141,
  RoofingTiles012A, Metal022 and others), fetched by `tools/maps/fetch_textures.py`. IDs, URLs and edits are in
  `assets/textures/detail/SOURCES.json`.
- **para** (OpenGameArt.org), "fps arms (rigged only)", CC0 1.0 (a MakeHuman-based mesh and skin texture): the
  first-person arms (`assets/heroes/fp_rig.scn`, `assets/heroes/fp_arms_tex.res`), baked at their own proportions by
  `tools/bake_fp_rig.gd`; sleeves and gloves are painted in each outfit's own colours.
- **Unity Labs Paris**, "Free VFX image sequences and flipbooks", Flame03 (16x4 flipbook), CC0 1.0
  (https://unity.com/blog/engine-platform/free-vfx-image-sequences-flipbooks): `assets/fx/flame03.png`, see
  `assets/fx/SOURCES.md`.
- **Kenney** (https://kenney.nl) "Watercraft Kit" and **Kay Lousberg** (https://kaylousberg.com) "Turbine", CC0 1.0
  (2.2.6 landmarks, 2.5.1 redone): cargo ship, ocean liner, tug, sailing, fishing, house and row boats; with the
  Quaternius Zombie Apocalypse Kit's water tower (above) and the Poly Pizza models below (all CC0 1.0 per their pages,
  pages and authors in `.tools/map-assets/polypizza-*/SOURCE.txt`): Church (CreativeTrio), Bell Tower, Windmill, Tower
  Windmill, Stone Tower x2, Tower, Silo (Quaternius), Skyscraper x4 (Kenney), Light House (MaverickFX). Baked to vertex
  colours into `assets/arenas/landmarks/landmarks.res` by `tools/bake_landmarks.gd` (list and colour changes:
  `tools/landmarks_bake.json`); placed outside the playable area by `scripts/district_landmarks.gd` (LANDMARKS).
  Sources kept in `.tools/map-assets/`. Licence notices: `assets/arenas/landmarks/LICENSE.txt` (copied to `licenses/`
  in the release packages).

## AI-generated texture

`assets/textures/operator_materials_v11.png` (skin, ripstop, glove-leather and hair micro-detail atlas) was generated
with OpenAI image generation on 2026-09-24 for this game; the prompt is recorded in
`assets/textures/operator_materials_v11.provenance.json`. It contains no third-party image.

## Original 2D work

Kill-feed icons (`tools/build_kill_icons.gd`), scorch/crack/warning decals (`tools/make_cracks.py`,
`tools/make_decals.py`), UI images, thumbnails and menu slides (captured from the game) are made for this game.

## Original 1.2.8 district props

32 original Blender-authored objects (market displays, workshop machinery,
scientific equipment, harbour supplies, public furniture and garden equipment)
are generated by `tools/build_themed_props.py`. Editable `.blend` sources live
outside the runtime project under `art_source/district_original/`. Exported mesh
triangle/byte counts are recorded in `assets/models/district_original/manifest.json`.
These objects use original vertex palettes and no third-party source meshes.

## Expanded original 1.2.8 catalogue

118 furnished props, 30 vehicles/vessels and 30 door leaves extend the original 32 objects to 210. Generated locally with Blender by build_places_v128.py, build_vehicles_v128.py and build_doors_v128.py; editable sources and manifests record provenance and geometry counts. No third-party models or textures are used in these four original packs. district_variation.png is an original deterministic seamless procedural colour field.

## 1.2.8 material and district hotfix

40 complete window designs, 30 trees and 200 tabletop props were authored locally
with Blender (`build_civic_v128.py`, `build_setdress_v128.py`). The Web window
variants retain the panes, shutters and frames, omitting small bevels. They are
variants of the same 40 designs, not 40 additional designs.

100 wall/floor/roof tiles and their relief-derived normal atlas, plus skin,
fabric, wood and metal micro-normal textures, are original procedural work in
`build_building_textures.py`. No downloaded proprietary game assets are used.
Editable Blender files, tile sources and geometry manifests are retained.

## 1.3 original roof and ceiling finishes

40 roof tiles, 20 soffit tiles and 40 ceiling tiles, with relief-derived normal
atlas, were authored with `build_roof_textures.py`. Tile sources and the CC0
manifest are retained in `art_source/roof_textures`. These are original work,
not extracted game assets.
