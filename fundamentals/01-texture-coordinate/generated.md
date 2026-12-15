# Generated

## Mathematical definition

Let $P$ be a shading point, $\mathbf p=(x,y,z)^T$ its corresponding undeformed local mesh position, $\mathbf c$ the texture-space centre and $\mathbf s$ its nonzero half-extents.

Half-extents are half the full dimensions along each axis. For a box with minimum and maximum corners $\mathbf l,\mathbf h$,

$$
\mathbf c=(\mathbf h+\mathbf l)/2,\qquad
\mathbf s=(\mathbf h-\mathbf l)/2.
$$

The texture-space box need not equal the geometric bounding box, particularly for a flat mesh.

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

## References

- [Texture Coordinate node](https://docs.blender.org/manual/en/latest/render/shader_nodes/input/texture_coordinate.html)
- [UVs and Texture Space](https://docs.blender.org/manual/en/latest/modeling/meshes/uv/uv_texture_spaces.html)
