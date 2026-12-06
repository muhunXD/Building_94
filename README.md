# อาคาร 94 · Building 94 (KMUTNB) — Web-ready 3D model

Low-poly 3D model of the Sports Science Laboratory Building
(อาคารปฏิบัติการวิทยาศาสตร์การกีฬา, อาคาร 94), KMUTNB Bangkok: an elevated
artificial-turf football pitch and running track on top of an open parking floor.

## Files

| File | Purpose |
|---|---|
| `index.html` | Interactive viewer (model-viewer), camera presets, labels |
| `building94.glb` | The model: 14,136 triangles, 17 named parts, ~96 KB (Draco + WebP) |
| `lib/` | Bundled model-viewer 4.4.0 and Draco decoder, so no CDN is needed |

A no-Draco version (`building94_compatible.glb`, ~0.9 MB, JPEG texture) is provided
separately for tools that can't read Draco or WebP without extra setup.

## Publish on GitHub Pages

1. Create a new public repository, e.g. `kmutnb-building94`.
2. Upload **all** files in this folder (keep the `lib/` folder).
3. Repository **Settings → Pages → Source: Deploy from a branch → `main` / root → Save**.
4. After about a minute the site is live at `https://<your-username>.github.io/kmutnb-building94/`.

## Model facts

- Units: 1 unit = 1 metre, Y-up (glTF). Origin: ground level, deck centre.
- Dimensions are **estimates**: deck about 132 × 84 m, field level about 8 m above ground.
- The model is not rotated to true north.
- Made by a Blender Python script (`build_building94.py`). Change the measurements at
  the top of the script and run it again to regenerate the model.

## References consulted (layout only; no geometry or code copied)

- KMUTNB Student Activities: Building 94 floor uses (fitness centre on floor 1, field and track on floor 2)
- KMUTNB Technopark news, 25 Nov 2024: field photo
- Geodesic Design: construction-stage photo of the curved cage fence
- "แผนที่ 3D มจพ." (sutiporn03082547-eng.github.io/kmutnb-3d-map): general layout reference
