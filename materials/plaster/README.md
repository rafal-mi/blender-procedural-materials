# Procedural plaster walls in Blender

A Shader Editor study of painted plaster and its deterioration after years of damp exposure.

## Objectives

- Build a dry painted plaster material with subtle colour variation, traces of painting, roughness and fine surface irregularities.
- Derive a second material from the first, representing moisture penetration, discolouration, mineral efflorescence, mould and deterioration of paint.
- Use procedural shader nodes exclusively: no image textures or Python scripts.
- Use real-world spatial scales where practical.

This is a living document. Initial colour and bump networks have been inspected in Blender; the refined bump configuration has now been observed under grazing illumination. Later stages remain proposed.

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

This initial proposal makes the plane vertical, spanning the world X and Z axes. The later observation experiment instead uses the original horizontal XY plane (see section 1.6). With applied scale and the default metre-based working convention, local object coordinates correspond to distances in Blender units.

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

- [x] Verify material in viewport.
- [ ] Inspect colour variation at wall scale.
- [x] Record relief parameter adjustments (section 1.6).
- [x] Insert screenshots of the material and node graph (section 1.6).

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

The refined configuration is verified qualitatively in the experiment in section 1.6. No claim is made that the numerical parameters are measured physical properties.

### 1.6. Standardized observation and grazing illumination

**Experiment — 27 December 2026**

#### A. Refined material

The following settings were confirmed in the Shader Editor. The two noise branches remain independent. Both use the Object output of Texture Coordinate, 3D fBM, Normalize enabled, Detail 2, Roughness 0.5, Lacunarity 2 and Distortion 0.

![Refined dry plaster shader in Blender](images/refined-shader.webp)

| Node | Parameter | Value |
|---|---|---:|
| Colour Noise Texture | Scale | 5.000 |
| Relief Noise Texture | Scale | 150.000 |
| Bump | Strength | 0.180 |
| Bump | Distance | 0.003 |
| Bump | Invert | Disabled |
| Bump | Filter Width | 0.100 |
| Principled BSDF | Metallic | 0.000 |
| Principled BSDF | Roughness | 0.850 |
| Principled BSDF | IOR | 1.500 |

The colour ramp is unchanged. The relief noise has a nominal characteristic length of about 6.7 mm at the metre-scale convention; this is not an exact feature diameter. Keep this configuration as the reference for the next material stage.

#### B. Orthographic observation at a known physical scale

For this experiment the actual plane is horizontal, centered at the origin in the world XY plane, rather than the vertical XZ plane originally proposed in section 1.2. It measures 2 × 2 m. We use one Blender unit per metre.

1. Add or select a camera. Set Location to (0, 0, 3) m, Rotation to (0°, 0°, 0°) and Scale to (1, 1, 1).
2. In Camera Data Properties → Lens, choose **Orthographic**; set Shift X and Y to zero.
3. In Output Properties → Format, use a square resolution (e.g. 1024 × 1024 px), square pixels and 100% resolution.
4. Enter Camera View (Numpad 0) and select Material Preview. Judge only the region inside the camera frame.
5. Change Orthographic Scale, not the plane dimensions or the viewport zoom.

For a perpendicular orthographic camera and a square image with square pixels, the observation region is a square of side length $L$ equal to the Orthographic Scale in Blender units. Camera distance does not affect the size of that region.

| Orthographic Scale | Observed region | Status |
|---:|---|---|
| 2.000 | 2 m × 2 m | Observed |
| 0.200 | 20 cm × 20 cm | Observed |
| 0.050 | 5 cm × 5 cm | Available for future close-up |

![Orthographic Scale 2.000: camera frame coincides with the plane](images/camera-2m.webp)

![Orthographic Scale 0.200: a 20 × 20 cm region](images/camera-20cm.webp)

The first frame coincides with the edges of the 2 m plane. In the second, the plane extends beyond the camera frame. The displayed frame size in screen pixels is not a measure of its physical size.

#### C. Controlled illumination experiment

The initial HDRI produced little discernible relief, and changing its rotation did not produce an appreciable visual change. A directed scene light revealed the texture.

Use a Point light, with the following proposed settings: Power 500 W, Radius 0.02 m. These values were recommended but are not independently verified in the screenshots. In Material Preview, enable Scene Lights, disable Scene World and set the studio HDRI Strength to 0 so that only the scene light contributes. The screenshots confirm the light positions; the full light data and preview settings are not visible.

Keep Orthographic Scale at 0.200 and the material unchanged. Set the light Location X to −1 m, Y to 0 m, and vary its Z coordinate:

| Light Z | Elevation at the plane centre | Observed relief |
|---:|---:|---|
| 0.2 m | 11.31° | Clearly visible, convincing plaster relief |
| 0.5 m | 26.57° | Subtle relief |
| 1.0 m | 45° | Almost imperceptible relief |

![Z = 0.2 m: grazing light exposes plaster irregularities](images/light-z-0.2m.webp)

![Z = 0.5 m: less pronounced relief](images/light-z-0.5m.webp)

![Z = 1.0 m: nearly smooth apparent surface](images/light-z-1m.webp)

The screenshots are unmodified Material Preview observations, not final renders.

#### D. Mathematical interpretation

Let $p=(0,0,0)$ be the centre of the plane and let the point light be at $\mathbf q=(-1,0,z)$, in metres. The distance from the centre to the light is $r=\sqrt{1+z^2}$ (with coordinates expressed numerically in metres). The unit vector towards the light at any surface point $p$ is

```math
\mathbf l(p)=\frac{\mathbf q-p}{\|\mathbf q-p\|}.
```

At the centre, the nominal elevation above the plane is

```math
\alpha=\arctan\frac{z}{1\,\mathrm m}.
```

For an ideal isotropic point source with radiant intensity $I$, the diffuse irradiance at $p$ is given by the cosine and inverse-square laws:

```math
E(p)=\frac{I}{\|\mathbf q-p\|^2}\max(0,\langle\mathbf n(p),\mathbf l(p)\rangle).
```

For an ideal Lambertian surface with diffuse reflectance $\rho$, outgoing diffuse radiance is $\rho E(p)/\pi$. In this simplified shading model, $\mathbf n(p)$ denotes the unit shading normal, perturbed by the Bump node. It need not equal the true geometric normal. The Principled BSDF is more complex than this idealized model.

Under grazing illumination, the dot product for an unperturbed horizontal surface is small ($\sin\alpha$), so a small change in the shading normal can produce a large *relative* change in the illumination. The experiment also changes the distance to the light and thus the irradiance; it is not an isolated comparison of elevation angles. The angle varies slightly across the observed square. A constant-distance arc or a Sun light with fixed strength would enable a more controlled angular comparison.

#### E. Reference for subsequent experiments

Use the 20 × 20 cm observation region and the position (−1, 0, 0.2) m for revealing the existing relief. The light power and radius should be recorded from Light Data Properties when the scene is next saved. Retain all refined material parameters before adding directional painting traces. A successful material can appear nearly featureless under unsuitable illumination.

### 1.7. Subsequent dry-wall stages (planned)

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

Defined the two related materials and the first dry-wall colour network. The initial shader network was inspected and relief became visible in a close-up. Refined bump settings remained to be tested at this stage.

### 2026-12-27 — Observation scale and illumination

Confirmed the refined shader settings, established square orthographic camera framing, and compared the appearance of relief at three point-light elevations. Six screenshots are embedded in section 1.6. The 5 cm close-up and final calibrated lighting remain future work.
