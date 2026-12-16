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

With Auto Texture Space enabled, Blender derives these parameters from the geometric bounding box. For our ordinary examples, $\mathbf c=\mathbf c_B$, and each nonzero geometric half-extent of ordinary size is preserved. A zero half-extent is replaced by 1 Blender unit. This prevents division by zero. Very small nonzero extents also have implementation-specific safeguards, outside our present examples. With automatic calculation disabled, the box can be specified independently of the geometry.

See the [manual on texture space](https://docs.blender.org/manual/en/5.2/modeling/meshes/uv/uv_texture_spaces.html) and the implementation function [BKE_mesh_texspace_calc in mesh.cc](https://projects.blender.org/blender/blender/src/branch/main/source/blender/blenkernel/intern/mesh.cc). The zero-extent rule is an implementation detail, not a theorem of geometry.

## 4. Examples of the two boxes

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

Choose a cylinder with 32 vertices per circular rim, centred at the origin and aligned with local Z. Its two rims lie at $z=-2$ and $z=2$. The polygonal rims attain the axial X and Y extrema of -1 and +1 (up to rounding).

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

Translate the lower corner to zero and divide by the full extent:

$$
T_i(P)=\frac{p_i-c_i+s_i}{2s_i}
=\frac{p_i-c_i}{2s_i}+\frac12,\quad i=1,2,3.
$$

Explicitly,

$$
T_1=\frac{x-c_x}{2s_x}+\frac12,\quad
T_2=\frac{y-c_y}{2s_y}+\frac12,\quad
T_3=\frac{z-c_z}{2s_z}+\frac12.
$$

With $D=\operatorname{diag}(1/(2s_x),1/(2s_y),1/(2s_z))$,

$$
\mathbf T(P)=D(\mathbf p-\mathbf c)+\tfrac12(1,1,1)^T.
$$

This is an affine transformation. The manual describes Generated coordinates as originating from undeformed mesh positions and texture space; these equations are our mathematical formulation of that normalization.

## Experiment 1: default XY plane

For the default plane, $x,y\in[-1,1]$ and $z=0$. With a centred default texture space and nonzero Z half-extent, the prediction is

$$
\mathbf T(P)=((x+1)/2,(y+1)/2,1/2)^T.
$$

Connect Generated directly to Surface. In top view, the expected lower-left, lower-right, upper-left and upper-right vectors are respectively $(0,0,0.5)$, $(1,0,0.5)$, $(0,1,0.5)$ and $(1,1,0.5)$.

Observed: blue, pink/magenta, turquoise and pale beige respectively. The constant blue contribution explains the absence of pure green. These are display colours, not numerical readings.

## Experiment 2: Separate XYZ

Connect Generated to Separate XYZ, then each scalar output in turn to Surface. The node implements the projections $\pi_i(\mathbf v)=v_i$.

| Output | Prediction | Observation |
|---|---|---|
| X | Horizontal grayscale gradient | Confirmed visually |
| Y | Vertical grayscale gradient | Confirmed visually |
| Z | Uniform nonzero gray | Confirmed visually |

The exact value 0.5 remains to be tested numerically. Connect Z to Math Subtract (second operand 0.5), then Math Absolute, then Math Greater Than with a small tolerance such as 0.00001. A black result is consistent with the residual being within tolerance, not proof of exact equality.


## 6. Predictions for the additional meshes

For the sphere the mapping is $\mathbf T(P)=((x+1)/2,(y+1)/2,(z+1)/2)^T$. At the north pole it returns $(0.5,0.5,1)^T$, at the south pole $(0.5,0.5,0)^T$.

For the depth-4 cylinder it is $\mathbf T(P)=((x+1)/2,(y+1)/2,(z+2)/4)^T$. The bottom rim has $T_3=0$, the top rim $T_3=1$, and the central cross-section $T_3=0.5$.

To inspect the actual boxes, enable Texture Space in Object Properties → Viewport Display and inspect Location and Size in Object Data Properties → Texture Space. Compare the geometric bounds using the Bounds display (Box). Use an oblique view to distinguish the plane from its texture-space cube. Then connect Generated → Surface and Separate XYZ → Surface as in the original experiments.


## References

- [Texture Coordinate node](https://docs.blender.org/manual/en/latest/render/shader_nodes/input/texture_coordinate.html)
- [UVs and Texture Space](https://docs.blender.org/manual/en/latest/modeling/meshes/uv/uv_texture_spaces.html)
