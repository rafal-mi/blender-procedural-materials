# Generated

## 1. Mesh and local coordinates

We begin with a nonempty polygonal mesh, without modifiers, deformation or animation. Its vertices have positions expressed in the object's local Cartesian coordinate system, whose origin is the object origin. Its faces define a piecewise planar surface $S$.

Let $P$ be any point of that surface and let $\mathbf p=(x,y,z)^T$ be its local position. In this chapter the mesh is undeformed, so this is also its original position. For a deformed mesh, Generated coordinates refer instead to the corresponding original geometry; how that correspondence is carried through rendering remains a separate question.

## 2. Geometric bounding box

Let the mesh have $N$ vertices with local positions $\mathbf v_k$, $k=1,\ldots,N$. Define the minimum and maximum coordinates along each local axis:

$$
l_i=\min_k v_{k,i},\qquad h_i=\max_k v_{k,i},\qquad i=1,2,3.
$$

The axis-aligned geometric bounding box is the smallest closed box aligned with the local axes that contains the mesh:

$$
B=[l_1,h_1]\times[l_2,h_2]\times[l_3,h_3].
$$

Its centre $\mathbf c_B$, full extents $\mathbf d_B$ (the lengths along X, Y and Z) and half-extents $\mathbf s_B$ are

$$
\mathbf c_B=(\mathbf h+\mathbf l)/2,\qquad
\mathbf d_B=\mathbf h-\mathbf l,\qquad
\mathbf s_B=\mathbf d_B/2.
$$

The box may be degenerate: for a planar XY mesh its Z extent is zero.

## 3. Texture-space box

Blender defines a separate, axis-aligned three-dimensional box for generating texture coordinates. Denote it by $B_T$. Its centre is $\mathbf c$ and its positive half-extents are $\mathbf s=(s_x,s_y,s_z)^T$. Thus

$$
B_T=[c_x-s_x,c_x+s_x]\times[c_y-s_y,c_y+s_y]\times[c_z-s_z,c_z+s_z].
$$

Its full dimensions are $2s_x,2s_y,2s_z$. Blender calls the centre Location and the half-extents Size in its Texture Space settings.

With Auto Texture Space enabled, Blender derives these parameters from the geometric bounding box. For our ordinary examples, $\mathbf c=\mathbf c_B$, and each nonzero geometric half-extent of ordinary size is preserved. A zero half-extent is replaced by 1 Blender unit. This prevents division by zero. More precisely, the cited implementation replaces a positive half-extent smaller than $10^{-5}$ with $10^{-5}$. These safeguards are outside our present examples. With automatic calculation disabled, the box can be specified independently of the geometry.

See the [manual on texture space](https://docs.blender.org/manual/en/5.2/modeling/meshes/uv/uv_texture_spaces.html) and the implementation function [BKE_mesh_texspace_calc in mesh.cc](https://projects.blender.org/blender/blender/src/branch/main/source/blender/blenkernel/intern/mesh.cc). The zero-extent rule is an implementation detail, not a theorem of geometry.

## 4. Examples of the two boxes

![Plane, sphere and cylinder inside their texture-space boxes](images/texture-space-examples.svg)

*Figure 1. Schematic illustration of the mesh (blue) and texture-space box (wireframe). For the plane the geometric bounding box is the blue square itself; for the sphere and cylinder the two boxes coincide. The drawings are not viewport captures.*

All examples assume Auto Texture Space, centred meshes, no deformation, and local dimensions (not Object Mode scale).

### 4.1 Default XY plane

The four vertices are $(-1,-1,0)^T$, $(1,-1,0)^T$, $(1,1,0)^T$, $(-1,1,0)^T$. Therefore

$$
B=[-1,1]\times[-1,1]\times\{0\}.
$$

The geometric centre is $(0,0,0)^T$, full extents $(2,2,0)^T$, and half-extents $(1,1,0)^T$.

The automatic texture-space centre and half-extents are

$$
\mathbf c=(0,0,0)^T,\qquad \mathbf s=(1,1,1)^T.
$$

Hence the texture-space box is the cube

$$
B_T=[-1,1]^3.
$$

The mesh is a square lying in the central XY cross-section of this cube, not its bottom face. Its Z coordinate is 0 everywhere, exactly halfway between the texture-space lower and upper Z boundaries (-1 and +1).

### 4.2 Unit UV sphere

Choose a radius-1 UV sphere centred at the origin with vertices at all six axial extrema (for example 32 segments and 16 rings). Its polygonal surface approximates the mathematical sphere; it is not the exact smooth sphere. The vertices attain -1 and +1 along each axis (up to floating-point rounding).

$$
B=[-1,1]^3,\qquad B_T=[-1,1]^3.
$$

Both centres are zero, both full extents are $(2,2,2)^T$, and both half-extents are $(1,1,1)^T$. Unlike the plane, the sphere has nonzero geometric extent along all three axes. The boxes coincide, even though the mesh is not a cube.

### 4.3 Cylinder with radius 1 and depth 4

Blender's default cylinder has radius 1 and depth 2, so its local Z interval is $[-1,1]$ (see [primitive_cylinder_add in the Blender Python API](https://docs.blender.org/api/dev/bpy.ops.mesh.html)). We deliberately choose a non-default depth of 4, while retaining radius 1, to demonstrate that the texture-space box need not be a cube and that normalization can use different scale factors along different axes.

In Object Mode, place the 3D Cursor at the world origin (Shift+S → Cursor to World Origin). Add a cylinder (Add → Mesh → Cylinder), then immediately open Adjust Last Operation (F9). Set Vertices to 32, Radius to 1, Depth to 4, Align to World, Location to (0,0,0) and Rotation to (0,0,0). Leave the object scale at (1,1,1). The depth must be a mesh dimension, not an Object Mode scaling operation.

For a cylinder of depth $d$ centred at the origin and aligned with local Z, its two rims lie at $z=-d/2$ and $z=d/2$. With $d=4$, our two rims therefore lie at $z=-2$ and $z=2$. The polygonal rims attain the axial X and Y extrema of -1 and +1 (up to rounding).

$$
B=[-1,1]\times[-1,1]\times[-2,2],\qquad B_T=B.
$$

Both centres are zero, both full extents are $(2,2,4)^T$, and both half-extents are $(1,1,2)^T$.

| Mesh | Geometric half-extents | Texture-space half-extents |
|---|---|---|
| Plane | (1,1,0) | (1,1,1) |
| Unit UV sphere | (1,1,1) | (1,1,1) |
| Cylinder, depth 4 | (1,1,2) | (1,1,2) |

The sphere and cylinder are theoretical predictions for subsequent Blender experiments, not observations already made.

## 5. Mathematical definition of Generated

The **Generated output socket** of the **Texture Coordinate node** supplies a three-component vector. For the undeformed mesh considered here, this defines a function from the surface $S$ into three-dimensional coordinate space:

$$
\mathbf T:S\longrightarrow\mathbb R^3,\qquad
\mathbf T(P)=(T_1(P),T_2(P),T_3(P))^T.
$$

Throughout this section, we use numerical indices for the components of all three vectors:

$$
\mathbf p=(p_1,p_2,p_3)^T,\qquad
\mathbf c=(c_1,c_2,c_3)^T,\qquad
\mathbf s=(s_1,s_2,s_3)^T.
$$

Indices 1, 2 and 3 correspond to the local X, Y and Z axes, respectively. The lower corner of the texture-space box has local position $\mathbf c-\mathbf s$. Subtract that corner's coordinates from $\mathbf p$, then divide each component by its corresponding full extent $2s_i$:

$$
T_i(P)=\frac{p_i-c_i+s_i}{2s_i}
=\frac{p_i-c_i}{2s_i}+\frac12,\quad i=1,2,3.
$$

Explicitly,

$$
T_1(P)=\frac{p_1-c_1}{2s_1}+\frac12,\quad
T_2(P)=\frac{p_2-c_2}{2s_2}+\frac12,\quad
T_3(P)=\frac{p_3-c_3}{2s_3}+\frac12.
$$

Define the diagonal scaling matrix

$$
D=\begin{pmatrix}
1/(2s_1)&0&0\\
0&1/(2s_2)&0\\
0&0&1/(2s_3)
\end{pmatrix}.
$$

Then

$$
\mathbf T(P)=D(\mathbf p-\mathbf c)+\tfrac12(1,1,1)^T.
$$

This is an affine transformation. The manual describes Generated coordinates as originating from undeformed mesh positions and texture space; these equations are our mathematical formulation of that normalization.

## 6. Experiment 1: default XY plane

For the default plane, $x,y\in[-1,1]$ and $z=0$. With a centred default texture space and nonzero Z half-extent, the prediction is

$$
\mathbf T(P)=((x+1)/2,(y+1)/2,1/2)^T.
$$

**Procedure**

1. In Object Mode, create a default plane (Add → Mesh → Plane). Leave its geometry and object transformations unchanged.
2. Open the Shader Editor, create a material, and delete the Principled BSDF node. Retain the Material Output node.
3. Add a Texture Coordinate node.
4. Connect the **Generated output socket** of the **Texture Coordinate node** to the **Surface input socket** of the **Material Output node**.
5. In the 3D Viewport select Material Preview and Top view (Numpad 7).

![Texture Coordinate Generated output connected to Material Output Surface input](images/generated-nodes.svg)

*Figure 2. Schematic node configuration.*

The purple vector output supplies $(T_1,T_2,T_3)$. Blender's implicit conversion to the green shader input treats the vector components as RGB values and uses an emission shader. The displayed colours are affected by colour management; they are not direct numerical readings. See [socket type conversions](https://docs.blender.org/manual/en/latest/interface/controls/nodes/parts.html).

**Prediction.** In top view, the expected lower-left, lower-right, upper-left and upper-right vectors are respectively $(0,0,0.5)$, $(1,0,0.5)$, $(0,1,0.5)$ and $(1,1,0.5)$.

**Observation.** Blue, pink/magenta, turquoise and pale beige respectively.

![Observed Generated coordinate colours on the default XY plane](images/generated-plane-viewport.png)

*Figure 3. Actual Material Preview result from the original experiment, cropped and reduced in resolution.* The constant blue contribution explains the absence of pure green. These are display colours, not numerical readings.

## 7. Experiment 2: Separate XYZ

Add a **Separate XYZ node** in the Shader Editor. Connect the Generated output socket of the Texture Coordinate node to the Vector input socket of the Separate XYZ node. Connect the X output socket of Separate XYZ to the Surface input socket of Material Output. Repeat for Y and Z individually, replacing the previous link.

![Separate XYZ node configuration with Z connected to Surface](images/separate-xyz-nodes.svg)

*Figure 4. Schematic node configuration for isolating Z.* The node implements the projections $\pi_i(\mathbf v)=v_i$.

| Output | Prediction | Observation |
|---|---|---|
| X | Horizontal grayscale gradient | Confirmed visually |
| Y | Vertical grayscale gradient | Confirmed visually |
| Z | Uniform nonzero gray | Confirmed visually |

![Predicted grayscale distributions for X, Y and Z](images/generated-components.svg)

*Figure 5. Schematic predictions, not Blender screenshots. The observations were confirmed by the experimenter in chat; individual screenshot captures have not been supplied.*

The exact value 0.5 remains to be tested numerically. Connect the Z output socket of Separate XYZ to the first Value input socket of a Math node set to Subtract, with its second Value input set to 0.5. Connect its Value output socket to the Value input socket of a second Math node set to Absolute. Connect that node's Value output socket to the first Value input socket of a third Math node set to Greater Than, with the second Value input set to 0.00001. Finally, connect its Value output socket to the Surface input socket of Material Output. A black result is consistent with the residual being within tolerance, not proof of exact equality.


## 8. Predictions for the additional meshes

For the sphere the mapping is $\mathbf T(P)=((x+1)/2,(y+1)/2,(z+1)/2)^T$. At the north pole it returns $(0.5,0.5,1)^T$, at the south pole $(0.5,0.5,0)^T$.

For the depth-4 cylinder it is $\mathbf T(P)=((x+1)/2,(y+1)/2,(z+2)/4)^T$. The bottom rim has $T_3=0$, the top rim $T_3=1$, and the central cross-section $T_3=0.5$.

To inspect the actual boxes, enable Texture Space in Object Properties → Viewport Display and inspect Location and Size in Object Data Properties → Texture Space. Compare the geometric bounds using the Bounds display (Box). Use an oblique view to distinguish the plane from its texture-space cube. Repeat the node connections specified in Sections 6 and 7 for each mesh. Record the displayed texture-space Location and Size, the colour field, and the isolated Z component. These experiments have not yet been performed.


## References

- [Texture Coordinate node](https://docs.blender.org/manual/en/latest/render/shader_nodes/input/texture_coordinate.html)
- [UVs and Texture Space](https://docs.blender.org/manual/en/latest/modeling/meshes/uv/uv_texture_spaces.html)
