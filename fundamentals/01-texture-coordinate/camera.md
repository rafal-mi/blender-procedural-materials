# Camera

## Mathematical definition

We study an ordinary mesh viewed through the active scene camera in Material Preview, with the camera at unit scale.

Let $S$ denote the surface of the mesh, $W$ the world coordinate system and $R$ the local coordinate system of the camera object. For a point $P$ of $S$, let $P$'s world and camera-object coordinate vectors be ${}^W\mathbf{p}$ and ${}^R\mathbf{p}$, respectively.

Let $B_R=(\mathbf{r}_1,\mathbf{r}_2,\mathbf{r}_3)$ be the basis of the camera object's local coordinate system and $B_W=(\mathbf{w}_1,\mathbf{w}_2,\mathbf{w}_3)$ the basis of the world coordinate system.

The camera object's basis vectors have a geometric meaning. Let $\mathbf h$ (Right) be the unit vector towards the right edge of the rendered image, $\mathbf u$ (Up) the unit vector towards the upper edge, and $\mathbf f$ (Forward) the unit vector pointing in the direction in which the camera looks. These vectors are mutually orthogonal. Blender's camera looks along its negative local Z axis, with positive local X to the right and positive local Y up. Consequently,

$$
\mathbf r_1=\mathbf h,\qquad
\mathbf r_2=\mathbf u,\qquad
\mathbf r_3=-\mathbf f.
$$

The camera-object basis $B_R=(\mathbf h,\mathbf u,-\mathbf f)$ is right-handed. The Right vector can be obtained from the Forward and Up vectors by

$$
\mathbf h=\mathbf f\times\mathbf u.
$$

The viewing direction alone does not determine the camera orientation: rotating the camera about the line through its origin in the Forward direction leaves the Forward vector unchanged while changing the Up and Right vectors.

As in the [Object chapter](object.md), let $A$ be the change-of-basis matrix from the **old basis** $B_R$ to the **new basis** $B_W$. Its columns are the camera object's basis vectors expressed in the world basis:

$$
A=
\begin{pmatrix}
\lbrack\mathbf{r}_1\rbrack_{B_W} & \lbrack\mathbf{r}_2\rbrack_{B_W} & \lbrack\mathbf{r}_3\rbrack_{B_W}
\end{pmatrix}.
$$

Each bracketed expression denotes the coordinate column vector of the indicated camera-object basis vector in the world basis. Consequently, $A^{-1}$ changes vector coordinates in the opposite direction, from $B_W$ to $B_R$.

Let $\mathbf{b}$ be the world coordinate vector of the camera's origin. Then

$$
{}^R\mathbf{p}=A^{-1}({}^W\mathbf{p}-\mathbf{b}).
$$

### Depth

Let $O$ denote the camera origin. The optical axis is the line through $O$ directed by the Forward vector $\mathbf f$. Let $\Pi_0$ denote the plane through $O$ perpendicular to $\mathbf f$.

For a point $P$ of the mesh, let $H$ be its orthogonal projection onto the optical axis. Since $\mathbf f$ is a unit vector, there is a unique scalar $Z$ such that

$$
\overrightarrow{OH}=Z\mathbf f.
$$

We call $Z$ the **depth** of $P$ relative to the camera. Equivalently, depth is the signed Euclidean distance of $P$ from $\Pi_0$, positive in front of the camera and negative behind it.

![Depth as orthogonal projection onto the optical axis, distinguished from the distance from the camera origin](images/camera-depth.svg)

The diagram shows a two-dimensional section containing the optical axis and $P$. The depth of $P$ is positive in this example. The distance from $O$ to $P$ is the length of the diagonal segment, not the length of the axial segment.

By orthogonality, $\overrightarrow{HP}$ is perpendicular to $\mathbf f$. Taking the inner product of $\overrightarrow{OP}=\overrightarrow{OH}+\overrightarrow{HP}$ with $\mathbf f$ gives

$$
Z=\langle\overrightarrow{OP},\mathbf f\rangle.
$$

### Camera mapping

The **Camera** output socket of the **Texture Coordinate** node uses a coordinate system with the camera's local X and Y directions but with the third direction reversed: positive depth is in the direction in which the camera looks. This convention is explicit in the [EEVEE Camera coordinate implementation](https://fossies.org/dox/blender-5.2.4/eevee__nodetree__lib_8bsl_8hh_source.html).

Let $D$ denote the matrix that reverses the sign of the third component:

$$
D=
\begin{pmatrix}
1 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & -1
\end{pmatrix}.
$$

Our mathematical model for the Camera output is the mapping

$$
\mathbf{T}:S\longrightarrow\mathbb{R}^3,
\qquad \mathbf{T}(P)=D {}^R\mathbf{p}.
$$

Equivalently,

$$
\boxed{\mathbf{T}(P)=DA^{-1}({}^W\mathbf{p}-\mathbf{b})}.
$$

Let $T_1(P),T_2(P),T_3(P)$ be the three components of $\mathbf T(P)$. Since the camera's basis is orthonormal, the mapping can also be expressed using Euclidean inner products:

$$
\mathbf T(P)=
\begin{pmatrix}
\langle\overrightarrow{OP},\mathbf h\rangle \\
\langle\overrightarrow{OP},\mathbf u\rangle \\
\langle\overrightarrow{OP},\mathbf f\rangle
\end{pmatrix}.
$$

In particular, $T_3(P)$ equals the depth $Z$ defined above.

These are three-dimensional coordinates, not projected two-dimensional image coordinates. The experiments below test the model in two camera configurations.

## Experiment 1: a camera above the plane

Create a fresh default XY plane with identity transform. Create and assign **Camera Material**. Connect the **Camera** output socket of the **Texture Coordinate** node directly to the **Surface** input socket of the **Material Output** node. Leave From Instancer disabled.

Select the active camera and set its location to $(0,0,3)^T$ and its three rotation angles to zero. Set its scale to one on all three axes. Enter camera view (Numpad 0) and switch to Material Preview.

With all rotation angles zero, the camera-object basis coincides with the world basis: $\mathbf r_1=\mathbf w_1$, $\mathbf r_2=\mathbf w_2$ and $\mathbf r_3=\mathbf w_3$. The Forward vector is $-\mathbf w_3$, so the camera looks towards the XY plane.

Let $P$ be a point of the plane with world coordinates $(x,y,0)^T$. Let $I$ be the $3\times 3$ identity matrix. Since $A=I$ and $\mathbf{b}=(0,0,3)^T$, the ordinary local coordinates of the camera object are

$$
{}^R\mathbf{p}=(x,y,-3)^T.
$$

Prediction for the Camera output:

$$
\boxed{\mathbf{T}(P)=(x,y,3)^T}.
$$

All points of the XY plane have depth 3, but their Euclidean distances from the camera origin are $\sqrt{x^2+y^2+9}$.

![Plane with Camera output connected directly to Surface, seen in camera view](images/camera-experiment-01-default.webp)

Observation: blue is visible throughout the plane, while red and green vary along the horizontal and vertical directions, respectively. The darker area outside the camera frame is a viewport display effect.

### Verify the third component

The direct colour display cannot distinguish a depth of three from other sufficiently large positive values. We use a comparison instead.

Connect the **Camera** output socket of the Texture Coordinate node to the **Vector** input socket of a **Separate XYZ** node. Connect its **Z** output socket to the first **Value** input of a **Math** node set to **Compare**. Connect the Math node's **Value** output socket to the Surface input of Material Output.

Set the second Value of the Compare node to 3.000 and Epsilon to 0.001. The comparison tests whether $T_3(P)$ differs from 3 by at most approximately 0.001.

Prediction: the plane is white (comparison result 1).

![Compare node with Value 3.000 and Epsilon 0.001; the plane appears white](images/camera-experiment-01-compare-pass.webp)

Observation: the visible plane is white. This is consistent with the tested values satisfying

$$
|T_3(P)-3|\leq 0.001.
$$

For a negative control, change only the second Value to 3.010, leaving Epsilon at 0.001.

Prediction: the plane is black (comparison result 0).

![Compare node with Value 3.010 and Epsilon 0.001; the plane appears black](images/camera-experiment-01-compare-fail.webp)

Observation: the plane is black. Both comparison results support the positive depth of three, within the comparison tolerance.

## Experiment 2: camera rotation

Continue with the plane and camera from Experiment 1. Restore the direct connection from the **Camera** output socket to the **Surface** input socket. Select the camera in Object Mode and rotate it by 90 degrees about global Z (R Z 90), keeping its location unchanged.

The camera's positive local X direction now coincides with positive world Y, and its positive local Y direction with negative world X. The local Z direction is unchanged. By the change-of-basis derivation in the [Object chapter](object.md#experiment-5-reference-rotation), the inverse matrix is

$$
A^{-1}=
\begin{pmatrix}
0 & 1 & 0 \\
-1 & 0 & 0 \\
0 & 0 & 1
\end{pmatrix}.
$$

The plane has not moved. Let $\mathbf{T}':S\longrightarrow\mathbb{R}^3$ denote the Camera output mapping after the rotation. For a point $P$ with world coordinates $(x,y,0)^T$, the prediction is

$$
\boxed{\mathbf{T}'(P)=(y,-x,3)^T}.
$$

![Camera rotated by 90 degrees; the world axes change orientation relative to the camera frame while the colour pattern remains aligned with the frame](images/camera-experiment-02-rotation.webp)

Observation: the colours retain their orientation relative to the camera frame, while the world axes rotate relative to the frame. This qualitatively corroborates the predicted change of basis.

The comparison experiment tests the third coordinate numerically within a tolerance. The colour gradients corroborate the first two coordinates qualitatively. We have not tested other camera configurations or arbitrary viewport views.

References: [Blender Texture Coordinate node](https://docs.blender.org/manual/en/latest/render/shader_nodes/input/texture_coordinate.html), [camera axis conventions (Blender developer forum)](https://devtalk.blender.org/t/axis-systems-used-in-blender-and-cycles/13212).
