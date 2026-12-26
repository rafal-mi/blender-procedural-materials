# Window

## Mathematical definition

We study a perspective camera in Material Preview in camera view. In Blender, set the camera's object Scale X, Y and Z to 1 (unit scale), and set Shift X and Shift Y in Camera Data Properties → Lens to 0 (zero lens shift).

As in the [Camera chapter](camera.md#depth), let $O$ denote the camera origin, and let $\mathbf h$, $\mathbf u$ and $\mathbf f$ be the Right, Up and Forward unit vectors, respectively. Let $S$ denote the surface of an ordinary mesh lying entirely in front of the camera.

For each point $P$ of $S$, let $X,Y,Z$ denote the coordinates returned by the **Camera** output socket. In the orthonormal basis $(\mathbf h,\mathbf u,\mathbf f)$, they are

$$
\begin{pmatrix}
X\\
Y\\
Z
\end{pmatrix} =
\begin{pmatrix}
\langle\overrightarrow{OP},\mathbf h\rangle\\
\langle\overrightarrow{OP},\mathbf u\rangle\\
\langle\overrightarrow{OP},\mathbf f\rangle
\end{pmatrix}.
$$

In particular, $Z$ is the signed depth defined in the Camera chapter, and $Z>0$ for every point of $S$. We use this coordinate system with origin $O$ throughout the derivation.

### Perspective projection

The image we mean is the two-dimensional image the camera is intended to render. To describe its geometry, choose an auxiliary plane perpendicular to the optical axis at a distance $d>0$ in front of $O$. Let $\Pi$ denote this image plane:

$$
\Pi=\mathbb R\times\mathbb R\times\{d\}.
$$

Let $Q$ denote the intersection of the ray from $O$ through $P$ with $\Pi$. The point $Q$ is the perspective projection of $P$ onto $\Pi$. Let $q_x,q_y$ denote its first two coordinates.

![Similar triangles in the XZ and YZ coordinate planes](images/window-perspective-projection.svg)

The two drawings show the orthogonal projections of $P$ and $Q$ onto the XZ and YZ coordinate planes. In the upper drawing, the small green right triangle and the large blue right triangle are similar because they share the angle at $O$. Their corresponding legs have lengths $d$ and $Z$, and $|q_x|$ and $|X|$. In the lower drawing, the small green right triangle and the large blue right triangle are likewise similar, with corresponding legs of lengths $d$ and $Z$, and $|q_y|$ and $|Y|$. We are not comparing triangles from different drawings. The diagram shows positive horizontal and vertical coordinates; for negative coordinates the same ratios hold with the appropriate sign. When a coordinate is zero, its projection is also zero. Thus:

$$
q_x=\frac{dX}{Z},
\qquad
q_y=\frac{dY}{Z}.
$$

The coordinates of $Q$ are therefore

$$
\begin{pmatrix}
\dfrac{dX}{Z} \\
\dfrac{dY}{Z} \\
d
\end{pmatrix}.
$$

### The camera frame and normalization

The camera frame is the rectangle in $\Pi$ that bounds the part of the projection included in the rendered image. Its sides are parallel to the camera's local X and Y axes. With zero lens shift its centre is $(0,0,d)^T$, the intersection of the optical axis with $\Pi$.

Let $a>0$ and $b>0$ be the half-width and half-height of the camera frame in $\Pi$. They are determined by the camera's field of view and frame proportions at the chosen distance $d$. The camera frame is the rectangle

$$
[-a,a]\times[-b,b]\times\{d\}.
$$

Let $u$ and $v$ be the **normalized coordinates** of $Q$: the horizontal and vertical coordinates measured from the left and bottom edges of the camera frame, respectively, in units of its full width $2a$ and full height $2b$.

$$
u=\frac{q_x+a}{2a},
\qquad
v=\frac{q_y+b}{2b}.
$$

These affine functions map the intervals $[-a,a]$ and $[-b,b]$ onto $[0,1]$, respectively. Outside those intervals the same formulas apply, without clamping.

The choice of $d$ is arbitrary: changing $d$ while keeping the camera settings fixed scales $q_x,q_y,a,b$ in the same proportion. Thus $u$ and $v$ do not depend on this choice.

Substituting the perspective projection formulas for $q_x$ and $q_y$, our mathematical model for the **Window** output socket of the **Texture Coordinate** node is the mapping

$$
\mathbf{T}:S\longrightarrow\mathbb R^3
$$

defined by

$$
\mathbf{T}(P)=
\begin{pmatrix}
\displaystyle\frac12+\frac{dX}{2aZ} \\
\displaystyle\frac12+\frac{dY}{2bZ} \\
0
\end{pmatrix}.
$$

The four corners of the camera frame correspond to:

| Corner | Window output |
| --- | --- |
| Bottom left | $(0,0,0)^T$ |
| Bottom right | $(1,0,0)^T$ |
| Top left | $(0,1,0)^T$ |
| Top right | $(1,1,0)^T$ |

Unlike the Camera mapping, the perspective Window mapping is not an affine transformation of three-dimensional coordinates: it divides by depth. Points along the same ray from the camera origin have the same Window coordinates. Thus this projection is not a change of basis.

## Experiment 1: the default plane

Start with a fresh default XY plane with identity transform. Create and assign **Window Material**. Connect the **Window** output socket of the **Texture Coordinate** node directly to the **Surface** input socket of the **Material Output** node. Leave From Instancer disabled.

Use the same perspective camera configuration as in Experiment 1 of the Camera chapter: camera location $(0,0,3)^T$, all rotation angles zero and unit scale. Set Shift X and Shift Y to zero. Enter camera view (Numpad 0) and switch to Material Preview.

Prediction: red increases from left to right and green increases from bottom to top of the camera frame; no blue is expected.

![Window Material on the default plane in camera view](images/window-experiment-01-default.webp)

Observation: the red and green gradients are aligned with the camera frame, and no blue is visible. The dashed camera frame crosses the plane; its exterior is darkened by the viewport's passepartout.

### Verify the third component

Connect the Window output socket to the Vector input socket of a **Separate XYZ** node. Connect its **Z** output socket to the first Value input of a **Math** node set to **Compare**. Set the second Value to 0.000 and Epsilon to 0.001. Connect the Math node's Value output socket to Surface.

Prediction: the plane is white (comparison result 1).

![Compare of the third Window component with zero](images/window-experiment-01-compare.webp)

Observation: the plane is white, with the part outside the camera frame darkened by the passepartout. The test supports the predicted zero third component within the comparison tolerance.

## Experiment 2: outside the camera frame

Continue with the same plane and camera. Connect the **Y** output socket of Separate XYZ to a Math node set to **Less Than**, with Threshold 0.000. Connect its Value output socket to Surface.

Prediction: only the part of the plane below the camera frame is white; the remainder is black.

![Less Than comparison of the second Window component with zero](images/window-experiment-02-less-than.webp)

Observation: the white region (darkened to grey by the passepartout) begins exactly at the lower edge of the camera frame. In this viewport experiment, the Window coordinates are not clamped to the unit square.

$$
\mathbf T(S)\not\subseteq [0,1]^2\times\{0\}.
$$

Here $\mathbf T(S)$ denotes the image of the surface under the Window mapping.

## Experiment 3: translation towards the camera

Continue with the same plane and camera. Restore the direct connection from Window to Surface. In Object Mode select the plane and translate it by one unit along global Z (G Z 1). Do not move the camera.

Let $S'$ denote the resulting surface, and let $\varphi:S\to S'$ map each point of the original plane to its translated point. Let $\mathbf T':S'\to\mathbb R^3$ denote the Window mapping on the resulting surface.

For a point $P$ of the original plane with world coordinates $(x,y,0)^T$, its Camera output is $(x,y,3)^T$. The corresponding translated point $\varphi(P)$ has world coordinates $(x,y,1)^T$ and Camera output $(x,y,2)^T$.

The Window mappings at corresponding points are therefore

$$
\mathbf{T}(P)=
\begin{pmatrix}
\frac12+\frac{dx}{6a}\\
\frac12+\frac{dy}{6b}\\
0
\end{pmatrix},
\qquad
\mathbf{T}'(\varphi(P))=
\begin{pmatrix}
\frac12+\frac{dx}{4a}\\
\frac12+\frac{dy}{4b}\\
0
\end{pmatrix}.
$$

Prediction: the plane occupies a larger part of the image, but the colour gradient remains aligned with the camera frame.

![Window Material after translating the plane towards the camera](images/window-experiment-03-translation.webp)

Observation: the plane extends beyond all four edges of the camera frame. The gradient remains aligned with the frame. The colours at corresponding points of the mesh need not remain the same, unlike the UV mapping under this translation.

The experiments corroborate the model qualitatively and test the third component within a numerical tolerance. Other camera projections, lens shifts, numerical checks of the first two components, and arbitrary viewport views are deferred.

References: [Blender Texture Coordinate node](https://docs.blender.org/manual/en/latest/render/shader_nodes/input/texture_coordinate.html), [Blender camera settings](https://docs.blender.org/manual/en/latest/render/cameras.html).
