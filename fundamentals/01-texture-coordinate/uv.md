# UV

## Mathematical definition

For the single planar face $S$ studied in this chapter, let $u(P)$ and $v(P)$ denote the two UV coordinates of a point $P$ of $S$. They are obtained from the UV coordinates assigned to the face's corners and their interpolation across the face. The **UV** output socket of the **Texture Coordinate** node uses the active render UV map of the mesh.

It supplies a three-component vector, with third component zero. We define the mapping

$$
\mathbf{T}:S\longrightarrow\mathbb{R}^3,
\qquad \mathbf{T}(P)=(u(P),v(P),0)^T.
$$

Unlike the Generated and Object outputs, UV coordinates can be edited directly in the UV Editor, independently of the geometry.

## Experiment 1: the default plane

Create a fresh default XY plane with identity object transform and create and assign **UV Material**. Connect the **UV** output socket of the **Texture Coordinate** node to the **Surface** input socket of the **Material Output** node. Leave From Instancer disabled. Use Material Preview.

![Default plane displaying a red-green UV gradient and the UV Material node connection](images/uv-experiment-01-default-plane.webp)

The default plane has local coordinates

$$
S=[-1,1]\times[-1,1]\times\{0\}.
$$

Enter Edit Mode, select all mesh vertices and switch to the **UV Editing** workspace. With the mouse over the UV Editor, select all UV vertices (A). The UV map of the plane occupies the unit square

$$
[0,1]\times[0,1].
$$

In the 3D Viewport on the right, switch to Material Preview and choose Top Orthographic view (Numpad 7).

![Default unit-square UV map alongside the plane in Top Orthographic view](images/uv-experiment-01-top-view.webp)

*The unit square in the UV Editor (left) and the mesh in the 3D Viewport (right). The orange Edit Mode selection overlay affects the displayed colours.*

With positive local X to the right and positive local Y upwards, the corner correspondence is:

| Local position of plane corner | UV coordinates | Predicted colour without selection overlay |
|---|---|---|
| $(-1,-1,0)^T$ | $(0,0)$ | Black |
| $(1,-1,0)^T$ | $(1,0)$ | Red |
| $(-1,1,0)^T$ | $(0,1)$ | Green |
| $(1,1,0)^T$ | $(1,1)$ | Red and green |

Let $P$ be an arbitrary point of the plane with local coordinates $(x,y,0)^T$. The affine mapping that takes the given corner positions to their UV coordinates, interpolated across the face, is

$$
u(P)=\frac{x+1}{2},
\qquad v(P)=\frac{y+1}{2}.
$$

Therefore the UV output for the default plane is

$$
\boxed{
\mathbf{T}(P)=
\begin{pmatrix}
(x+1)/2 \\
(y+1)/2 \\
0
\end{pmatrix}.
}
$$

Observation: the red component increases along local X, the green component increases along local Y, and there is no blue component. These qualitative observations agree with the predicted mapping.

## Experiment 2: scaling the UV map

Continue with the default plane and **UV Material** from Experiment 1. In the UV Editor, select all four UV vertices and set the pivot point to **Median Point**. With the mouse over the UV Editor, scale horizontally by one half (S X 0.5 Enter).

The mesh remains the same surface $S$. Let $\mathbf{T}':S\longrightarrow\mathbb{R}^3$ denote the UV output mapping after scaling. For a point $P$ on the plane, write $u=u(P)$ and $v=v(P)$ for its original UV coordinates and $u'$ and $v'$ for its new UV coordinates.

The centre of the original UV square is $(1/2,1/2)$. Scaling only the horizontal coordinate by one half about that centre gives

$$
u'=\frac12\left(u-\frac12\right)+\frac12
=\frac{u}{2}+\frac14,
\qquad v'=v.
$$

Substituting the default plane's UV coordinates gives

$$
\boxed{
\mathbf{T}'(P)=
\begin{pmatrix}
(x+2)/4 \\
(y+1)/2 \\
0
\end{pmatrix}.
}
$$

The resulting UV map occupies the rectangle

$$
\left[\frac14,\frac34\right]\times[0,1].
$$

Prediction: the range of the first component narrows from $[0,1]$ to $[1/4,3/4]$, and the second component is unchanged. The plane itself does not move.

![Scaled UV rectangle centred inside the unit square, alongside the unchanged plane displaying the modified red-green gradient](images/uv-experiment-02-scaling.webp)

Observation: the UV rectangle is half as wide as the original square and the gradient on the stationary plane changes. This corroborates the predicted mapping qualitatively, not as a numerical measurement of RGB values.

## References

- [Texture Coordinate node](https://docs.blender.org/manual/en/latest/render/shader_nodes/input/texture_coordinate.html)
- [UVs and Texture Space](https://docs.blender.org/manual/en/latest/modeling/meshes/uv/uv_texture_spaces.html)
