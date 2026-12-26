# Texture Coordinate — from first principles

For a surface $S$, the node supplies vector fields $T:S\to\mathbb R^3$.

- [Generated — default settings](generated.md): normalized texture-space position.
- [Generated — beyond default settings](generated-non-default.md): manual texture space, object transformations and mesh edits (experiments completed).
- [Object](object.md): inverse affine coordinate transformation.
- [Normal](normal.md): local surface normals and their visualization.
- [UV](uv.md): the default plane's UV mapping and its independent modification.
- [Camera](camera.md): camera-space position and positive depth.
- [Window](window.md): normalized perspective projection onto the camera frame.
- [Reflection](reflection.md): reflected viewing direction in world coordinates.

Create a default XY plane, delete Principled BSDF and connect the socket directly to Material Output → Surface. Blender implicitly converts vector to colour and then emission. Material Preview visualizes the field, not individual numerical values. Colour management and negative components limit this method.

Scope: ordinary meshes, From Instancer disabled. We distinguish mathematical predictions from visual observations. Pointwise shader debugging is deferred.

References: [Texture Coordinate](https://docs.blender.org/manual/en/latest/render/shader_nodes/input/texture_coordinate.html), [socket conversions](https://docs.blender.org/manual/en/latest/interface/controls/nodes/parts.html).
