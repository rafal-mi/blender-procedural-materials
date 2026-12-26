# Reflection

## Mathematical definition

We study an ordinary mesh in Material Preview in the view of a perspective camera. Let $S$ denote the mesh surface and $O$ the camera origin, with $O\notin S$.

For each point $P$ of $S$, let $\mathbf n(P)$ denote the unit shading normal at $P$ in the world basis. For our flat plane this is the unit normal to the plane. Let $\mathbf i(P)$ denote the unit vector directed from $O$ towards $P$:

$$
\mathbf i(P)=\frac{\overrightarrow{OP}}{\|\overrightarrow{OP}\|}.
$$

The Reflection output describes the direction obtained by reflecting $\mathbf i(P)$ across the plane through $P$ perpendicular to $\mathbf n(P)$. For a planar face this is the plane of the face itself.

### Derivation

Fix a point $P$ of $S$ and write $\mathbf i=\mathbf i(P)$ and $\mathbf n=\mathbf n(P)$.

Let $\mathbf i_{\perp}$ be the orthogonal projection of $\mathbf i$ onto the line spanned by $\mathbf n$, and let $\mathbf i_{\parallel}$ be the remaining component, parallel to the reflection plane. Since $\mathbf n$ is a unit vector,

$$
\mathbf i_{\perp}=\langle\mathbf i,\mathbf n\rangle\mathbf n,
\qquad
\mathbf i_{\parallel}=\mathbf i-\mathbf i_{\perp}.
$$

![Incident direction, reflected direction and their decomposition into parallel and perpendicular components](images/reflection-vector.svg)

The drawing is schematic; the normal arrow indicates direction, rather than its length. Reflection preserves the parallel component and reverses the perpendicular component.

Let $\mathbf T:S\to\mathbb R^3$ denote the Reflection mapping (its values are expressed in the world basis). We obtain

$$
\mathbf T(P)=\mathbf i_{\parallel}-\mathbf i_{\perp}.
$$

Substitution yields

$$
\boxed{\mathbf T(P)=\mathbf i(P)-2\langle\mathbf i(P),\mathbf n(P)\rangle\mathbf n(P)}.
$$

This model agrees with the EEVEE implementation, which reflects the direction from the viewer towards the shading point using the world-space shading normal. The result is a unit vector, since reversing one of two orthogonal components preserves the norm.

Unlike the Normal output, Reflection depends on the viewing direction as well as the normal.

## Experiment 1: a plane in front of the camera

Start with a fresh default XY plane and assign **Reflection Material**. In Object Mode translate the plane by one unit along global Z (G Z 1). The plane's location is $(0,0,1)^T$, its scale is one on each axis, and its rotation angles are zero.

Connect the **Reflection** output socket of the **Texture Coordinate** node directly to the **Surface** input socket of the **Material Output** node. Leave From Instancer disabled.

Use a perspective camera located at $(0,0,3)^T$, with zero rotation angles and unit scale. Enter camera view (Numpad 0) in Material Preview.

Let $P$ be a point of the plane with world coordinates $(x,y,1)^T$. Its unit normal and incident direction, expressed in world coordinates, are

$$
\mathbf n(P)=
\begin{pmatrix}
0\\
0\\
1
\end{pmatrix},
\qquad
\mathbf i(P)=
\frac{1}{\sqrt{x^2+y^2+4}}
\begin{pmatrix}
x\\
y\\
-2
\end{pmatrix}.
$$

The reflection reverses the third component of the incident direction. The predicted Reflection output is

$$
\boxed{
\mathbf T(P)=
\frac{1}{\sqrt{x^2+y^2+4}}
\begin{pmatrix}
x\\
y\\
2
\end{pmatrix}
}.
$$

Prediction: blue is visible throughout the plane, with red towards positive X and green towards positive Y.

![Reflection Material on the XY plane at height one](images/reflection-experiment-01-plane.webp)

Observation: the colour pattern agrees with the prediction.

## Experiment 2: isolate the third component

Continue with the same plane and camera. Connect the Reflection output socket to the Vector input socket of a **Separate XYZ** node. Connect its **Z** output socket to the first Value input socket of a **Math** node set to **Greater Than**. Set Threshold to 0.990 and connect the Math node's Value output socket to Surface.

Let $T_3(P)$ be the third component of $\mathbf T(P)$. By Experiment 1's formula,

$$
T_3(P)=\frac{2}{\sqrt{x^2+y^2+4}}.
$$

The Greater Than node returns 1 (displayed as white) when its first input exceeds the threshold, and 0 (displayed as black) otherwise. Thus a point $P$ of the plane is predicted to be white if and only if

$$
T_3(P)>0.99.
$$

Since both sides of this inequality are positive, it is equivalent to

$$
x^2+y^2<4\left(\frac{1}{0.99^2}-1\right).
$$

Prediction: a white disk centred at $(0,0,1)^T$, with radius

$$
2\sqrt{\frac{1}{0.99^2}-1}\approx 0.285.
$$

The rest of the plane is black.

![A white disk produced by testing the third Reflection component against 0.990](images/reflection-experiment-02-disk.webp)

Observation: the white disk appears at the centre of the plane. In the screenshot the disk's diameter is approximately 120 pixels and the plane's side approximately 416 pixels. Since the default plane has side length two Blender units and is viewed head-on, their ratio estimates the disk radius as $120/416\approx 0.288$ Blender units, close to the prediction. This is a visual measurement from a screenshot, not a direct numerical measurement of the shader output.

The experiments support the model for a flat mesh in perspective camera view. Other camera configurations, smooth shading and environment textures are deferred.

References: [Blender Texture Coordinate node](https://docs.blender.org/manual/en/latest/render/shader_nodes/input/texture_coordinate.html), [EEVEE reflection coordinate implementation](https://fossies.org/dox/blender-5.2.3/eevee__nodetree__lib_8bsl_8hh_source.html), [world-space view direction](https://fossies.org/dox/blender-5.2.4/draw__shader__shared_8hh_source.html).
