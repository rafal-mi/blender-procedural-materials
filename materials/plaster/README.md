# Procedural plaster walls in Blender

A Shader Editor study of painted plaster and its deterioration after years of damp exposure.

## Objectives

- Build a dry painted plaster material with subtle colour variation, traces of painting, roughness and fine surface irregularities.
- Derive a second material from the first, representing moisture penetration, discolouration, mineral efflorescence, mould and deterioration of paint.
- Use procedural shader nodes exclusively: no image textures or Python scripts.
- Use real-world spatial scales where practical.

This is a living document. Initial colour and bump networks have been inspected in Blender; refined settings and later stages remain proposed.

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

![Initial colour variation network](diagrams/01-colour-variation.svg)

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

Use Linear interpolation. The Color Ramp connection replaces the initial constant Base Color. Select each triangular stop, open its colour field, enter the eight-digit hex value (C9C2B3FF or DDD7CBFF), and press Enter. The selected marker may appear white; verify the assigned colour by reopening the colour field. The subtle gradient is intentional.

#### Why Object coordinates?

Generated coordinates normalize the object's bounding box. Object coordinates instead describe positions in the local coordinate system, allowing a consistent approximate spatial scale when object scale is applied. Noise Scale 5 corresponds to a characteristic input-space length of roughly 1/5 Blender unit (about 20 cm here), not an exact feature diameter or wavelength.

#### Expected result and verification

The wall should appear warm ivory, with gentle, irregular colour variations. It should not yet look dirty, cracked or visibly textured in relief.

- [ ] Verify material in viewport.
- [ ] Inspect colour variation at wall scale.
- [ ] Record any parameter adjustments.
- [ ] Insert screenshot of the wall and node graph after verification.

### 1.5. Surface irregularities — Bump mapping

Even carefully finished painted plaster contains small surface irregularities. Model these with a procedural height field:

$h(\mathbf r)=aN(s\mathbf r)$

Here r is position in object coordinates, N is three-dimensional noise, s is its spatial scale, and a is a nominal height amplitude. Bump mapping perturbs the shading normal using local height differences; it does not modify mesh geometry.

#### Shader implementation

Add a second Noise Texture and a Bump node. Reuse the existing Texture Coordinate node.

![Initial colour and bump network](diagrams/02-surface-relief.svg)

| Output | Input |
|---|---|
| Texture Coordinate — Object | Second Noise Texture — Vector |
| Second Noise Texture — Factor | Bump — Height |
| Bump — Normal | Principled BSDF — Normal |

Set the second noise to 3D, Detail 2, Roughness 0.5, Distortion 0; leave Invert disabled on Bump. The initial noise scales 5 and 500 correspond to approximate characteristic lengths of 20 cm and 2 mm on the metre-scale wall, not exact wavelengths.

#### Experimental exaggeration

| Parameter | Initial proposal | Exaggerated test proposal | Refined proposal |
|---|---:|---:|---:|
| Noise Scale | 500 | 50 | 150 |
| Bump Strength | 0.3 | 1.0 | 0.18 |
| Bump Distance | 0.001 | 0.02 | 0.003 |
| BSDF Roughness | 0.85 | 0.5 | 0.85 |

The initial node screenshot showed the proposed bump settings but BSDF Roughness was actually 0.5. Relief was difficult to see at the original viewing angle. For diagnosis, exaggerate the effect and inspect close up.

1. Maximize the 3D viewport with Ctrl+Space (View → Area → Toggle Maximize Area).
2. Select Front View (Numpad 1; View → Viewpoint → Front).
3. Frame Selected (Numpad period; View → Frame Selected).
4. Zoom considerably, then orbit slightly in Material Preview.

#### Observations — 14 December 2026

The close-up screenshot showed clearly visible fine relief. The user confirmed that the texture was observable. The apparent directional streaking may be related to perspective and illumination; the isotropic noise network has no deliberate directional scaling. The exact numerical settings at the time of this close-up have not been confirmed.

Noise Scale controls characteristic feature size, Distance controls the nominal height scale, and Strength controls the intensity of the normal perturbation. Their interaction with viewing distance and illumination determines perceived relief.

The refined configuration remains to be verified. No claim is made that the numerical parameters are measured physical properties.

### 1.6. Subsequent dry-wall stages (planned)

1. Directional noise for painting traces.
2. Procedural roughness variation.
3. Finer bump mapping for paint grain.
4. Evaluate the result under grazing and diffuse illumination.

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

Defined the two related materials and the first dry-wall colour network. The initial shader network was inspected and relief became visible in a close-up. Refined bump settings remain to be tested. Screenshots are not yet stored in the repository.
