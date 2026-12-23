# Window

## Mathematical definition

We study an ordinary mesh in front of a perspective camera with zero lens shift and unit scale, in Material Preview in camera view.

Let $S$ denote the surface of the mesh. For a point $P$ of $S$, let $X,Y,Z$ be the three components of the [Camera](camera.md) output at $P$, where $Z>0$ is the positive depth.

Choose an image plane perpendicular to the viewing direction at a distance $d>0$ from the camera origin. In these camera coordinates, the image plane has third coordinate $d$. Let $Q$ be the intersection of the ray from the camera origin through $P$ with that plane.

By similarity of triangles, the coordinates of $Q$ are

$$
\begin{pmatrix}
\dfrac{dX}{Z} \\
\dfrac{dY}{Z} \\
d
\end{pmatrix}.
$$

Let $a>0$ and $b>0$ be the half-width and half-height of the camera frame in the chosen image plane. The camera frame is the rectangle

$$
[-a,a]\times[-b,b]\times\{d\}.
$$

Normalize the horizontal and vertical intervals to $[0,1]$. Our mathematical model for the **Window** output socket of the **Texture Coordinate** node is the mapping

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

Use the same perspective camera configuration as in Experiment 1 of the Camera chapter: camera location $(0,0,3)^T$, all rotation angles zero and unit scale. Use zero lens shift. Enter camera view (Numpad 0) and switch to Material Preview.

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

Reference: [Blender Texture Coordinate node](https://docs.blender.org/manual/en/latest/render/shader_nodes/input/texture_coordinate.html).
