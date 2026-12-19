# Generated — beyond default settings

This chapter extends [Generated](generated.md). We study one change at a time: the texture-space box, the object transformation and the mesh geometry.

**Status:** All experiments in Sections 3–6 have been performed in Blender, and the observed results agree with the predictions. Threshold tests demonstrate out-of-range Generated values (Section 3.3) and corroborate the effect of manual texture-space resizing in Edit Mode (Section 5.3). Exact numerical endpoints have not been independently measured, and the discrepancy in the disabled Texture Space fields in Experiment 5.1 remains unexplained.

## 1. Three quantities

Let $P$ be a point on the undeformed mesh surface $S$. Let $\mathbf p$ denote its local position, $\mathbf c$ the centre of the texture-space box, and $\mathbf s$ the vector of its positive half-extents. For each index $i\in\{1,2,3\}$, corresponding to the local X, Y and Z axes respectively, let $p_i$, $c_i$ and $s_i$ denote the $i$-th components of $\mathbf p$, $\mathbf c$ and $\mathbf s$. Thus

$$
\mathbf p=(p_1,p_2,p_3)^T,\qquad
\mathbf c=(c_1,c_2,c_3)^T,\qquad
\mathbf s=(s_1,s_2,s_3)^T.
$$

The component $c_i$ is the coordinate of the texture-space centre along axis $i$, and $s_i$ is half the length of the texture-space box along that axis.

The geometric bounding box $B$ and texture-space box $B_T$ were defined in the preceding chapter. Let $\mathbf T:S\to\mathbb R^3$ denote the mapping supplied by the Generated output socket of the Texture Coordinate node and let $T_i(P)$ be its $i$-th component. The component formula is

$$
T_i(P)=\frac{p_i-c_i}{2s_i}+\frac12,\qquad i=1,2,3.
$$

We distinguish the normalization formula from the rule for choosing the centre and half-extents. The default rule derives them from the mesh's local geometric bounding box. Manual texture-space settings allow them to be chosen independently.

Let $S'$ denote the mesh surface resulting from an operation, and let $\varphi:S\to S'$ denote the transformation that maps each original surface point to its corresponding point on the resulting surface. For every $P\in S$, write

$$
P'=\varphi(P).
$$

Let $\mathbf T':S'\to\mathbb R^3$ denote the Generated mapping on the resulting surface, with components $T'_i$. Let $\mathbf p'$ denote the local coordinates of $P'$, and let $\mathbf c'$ and $\mathbf s'$ denote the centre and half-extents of the resulting texture-space box. Their respective components are $p'_i$, $c'_i$ and $s'_i$.

To compare the two Generated mappings at corresponding points, consider $\mathbf T$ and the composition $\mathbf T'\circ\varphi$, both with domain $S$ and codomain $\mathbb R^3$. Their equality means

$$
\mathbf T'\circ\varphi=\mathbf T
\quad\Longleftrightarrow\quad
\mathbf T'(\varphi(P))=\mathbf T(P)
\quad\text{for all }P\in S.
$$

If an operation leaves every point of the surface unchanged, then $S'=S$ and $\varphi=I_S$, where $I_S:S\to S$ denotes the identity mapping, $I_S(P)=P$.

This chapter considers ordinary meshes with no modifiers, instancing, parenting or animation. All texture-space half-extents are positive and well away from numerical safeguards.

## 2. Common experimental setup

Create a fresh default plane at the world origin, in the XY plane, with Object Mode location and rotation zero and scale one. Duplicate the original plane or undo changes between tests. Avoid overlapping planes in the viewport.

1. In the Shader Editor, create a material named **Generated Material** and assign it to the plane. Delete the Principled BSDF node, add a Texture Coordinate node and retain the Material Output node.
2. Connect the Generated output socket of the Texture Coordinate node to the Surface input socket of the Material Output node.
3. Select Material Preview and Top view (Numpad 7).

![Generated output connected to Surface input](images/generated-nodes.svg)

This two-node setup defines **Generated Material**. Assign this material to each fresh plane. When an experiment temporarily changes the node connections for a component or threshold test, restore the direct Generated-to-Surface connection before starting the next experiment unless instructed otherwise.

When an experiment calls for isolating a single component, connect the Generated output socket of Texture Coordinate to the Vector input socket of a Separate XYZ node, then connect the specified X, Y or Z output socket of Separate XYZ to the Surface input socket of Material Output.

![Separate XYZ node setup with Z selected](images/separate-xyz-nodes.svg)

The default plane has local coordinates $p_1,p_2\in[-1,1]$ and $p_3=0$. Its default texture-space centre is zero and its half-extents are $(1,1,1)^T$. Its initial colour field corresponds to

$$
\mathbf T(P)=((p_1+1)/2,(p_2+1)/2,1/2)^T.
$$

The node diagrams are schematic; the actual baseline viewport result is documented in the preceding chapter. All following colour predictions are qualitative because of colour management.

## 3. Manual texture space

Open Object Data Properties → Texture Space. The **Auto Texture Space** checkbox controls whether Blender calculates the centre and half-extents from the geometry.

Disable this checkbox. The **Location** fields specify the centre, and the **Size** fields specify the half-extents. These settings are expressed in the mesh's local coordinates. Enable Texture Space in the object's Viewport Display settings if you want to inspect the box around the mesh.

For each of the following experiments, change only the indicated texture-space parameters. Leave the mesh and the object transformation unchanged. Therefore $S'=S$ and $\varphi=I_S$. In this case $P'=P$, so the comparison is directly between $\mathbf T'(P)$ and $\mathbf T(P)$.

### 3.1 Moving the texture-space box

Let the box's centre change from $\mathbf c$ to $\mathbf c+\mathbf a$, where $\mathbf a$ is a translation in local coordinates. Its half-extents remain fixed. Then

$$
T'_i(P)=\frac{p_i-c_i-a_i}{2s_i}+\frac12
=T_i(P)-\frac{a_i}{2s_i}.
$$

Experiment: with Auto Texture Space disabled, begin with Location $(0,0,0)^T$ and Size $(1,1,1)^T$. Then change only Location Z to -0.5.

For every point $P$ on the stationary XY plane, $p_3=0$. Its other two coordinates are not needed to calculate $T'_3(P)$. The box now extends along Z from -1.5 to 0.5, so the plane lies three quarters of the way from its lower to its upper Z boundary:

$$
T'_3(P)=\frac{0-(-0.5)}{2}+\frac12=\frac34.
$$

**Prediction:** the blue component increases everywhere. Isolate Z with Separate XYZ: the plane remains uniformly gray, with an increased linear scalar value (from 0.5 to 0.75).

**Observation:** the following four Material Preview captures show the node connections and texture-space settings before and after the translation. Auto Texture Space is disabled throughout, and all three Size fields remain 1.

![Generated vector before translation](images/generated-3-1-rgb-before.webp)

*Location Z = 0. The complete Generated vector is displayed; the predicted third component is 0.5.*

![Generated vector after translation](images/generated-3-1-rgb-after.webp)

*Location Z = -0.5. The complete Generated vector is displayed; the predicted third component is 0.75.*

![Isolated Z component before translation](images/generated-3-1-z-before.webp)

*Location Z = 0. The Z output socket of Separate XYZ is connected to the Surface input socket of Material Output. The plane is uniformly gray.*

![Isolated Z component after translation](images/generated-3-1-z-after.webp)

*Location Z = -0.5. The plane remains uniformly gray but becomes lighter.*

The observations corroborate the predicted increase of the third component across the stationary plane. The screenshots do not independently establish the numerical values 0.5 and 0.75, because the displayed brightness is affected by colour management. The Blender version and object transformation values are not visible in these captures.

### 3.2 Changing the size of the box

Restore Location to $(0,0,0)^T$ and Size to $(1,1,1)^T$, with Auto Texture Space disabled. Then change only Size X to 2.

The texture-space interval along local X is now $[-2,2]$, while the mesh still spans $[-1,1]$. Consequently,

$$
T'_1(P)=\frac{p_1}{4}+\frac12.
$$

The predicted values of the first component are:

| Local coordinate $p_1$ | Before ($s_1=1$) | After ($s_1=2$) |
|---:|---:|---:|
| -1 | 0 | 0.25 |
| 0 | 0.5 | 0.5 |
| 1 | 1 | 0.75 |

The range of the first component shrinks from $[0,1]$ to $[0.25,0.75]$. The second and third components are unchanged.

**Prediction:** when X is isolated using Separate XYZ, the horizontal gradient has a smaller range. The mesh remains stationary.

**Observation:** the following Material Preview captures show the stationary mesh with Location zero and Auto Texture Space disabled throughout. Only Size X changes.

![Generated vector before resizing](images/generated-3-2-rgb-before.webp)

*Size X = 1. The complete Generated vector is displayed.*

![Generated vector after resizing](images/generated-3-2-rgb-after.webp)

*Size X = 2. The colour variation along local X is reduced.*

![Isolated X component before resizing](images/generated-3-2-x-before.webp)

*Size X = 1. The X output socket of Separate XYZ is connected to the Surface input socket of Material Output. The gradient extends from a dark edge to a light edge.*

![Isolated X component after resizing](images/generated-3-2-x-after.webp)

*Size X = 2. The grayscale gradient has visibly reduced contrast, consistent with the predicted narrower range.*

The captures corroborate the prediction qualitatively. The exact numerical endpoints are not measured by this comparison; displayed grayscale values depend on colour management. The Blender version and object transformation values are not visible in these captures.

### 3.3 When the mesh extends outside the texture-space box

With Auto Texture Space disabled, begin with Location zero and Size $(1,1,1)^T$. Change only Size X to 0.5. The box now spans only $[-0.5,0.5]$ along local X.

$$
T'_1(P)=p_1+\frac12.
$$

The left and right edges are predicted to return -0.5 and 1.5, respectively. Thus the mathematical normalization is not itself a clamping operation. This prediction is to be tested rather than inferred from the final RGB display.

**Observation:** the following Material Preview captures show the mesh with Location zero and Auto Texture Space disabled throughout.

![Generated vector before resizing](images/generated-3-3-rgb-before.webp)

*Size X = 1. The complete Generated vector is displayed.*

![Generated vector after resizing](images/generated-3-3-rgb-after.webp)

*Size X = 0.5. The colour variation along local X is more pronounced.*

![Isolated X component before resizing](images/generated-3-3-x-before.webp)

*Size X = 1. The X output socket of Separate XYZ is connected to the Surface input socket of Material Output.*

![Isolated X component after resizing](images/generated-3-3-x-after.webp)

*Size X = 0.5. A black strip occupies approximately one quarter of the plane along local X.*

The black strip is consistent with the region $p_1<-0.5$, where the formula predicts negative first-component values. However, the grayscale display cannot distinguish negative values from zero, nor establish whether the first component exceeds 1. The images therefore do not establish whether the Generated output is clamped. The Blender version and object transformation values are not visible in these captures.

**Threshold tests:** To distinguish the two possibilities, connect the X output socket of Separate XYZ to the Value input socket of a Math node set to Greater Than. Set its Threshold input to 1, and connect the Math node's Value output socket to the Surface input socket of Material Output. The predicted white region is the strip with $p_1>0.5$, occupying one quarter of the plane. If the node clamps its output to at most 1, the entire plane would instead be black.

Repeat with the Math node set to Less Than and its Threshold input set to 0. The predicted white region is now the strip with $p_1<-0.5$, also occupying one quarter of the plane. If the first component is clamped to at least 0, the entire plane would be black. These tests distinguish out-of-range socket values from clamping in the display, independently of exact displayed brightness.

**Threshold test observations:**

![Greater Than 1 test showing white strip on the positive X side](images/generated-3-3-x-greater-than-one.webp)

*Greater Than, Threshold = 1. The positive-X quarter of the plane is light, and the rest is black. Thus the first component exceeds 1 in the observed strip.*

![Less Than 0 test showing white strip on the negative X side](images/generated-3-3-x-less-than-zero.webp)

*Less Than, Threshold = 0. The negative-X quarter of the plane is light, and the rest is black. Thus the first component is negative in the observed strip.*

**Conclusion:** both tests agree with the predicted regions and rule out clamping the first Generated component to the interval $[0,1]$ in this setup. The comparisons take place inside the shader graph before conversion to a displayed colour. The observed strip boundaries corroborate the affine formula, but these tests do not independently establish its exact endpoint values of -0.5 and 1.5.

## 4. Object Mode transformations

Start with a fresh default plane with **Generated Material** assigned and Auto Texture Space enabled.

Let $W$ denote the world coordinate system and $O$ the local object coordinate system. For a point $P$ on the mesh, let $\mathbf p$ denote its coordinates in $O$ and let ${}^W\mathbf p$ denote its coordinates in $W$. Let $A$ be the linear part of the object transformation (rotation and scale for the examples below), and $\mathbf b$ its world-space translation. The object transformation relates the two coordinate vectors:

$$
{}^W\mathbf p=A\mathbf p+\mathbf b.
$$

The Generated formula depends on the local position, not on the world position.

For an Object Mode transformation $\varphi:S\to S'$, the corresponding points $P$ and $P'=\varphi(P)$ have the same local coordinates, $\mathbf p'=\mathbf p$. The local texture-space parameters also remain unchanged, $\mathbf c'=\mathbf c$ and $\mathbf s'=\mathbf s$. Substituting these into the Generated formula yields

$$
\mathbf T'(\varphi(P))=\mathbf T(P)
$$

for every $P\in S$. Hence

$$
\mathbf T'\circ\varphi=\mathbf T.
$$

### 4.1 Scaling

In Object Mode, press S, X, 2, Enter. The transformation doubles world-space X coordinates, but the mesh's local X interval remains $[-1,1]$. Its texture-space half-extents remain $(1,1,1)^T$.

**Prediction:** the plane becomes twice as wide; the same colour distribution stretches along with it. The left edge still has $T_1=0$ and the right edge $T_1=1$.

**Observation:** the visual result agreed with the prediction.

### 4.2 Translation and rotation

On separate fresh default planes, each with **Generated Material** assigned and Auto Texture Space enabled, try G, Z, 1, Enter and R, Z, 90, Enter in Object Mode, respectively.

**Prediction:** the whole colour field moves or rotates along with the mesh. The numerical Generated coordinates at corresponding mesh points do not change.

**Observation:** both the translation and rotation experiments agreed visually with the prediction.

## 5. Changes to the mesh in Edit Mode

Start each experiment with a fresh default plane with **Generated Material** assigned and Auto Texture Space enabled, unless specified otherwise. In Edit Mode, select all vertices (A). Use the median-point pivot and global axes; the plane's object transformation is the identity.

The initial plane consists of points with local coordinates $p_1,p_2\in[-1,1]$ and $p_3=0$. Its geometric bounding box $B$ and texture-space box $B_T$ are

$$
B=[-1,1]\times[-1,1]\times\{0\},
$$

$$
B_T=[-1,1]^3.
$$

The texture-space centre is $\mathbf c=(0,0,0)^T$ and its half-extents are $\mathbf s=(1,1,1)^T$. As in Section 1, $p_i$, $c_i$ and $s_i$ are the respective components of these three vectors. Denote the two boxes after the operation by $B'$ and $B'_T$.

### 5.1 Scaling the mesh along X

Press S, X, 2, Enter in Edit Mode. Remain in Edit Mode for the observation.

For the scaling transformation $\varphi:S\to S'$, each corresponding point $P'=\varphi(P)$ has local coordinates

$$
\mathbf p'=(2p_1,p_2,p_3)^T.
$$

The object's coordinate system and Object Mode scale are unchanged. The resulting geometric bounding box is

$$
B'=[-2,2]\times[-1,1]\times\{0\}.
$$

With automatic texture space enabled, we predict that the effective texture-space box used for Generated coordinates is

$$
B'_T=[-2,2]\times[-1,1]\times[-1,1].
$$

Its centre is $\mathbf c'=(0,0,0)^T$ and its half-extents are $\mathbf s'=(2,1,1)^T$. In particular, $p'_1=2p_1$, $c'_1=0$ and $s'_1=2$. Substituting these into the Generated formula gives

$$
T'_1(P')=\frac{2p_1}{2\cdot2}+\frac12
=\frac{p_1}{2}+\frac12=T_1(P).
$$

The second and third components are unchanged as well. Hence $\mathbf T'\circ\varphi=\mathbf T$.

**Prediction:** the same visible result as Experiment 4.1, but for a different mathematical reason. The local X interval of the mesh and of the texture-space box both double. The difference concerns the local vertex coordinates and object transformation, not merely the rendered appearance.

**Observation:** both captures were taken in Edit Mode (the selected vertices are visible), with Auto Texture Space enabled and the Generated output socket of Texture Coordinate connected to the Surface input socket of Material Output.

![Default plane in Edit Mode before scaling](images/generated-5-1-edit-before.webp)

*Before scaling. The disabled Texture Space fields show Location (0,0,0) and Size (1,1,1).* 

![Plane in Edit Mode after scaling along X](images/generated-5-1-edit-after.webp)

*After scaling. The plane is wider and its colour distribution stretches with it. The disabled Texture Space fields still show Location (0,0,0) and Size (1,1,1).*

The observed colour field is consistent with the predicted effective box, but the displayed Size X did not change from 1 to 2 in Edit Mode. Thus these disabled fields cannot be taken as direct measurements of the effective texture-space parameters during this experiment. The reason for the discrepancy between the displayed fields and the predicted effective parameters has not yet been established. The exact numerical values of the Generated coordinates have not been independently measured.

### 5.2 Translating the mesh along Z

Start with a fresh default plane with **Generated Material** assigned and Auto Texture Space enabled, without the scaling or any other changes from Experiment 5.1. In Edit Mode, select all vertices (A), press G, Z, 1, Enter and remain in Edit Mode. For the translation $\varphi:S\to S'$, each corresponding point $P'=\varphi(P)$ has local coordinates

$$
\mathbf p'=(p_1,p_2,p_3+1)^T.
$$

Since $p_3=0$ on the initial plane, $p'_3=1$ everywhere on the resulting plane. The geometric bounding box and the automatically calculated texture-space box become

$$
B'=[-1,1]\times[-1,1]\times\{1\},
$$

$$
B'_T=[-1,1]\times[-1,1]\times[0,2].
$$

The resulting texture-space centre is $\mathbf c'=(0,0,1)^T$ and its half-extents are $\mathbf s'=(1,1,1)^T$. The Z half-extent remains 1 by the zero-thickness rule introduced in the preceding chapter. Thus $p'_3=1$, $c'_3=1$ and $s'_3=1$:

$$
T'_3(P')=\frac{1-1}{2}+\frac12=\frac12.
$$

The first and second components remain unchanged as well, so $\mathbf T'\circ\varphi=\mathbf T$.

**Observation:** the predicted result was confirmed visually: the blue component stays unchanged. This contrasts with the Object output socket, studied separately.

### 5.3 Repeating the Edit Mode scaling with a fixed box

Start with another fresh default plane with **Generated Material** assigned. Disable Auto Texture Space and set Location to zero and Size to $(1,1,1)^T$. Scale the mesh in Edit Mode along X by a factor of 2.

As in Experiment 5.1, the scaling transformation $\varphi:S\to S'$ gives $p'_1=2p_1$ for $P'=\varphi(P)$ and the resulting geometric bounding box is

$$
B'=[-2,2]\times[-1,1]\times\{0\}.
$$

However, the manually specified texture-space box remains

$$
B'_T=B_T=[-1,1]^3.
$$

Its centre and half-extents remain $\mathbf c'=(0,0,0)^T$ and $\mathbf s'=(1,1,1)^T$. Thus $c'_1=0$ and $s'_1=1$:

$$
T'_1(P')=\frac{2p_1}{2}+\frac12=p_1+\frac12.
$$

**Prediction:** the first Generated component changes at corresponding points $P$ and $P'$ whenever $p_1\ne 0$, since

$$
T'_1(P')-T_1(P)=\frac{p_1}{2}.
$$

The second and third components remain unchanged, but $\mathbf T'\circ\varphi\ne\mathbf T$. The mesh's local X interval doubles while the texture-space box remains fixed. At $p_1=-1$ and $p_1=1$, the predicted values are -0.5 and 1.5; the threshold test in Section 3.3 can help verify this.

**Observation:** the following captures were taken in Edit Mode with Generated Material assigned and Auto Texture Space disabled.

![Plane before Edit Mode scaling, Size X 1](images/generated-5-3-edit-before.webp)

*Before scaling, Size X = 1.*

![Scaled plane in Edit Mode, Size X 1](images/generated-5-3-edit-after-size-one.webp)

*After scaling along X by 2, Size X = 1.*

![Scaled plane in Edit Mode, Size X 2](images/generated-5-3-edit-after-size-two.webp)

*Without changing the mesh again, manually set Size X to 2.*

In both of the last two screenshots, the geometric bounding box of the scaled plane is

$$
B'=[-2,2]\times[-1,1]\times\{0\}.
$$

With Auto Texture Space disabled, the two texture-space boxes are:

**Size X = 1 (second screenshot):**

$$
B'_T=[-1,1]\times[-1,1]\times[-1,1].
$$

The plane extends beyond the texture-space box along X. The predicted range of the first Generated component is $[-0.5,1.5]$.

**Size X = 2 (third screenshot):**

$$
B'_T=[-2,2]\times[-1,1]\times[-1,1].
$$

The plane fits exactly across the texture-space box along X. The predicted range of the first Generated component is $[0,1]$.

A visible difference in the extent of the blue region is observed. The combined colour visualization does not establish the numerical ranges.

**Additional tests in Edit Mode:** with Auto Texture Space disabled and Location zero, connect the Generated output socket of Texture Coordinate to the Vector input socket of Separate XYZ. First connect the X output socket of Separate XYZ directly to the Surface input socket of Material Output. Then connect X to the Value input socket of a Greater Than Math node with Threshold = 1 and connect its Value output socket to the Surface input socket of Material Output. Repeat both connections for Size X = 1 and Size X = 2, without changing the scaled mesh.

![Isolated X component with Size X 1](images/generated-5-3-x-size-one.webp)

*Size X = 1. The first Generated component is displayed directly.*

![Greater Than 1 with Size X 1](images/generated-5-3-greater-than-one-size-one.webp)

*Size X = 1. The Greater Than comparison is true on the positive-X quarter of the plane.*

![Isolated X component with Size X 2](images/generated-5-3-x-size-two.webp)

*Size X = 2. The first Generated component is displayed directly.*

![Greater Than 1 with Size X 2](images/generated-5-3-greater-than-one-size-two.webp)

*Size X = 2. No light strip appears: the comparison is false across the displayed plane.*

The orange Edit Mode selection overlay tints the dark and light regions. With Size X = 1, the formula predicts $T'_1(P')>1$ when $p'_1>1$. With Size X = 2, it predicts no such region. Both observations agree with these predictions and establish that the manually specified Size X affects Generated coordinates in Edit Mode. The exact numerical endpoints and the Less Than 0 tests have not been independently verified here. No Object Mode comparison was performed in this series.

## 6. Applying object scale

Start with a fresh default plane with **Generated Material** assigned and Auto Texture Space enabled. Scale it in Object Mode along X by 2 as in Section 4.1. In Object Mode, use Object → Apply → Scale (Ctrl+A → Scale).

Applying scale transfers the scaling into the mesh coordinates while resetting the object scale to one. Applying the scale does not move any point of the already scaled surface: $S'=S$ and $\varphi=I_S$. The local coordinate representation of each point nevertheless changes. For our simple plane, the predicted result is $p'_1=2p_1$, $c'_1=0$ and $s'_1=2$.

$$
T'_1(P')=\frac{2p_1}{4}+\frac12=T_1(P).
$$

The second and third components remain unchanged as well, so $\mathbf T'\circ\varphi=\mathbf T$ (here $\varphi$ is the identity). 

**Prediction:** the colour distribution remains unchanged. Inspect the object scale and the texture-space Size before and after applying the scale.

**Observation:** the visual result agreed with the prediction. This result is limited to this automatic-texture-space example; applying transformations with manual texture-space settings is not addressed here.

## 7. Summary of predicted results

Each row refers to a separate experiment starting with the baseline plane, except Apply Scale, which follows Object Mode scaling.

| Operation | Local position changes? | Local texture-space box changes? | Generated values at corresponding points change? |
|---|---|---|---|
| Move or resize texture space manually | No | Yes | Yes |
| Unapplied Object Mode scale, translation or rotation | No | No | No |
| Edit Mode X scale, automatic box | Yes | Yes | No |
| Edit Mode Z translation, automatic box | Yes | Yes | No |
| Edit Mode X scale, fixed manual box | Yes | No | Yes |
| Apply positive X scale, automatic box | Yes | Yes | No |

The table summarizes the predictions for the specified experiments, all of which are corroborated by the observations described above. It is not a universal rule for arbitrary mesh edits. In particular, changing the shape or orientation of a mesh in its local frame can change its bounding box in a more complicated way.

## 8. Experimental record

For each experiment, record the Blender version, the object transformation values, texture-space Location and Size, the node setup, a viewport capture where useful, and whether the predicted Generated values are corroborated by the observation. Use threshold tests where colours alone do not distinguish numerical values.

## References

- [Blender Manual — UVs and Texture Space](https://docs.blender.org/manual/en/latest/modeling/meshes/uv/uv_texture_spaces.html)
- [Blender Manual — Texture Coordinate node](https://docs.blender.org/manual/en/latest/render/shader_nodes/input/texture_coordinate.html)
- [Blender Manual — Apply](https://docs.blender.org/manual/en/latest/scene_layout/object/editing/apply.html)
