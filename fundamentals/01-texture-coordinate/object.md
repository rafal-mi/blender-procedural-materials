# Object

The **Object** field of the **Texture Coordinate** node selects a reference object for the **Object** output socket only. It has no effect on the **Generated** output socket.

## Mathematical definition

Let $S$ be the surface of the shaded mesh. Let $W$ denote the world coordinate system and $R$ the reference object coordinate system. When the **Object** field is empty, $R$ is the shaded object's local coordinate system; otherwise it is the selected reference object's coordinate system.

For each point $P$ of $S$, let ${}^W\mathbf{p}$ and ${}^R\mathbf{p}$ denote the three-component column vectors of its coordinates in $W$ and $R$, respectively.

The **Object** output socket of the **Texture Coordinate** node defines the mapping

$$
\mathbf{T}:S\longrightarrow\mathbb{R}^3,
\qquad \mathbf{T}(P)={}^R\mathbf{p}.
$$

Our aim is to express $\mathbf{T}(P)$ in terms of the world coordinates ${}^W\mathbf{p}$ of $P$.

Let $A$ be the invertible $3\times 3$ matrix of the linear part (rotation, scale and potentially shear) of the affine transformation from $R$ to $W$. Let $\mathbf{b}$ be the three-component translation vector, expressed in world coordinates. Then

$$
{}^W\mathbf{p}=A {}^R\mathbf{p}+\mathbf{b}.
$$

Subtract $\mathbf{b}$ from both sides and multiply by $A^{-1}$:

$$
{}^R\mathbf{p}=A^{-1}({}^W\mathbf{p}-\mathbf{b}).
$$

By the definition of $\mathbf{T}$,

$$
\boxed{\mathbf{T}(P)=A^{-1}({}^W\mathbf{p}-\mathbf{b})}.
$$

Equivalently, we can express the same transformation in homogeneous coordinates. Let $\mathbf{0}$ be the three-component zero column vector, and let ${}^W M_R$ be the $4\times 4$ matrix mapping homogeneous coordinates from $R$ to $W$:

$$
{}^W M_R=
\begin{pmatrix}
A & \mathbf{b} \\
\mathbf{0}^T & 1
\end{pmatrix}.
$$

The formula for the **Object** output in homogeneous coordinates is therefore

$$
\begin{pmatrix}
\mathbf{T}(P) \\
1
\end{pmatrix}
=({}^W M_R)^{-1}
\begin{pmatrix}
{}^W\mathbf{p} \\
1
\end{pmatrix}.
$$

There is no bounding-box normalization.

## Experiment 1: default plane

Create a fresh default XY plane with identity transform. Assign a material containing a **Texture Coordinate** node and a **Material Output** node. Connect the **Object** output socket of the **Texture Coordinate** node to the **Surface** input socket of the **Material Output** node. Leave the Object field of the Texture Coordinate node empty.

For a point $P$ on the plane, denote its local coordinates by $(x,y,0)^T$.

Prediction:

$
\mathbf{T}(P)=(x,y,0)^T.
$

Viewed from above with positive X to the right and positive Y upwards, the four regions are:

| Region | Coordinates | Visible colour |
|---|---|---|
| Upper left | $x<0$, $y>0$ | Green |
| Upper right | $x>0$, $y>0$ | Red and green |
| Lower left | $x<0$, $y<0$ | Black |
| Lower right | $x>0$, $y<0$ | Red |

Negative channel values are not distinguishable numerically in this display.

Observation: all four regions appeared as predicted, with no visible blue.

![Material Preview of the default XY plane and the Object output connected to Material Output](images/object-experiment-01-default-plane.webp)

*Experiment 1. The Object output socket is connected directly to Surface and the Object field is empty. The plane exhibits the four predicted regions. The material retains its earlier name, Generated Material, but the connected output socket is Object.*

## Experiment 2: Object Mode versus Edit Mode

Use the plane and material from Experiment 1, with the Object field still empty. Let $S$ be its surface before translation and $P$ a point on $S$ with local coordinates $(x,y,0)^T$. For each of the two translations below, let $S'$ be the resulting surface, $P'$ the translated point corresponding to $P$, and $\mathbf{T}':S'\longrightarrow\mathbb{R}^3$ the Object mapping on $S'$.

### Object Mode

In Object Mode translate the plane along global Z by $a$ units. The world coordinates of $P'$ become $(x,y,a)^T$. The reference coordinate system moves with the plane, so $A$ is the identity matrix and $\mathbf{b}=(0,0,a)^T$.

Prediction:

$$
\mathbf{T}'(P')=(x,y,a)^T-(0,0,a)^T=(x,y,0)^T.
$$

Observation: moving the plane in Object Mode left the colours at corresponding points unchanged.

### Edit Mode

Undo the Object Mode translation so that the plane again has its original object transform and geometry. Enter Edit Mode and select all vertices.

![Default plane in Edit Mode before translation, with the Object output connected to Surface](images/object-experiment-02-edit-before.webp)

*Before translation in Edit Mode. The selection overlay adds an orange tint to the displayed colours.*

Move all vertices by one unit along local Z (for the unrotated plane, G Z 1). The world coordinates of $P'$ become $(x,y,1)^T$. The reference coordinate system does not move: $A$ is the identity matrix and $\mathbf{b}=\mathbf{0}$.

Prediction:

$$
\mathbf{T}'(P')=(x,y,1)^T.
$$

Observation: a blue component appeared throughout the plane.

![Plane translated along Z by one unit in Edit Mode, displaying the blue component](images/object-experiment-02-edit-after.webp)

*After translation in Edit Mode. The plane has moved relative to its unchanged local coordinate system, and the blue component is visible throughout the plane.*

Restore both mesh geometry and object transform before the following experiments.

## Experiment 3: independent reference frame

Start with another fresh default XY plane with identity transform and assign **Generated Material**, with the **Object** output socket of the **Texture Coordinate** node connected to the **Surface** input socket of the **Material Output** node. Leave the Object field empty initially.

In Object Mode add an Empty (Plain Axes) at the world origin, with identity rotation and unit scale. Select the plane and assign the Empty in the **Object** field of the **Texture Coordinate** node. Move the Empty using G Z -1.

Let $P$ be a point of the stationary plane with world coordinates $(x,y,0)^T$, and let $I$ be the $3\times 3$ identity matrix.

Prediction:

$$
A=I,\quad \mathbf{b}=(0,0,-1)^T,\qquad
\mathbf{T}(P)=(x,y,1)^T.
$$

Observation: the stationary plane acquired a blue component. Moving the reference object changed the values of the Object output at points of the unchanged plane.

![Stationary default plane with blue component after moving the reference Empty down one unit](images/object-experiment-03-reference-translation.webp)

*Experiment 3. The Empty is selected in the Object field of the Texture Coordinate node and lies one unit below the plane.*

## Experiment 4: reference scaling

Continue with the plane, material and Empty from Experiment 3.

Select the Empty in Object Mode. Clear its location (Alt+G), returning it to the world origin. The blue component disappears. Then uniformly scale the Empty by 2 from unit scale (S 2).

Let $P$ be a point of the plane with world coordinates $(x,y,0)^T$.

Prediction:

$$
A=2I,\quad \mathbf{b}=\mathbf{0},\qquad
\mathbf{T}(P)=(x/2,y/2,0)^T.
$$

Observation: after scaling, the plane appeared darker and its quadrant boundaries remained stationary. This corroborates inverse scaling qualitatively.

![Default plane displaying Object coordinates after scaling the reference Empty by two](images/object-experiment-04-reference-scaling.webp)

*Experiment 4. With the Empty at the origin and uniformly scaled by two, the four colour regions remain in their original positions. Compared with Experiment 1, the positive red and green components are reduced, as predicted.*

## Experiment 5: reference rotation

Continue with the plane, material and Empty from Experiment 4.

For a refresher on the direction and columns of a change-of-basis matrix, see the independent mathematical exercise [Change of basis](../mathematics/change-of-basis.html) (download and open in a browser).

Select the Empty in Object Mode, clear its scale (Alt+S) and rotate about global Z by 90 degrees (R Z 90), starting from zero rotation.

Let $B_W=(\mathbf{w}_1,\mathbf{w}_2,\mathbf{w}_3)$ be the world basis and $B_R=(\mathbf{r}_1,\mathbf{r}_2,\mathbf{r}_3)$ the basis of the Empty's coordinate system after rotation. The Empty's positive X axis points along the world's positive Y axis, its positive Y axis points along the world's negative X axis, and its positive Z axis is unchanged. Therefore

$$
\mathbf{r}_1=\mathbf{w}_2,\qquad
\mathbf{r}_2=-\mathbf{w}_1,\qquad
\mathbf{r}_3=\mathbf{w}_3.
$$

The matrix $A$ changes vector coordinates from the old basis $B_R$ to the new basis $B_W$. Its columns are the vectors of $B_R$ expressed in $B_W$. Thus

$$
A=
\begin{pmatrix}
0 & -1 & 0 \\
1 & 0 & 0 \\
0 & 0 & 1
\end{pmatrix}.
$$

For the reverse change of basis, express the world basis vectors in the reference basis:

$$
\mathbf{w}_1=-\mathbf{r}_2,\qquad
\mathbf{w}_2=\mathbf{r}_1,\qquad
\mathbf{w}_3=\mathbf{r}_3.
$$

Consequently,

$$
A^{-1}=
\begin{pmatrix}
0 & 1 & 0 \\
-1 & 0 & 0 \\
0 & 0 & 1
\end{pmatrix}.
$$

No memorized rotation-matrix formula is needed. Both matrices follow directly from the definition of a change of basis.

The Empty remains at the world origin, so $\mathbf{b}=\mathbf{0}$. Let $P$ be a point of the unchanged plane with world coordinates $(x,y,0)^T$.

Prediction:

$$
\mathbf{T}(P)=
A^{-1}
\begin{pmatrix}
x\\
y\\
0
\end{pmatrix}
=
\begin{pmatrix}
y\\
-x\\
0
\end{pmatrix}.
$$

Viewed from above with positive X to the right and positive Y upwards:

| World quadrant | Predicted visible colour |
|---|---|
| Upper left | Red and green |
| Upper right | Red |
| Lower left | Green |
| Lower right | Black |

Observation: the colours rotated counterclockwise by 90 degrees while the plane remained stationary. The four regions agreed with the prediction.

![Object coordinates on the stationary plane after the reference Empty is rotated by 90 degrees about Z](images/object-experiment-05-reference-rotation.webp)

*Experiment 5. Rotating the reference Empty changes the coordinates returned by the Object output socket without moving the plane.*

## Conclusion

Translation, scaling and rotation follow from the inverse affine mapping. Our visual experiments corroborate the model but do not constitute precise numerical measurements of socket values. Shader compilation and pointwise debugging are topics for later investigation.

Reference: [Blender Texture Coordinate node](https://docs.blender.org/manual/en/latest/render/shader_nodes/input/texture_coordinate.html).
