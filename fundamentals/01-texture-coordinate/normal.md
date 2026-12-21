# Normal

## Mathematical definition

Consider an oriented smooth surface $S$ of an object. At each point $P$ of $S$, the unit normal vector is perpendicular to the tangent plane at $P$ and has length one. Its direction is chosen according to the orientation of the surface.

Let $\mathbf{n}$ denote the column vector of the components of this unit normal in the object's local coordinate system. The **Normal** output socket of the **Texture Coordinate** node is described, for our smooth-surface model, by the mapping

$$
\mathbf{N}:S\longrightarrow\mathbb{R}^3,
\qquad \mathbf{N}(P)=\mathbf{n}.
$$

For a polygon mesh, distinguish the normal of a flat face from the shading normal used with smooth shading. The ideal smooth surfaces below provide mathematical models for the experiments. We use objects with unit scale throughout.

## Experiment 1: a plane

Create a fresh default XY plane. Create and assign **Normal Material**, containing a **Texture Coordinate** node and a **Material Output** node. Connect the **Normal** output socket of the **Texture Coordinate** node directly to the **Surface** input socket of the **Material Output** node. Leave the Object field empty and From Instancer disabled. Use Material Preview.

The default plane has a normal pointing along the positive local Z axis. For every point $P$ on the front surface,

$$
\mathbf{N}(P)=(0,0,1)^T.
$$

We perform three observations, viewing the front face in each case:

1. Observe the default plane.
2. In Object Mode rotate the plane by 90 degrees about global Y (R Y 90). The local coordinate system rotates with the plane.
3. Undo that rotation. In Edit Mode select all vertices and rotate them by 90 degrees about Y (R Y 90). The plane rotates relative to its unchanged local coordinate system.

For each of these configurations, the table gives the predicted normal at any point of the front surface and the observed colour.

| Configuration | Normal in local coordinates | Predicted colour | Observed colour |
|---|---|---|---|
| Default plane | $(0,0,1)^T$ | Blue | Blue |
| Rotation in Object Mode | $(0,0,1)^T$ | Blue | Blue |
| Rotation in Edit Mode | $(1,0,0)^T$ | Red | Red |

The results corroborate that the Normal output is expressed in the object's local coordinate system.

## Experiment 2: a sphere

Create a fresh default UV Sphere of radius one, centred at its local origin, and assign **Normal Material**. In Object Mode choose **Shade Smooth**. Observe the sphere from different directions.

### Mathematical model

Let $S$ now denote the ideal unit sphere centred at the local origin. For a point $P$ on $S$, let $\mathbf{p}=(p_1,p_2,p_3)^T$ be its local position vector.

The sphere consists of the points whose position vectors satisfy

$$
p_1^2+p_2^2+p_3^2=1.
$$

The radius through $P$ is perpendicular to the tangent plane at $P$. Since its length is one and it points outwards, it is the outward unit normal vector. Thus

$$
\boxed{\mathbf{N}(P)=\mathbf{p}}.
$$

For the ideal sphere the Normal and Object output sockets therefore yield the same vector at each point, when the Object field is empty. A smooth-shaded Blender UV Sphere approximates this ideal surface; we do not claim exact equality for the polygon mesh.

### Octants and colours

The three coordinate planes divide the sphere into eight regions, called **octants**. Each octant comprises the points for which the three coordinates have a particular combination of strictly positive or negative signs. Points on the dividing planes belong to the boundaries between octants.

Let $n_i$ denote the $i$-th component of $\mathbf{N}(P)$, for $i=1,2,3$, corresponding to X, Y and Z. On the ideal sphere, $n_i=p_i$.

The direct connection to the Surface input visualizes these three components as red, green and blue. In this display negative components do not contribute visible positive channel values. The table therefore predicts colour families, not exact screen RGB values.

| Signs of the normal components | Positive components | Expected colour family |
|---|---|---|
| $n_1>0$, $n_2>0$, $n_3>0$ | Red, green, blue | Three-channel mixture |
| $n_1>0$, $n_2>0$, $n_3<0$ | Red, green | Yellow to red/green |
| $n_1>0$, $n_2<0$, $n_3>0$ | Red, blue | Magenta to red/blue |
| $n_1>0$, $n_2<0$, $n_3<0$ | Red | Red |
| $n_1<0$, $n_2>0$, $n_3>0$ | Green, blue | Cyan to green/blue |
| $n_1<0$, $n_2>0$, $n_3<0$ | Green | Green |
| $n_1<0$, $n_2<0$, $n_3>0$ | Blue | Blue |
| $n_1<0$, $n_2<0$, $n_3<0$ | None | Black |

The components vary continuously over the ideal sphere, so the colour varies within each octant. Equal positive components give a neutral mixture; they do not imply that the displayed colour is white.

![Smooth-shaded UV sphere displaying blue, magenta, red and black regions, with Normal connected directly to Surface](images/normal-experiment-02-sphere-view-1.webp)

*First view. The blue region corresponds to a positive third component and negative first and second components; the magenta region to positive first and third components and a negative second component. In the red region only the first component is positive. All three are negative in the black region.*

![Smooth-shaded UV sphere displaying green, cyan, yellow, magenta and a pale central mixture, with the same node connection](images/normal-experiment-02-sphere-view-2.webp)

*Second view. The green, cyan and yellow regions illustrate the combinations of positive components listed in the table. The pale central region is consistent with all three components being positive.*

Observation: the different views show the predicted colour families. This is a qualitative verification of the model, not a numerical measurement of the normal components.

Reference: [Blender Texture Coordinate node](https://docs.blender.org/manual/en/latest/render/shader_nodes/input/texture_coordinate.html).
