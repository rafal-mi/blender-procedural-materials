# Perspective projection and barycentric interpolation

Working text — under discussion. We use an ideal pinhole camera, not yet Blender's camera implementation.

## 1. Geometric projection

Choose a three-dimensional camera coordinate system with origin at the camera centre and positive Z pointing forward. Restrict attention to points with $z>0$.

The image plane is the affine plane

$$
H=\{(u,v,1)^T:u,v\in\mathbb R\}\subset\mathbb R^3.
$$

For a point $P$ with position vector $\mathbf p=(x,y,z)^T$, the ray through $P$ is $\mathbf r(t)=t\mathbf p$, $t\geq0$. Its intersection $Q$ with $H$ satisfies $tz=1$, hence $t=1/z$.

The geometric projection is therefore

$$
\Pi:\mathbb R^3_{z>0}\to H,\qquad
\Pi(\mathbf p)=(x/z,y/z,1)^T.
$$

The projected point is still a point in three-dimensional space. It belongs to a two-dimensional affine subspace.

## 2. Coordinates on the image plane

Choose the origin $(0,0,1)^T$ on $H$ and basis vectors $(1,0,0)^T$, $(0,1,0)^T$. The coordinate map is

$$
\phi:H\to\mathbb R^2,\qquad
\phi((u,v,1)^T)=(u,v)^T.
$$

Thus $\phi$ does not perform perspective projection: it expresses a point already on the image plane using two coordinates.

The composition $F=\phi\circ\Pi$ gives

$$
F(\mathbf p)=(x/z,y/z)^T.
$$

This is the formula previously written as a projection directly into two-dimensional space. The two operations should be distinguished. Pixel coordinates would require a further viewport transformation; we have not introduced it yet.

## 3. Two barycentric coordinate systems

Let the original triangle have non-collinear vertices $\mathbf v_i=(x_i,y_i,z_i)^T$, $i=1,2,3$, all with positive depth. Assume its projected triangle is nondegenerate.

A surface point has barycentric coordinates $\lambda_i$:

$$
\mathbf p=\sum_i\lambda_i\mathbf v_i,\qquad \sum_i\lambda_i=1.
$$

Write $\mathbf q_i=F(\mathbf v_i)$ and $\mathbf q=F(\mathbf p)$. Define the image-plane barycentric coordinates by

$$
\mathbf q=\sum_i\widehat\lambda_i\mathbf q_i,\qquad \sum_i\widehat\lambda_i=1.
$$

Because $\phi$ is an affine coordinate map, these are also the barycentric coordinates of the three-dimensional point $\Pi(\mathbf p)$ relative to the projected vertices in $H$. Here 'screen-space' refers to image-plane coordinates, not yet a pixel grid.

## 4. Perspective correction

This section preserves the previous derivation for later discussion; it is not yet agreed upon.

Since $z=\sum_j\lambda_j z_j$,

$$
\mathbf q=\frac{\sum_i\lambda_i(x_i,y_i)^T}{z}
=\sum_i\frac{\lambda_i z_i}{z}\mathbf q_i.
$$

The coefficients on the right sum to one. Uniqueness of barycentric coordinates yields

$$
\widehat\lambda_i=\frac{\lambda_i z_i}{z}.
$$

Solve for $\lambda_i$ and use the affine constraint:

$$
1=\sum_i\lambda_i=z\sum_i\frac{\widehat\lambda_i}{z_i}.
$$

Consequently,

$$
\boxed{\lambda_i=\frac{\widehat\lambda_i/z_i}{\sum_j\widehat\lambda_j/z_j}}.
$$

For an attribute $\mathbf a_i$ at each vertex, the surface interpolation is

$$
\mathbf a(P)=\sum_i\lambda_i\mathbf a_i
=\frac{\sum_i\widehat\lambda_i\mathbf a_i/z_i}{\sum_j\widehat\lambda_j/z_j}.
$$

The general clip-space formulation and actual rasterizer implementation are deferred until the geometric construction is understood.

## Discussion status

Current question: why can the projected point be represented by two coordinates if the image plane lies in three-dimensional space? Sections 1–2 explicitly separate the geometric projection and the coordinate representation. Awaiting agreement before proceeding.
