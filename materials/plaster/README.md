# Procedural plaster walls in Blender

A Shader Editor study of painted plaster and its deterioration after years of damp exposure.

## Objectives

- Build a dry painted plaster material with subtle colour variation, traces of painting, roughness and fine surface irregularities.
- Derive a second material from the first, representing moisture penetration, discolouration, mineral efflorescence, mould and deterioration of paint.
- Use procedural shader nodes exclusively: no image textures or Python scripts.
- Use real-world spatial scales where practical.

This is a living document. The instructions below describe the initial proposed setup; visual verification is still pending. Later stages are a roadmap, not completed experiments.

## 1. Dry painted plaster

### 1.1. Physical scales

| Approximate scale | Phenomenon | Proposed nodes |
|---|---|---|
| 10–50 cm | Uneven paint colour | Noise Texture |
| 1–5 cm | Painting traces | Directional Noise Texture |
| 0.5–3 mm | Plaster irregularities | Noise Texture, Bump |
| Below 0.5 mm | Fine paint grain | Noise Texture, Bump |

### 1.2. Prepare the experimental wall

1. Open a new Blender scene and delete the default cube.
2. Select **Add → Mesh → Plane**.
3. Rotate the plane around X by 90° (`R`, `X`, `90`, `Enter`).
4. Set the wall to 2 × 2 m. The default plane already has these dimensions before rotation.
5. Apply scale using **Object → Apply → Scale** (`Ctrl+A → Scale`).
6. Switch to the **Shading** workspace and enable Material Preview.
7. Create a material named `Plaster_Painted_Dry`.

The plane is now vertical, spanning the world X and Z axes. With applied scale and the default metre-based working convention, local object coordinates correspond to distances in Blender units.

### 1.3. Basic paint

Set the Principled BSDF inputs:

| Input | Value |
|---|---|
| Base Color | `#D8D2C5` (warm ivory, sRGB hex) |
| Metallic | 0.0 |
| Roughness | 0.85 |
| IOR | 1.5 |

Keep the BSDF output connected to Material Output → Surface. These are artistic starting values, not measured properties.

### 1.4. Large-scale colour variation

In the Shader Editor, add the following nodes through **Add → Search** (`Shift+A`, then search):

- Texture Coordinate
- Noise Texture
- Color Ramp

Connect the sockets:

```text
Texture Coordinate.Object → Noise Texture.Vector
Noise Texture.Fac         → Color Ramp.Fac
Color Ramp.Color          → Principled BSDF.Base Color
Principled BSDF.BSDF      → Material Output.Surface
```

Noise Texture settings:

| Parameter | Value |
|---|---|
| Dimensions | 3D |
| Scale | 5.0 |
| Detail | 2.0 |
| Roughness | 0.5 |
| Distortion | 0.0 |

Leave other settings at their defaults.

Color Ramp settings:

| Stop | Position | sRGB hex colour |
|---|---:|---|
| Darker paint | 0.0 | `#C9C2B3` |
| Lighter paint | 1.0 | `#DDD7CB` |

Use Linear interpolation. The Color Ramp connection replaces the initial constant Base Color.

#### Why Object coordinates?

Generated coordinates normalize the object's bounding box. Object coordinates instead describe positions in the local coordinate system, allowing a consistent approximate spatial scale when object scale is applied. Noise Scale 5 corresponds to a characteristic input-space length of roughly 1/5 Blender unit (about 20 cm here), not an exact feature diameter or wavelength.

#### Expected result and verification

The wall should appear warm ivory, with gentle, irregular colour variations. It should not yet look dirty, cracked or visibly textured in relief.

- [ ] Verify material in viewport.
- [ ] Inspect colour variation at wall scale.
- [ ] Record any parameter adjustments.
- [ ] Insert screenshot of the wall and node graph after verification.

### 1.5. Subsequent dry-wall stages (planned)

1. Directional noise for painting traces.
2. Procedural roughness variation.
3. Bump mapping for plaster irregularities.
4. Finer bump mapping for paint grain.
5. Evaluate the result under grazing and diffuse illumination.

Each stage will receive exact node connections, parameters, rationale and observations after experimentation.

## 2. The same wall after prolonged damp exposure (planned)

Duplicate the completed dry material as `Plaster_Painted_Damp`, preserving the original as a reference.

Introduce a common procedural moisture-exposure field, m(x,y,z), with values between zero and one. For a rising-damp example, combine a height-dependent gradient with irregular noise. The field is an artistic proxy for long-term moisture exposure, not a physical simulation of water transport.

| Effect | Proposed procedural approach |
|---|---|
| Moisture penetration | Irregular height-dependent mask |
| Discolouration | Mix dry paint with darker or stained colours |
| Mineral efflorescence | Pale granular deposits in selected evaporation zones |
| Mould | Dark irregular patches with separate fine-scale structure |
| Paint deterioration | Masks for flaking and exposed plaster; bump for small relief |
| Roughness | Distinguish damp surfaces, dry mineral deposits and damaged paint |

The effects will share the exposure field but need not increase monotonically with it: for example, salt deposits can concentrate near drying fronts rather than the wettest region.

## 3. Experiment log

### 2026-12-14 — Initial design

Defined the two related materials and the first dry-wall colour network. Blender viewport results and subsequent shader stages have not yet been recorded.
