# General

# Scene Wide Options
## Cameras
## Samplers
## Integrators
## Filters & Film

# The Scene
## Shapes
|Houdini | pbrt | Notes
|---|---|---|
| Circle | disk | Texture coordinates will not match |
| Sphere | sphere | |
| Tube | cone or cylinder | if rad1 == rad2 a cylinder is used, else if rad1 == 0  a cone is used |
| Poly | trianglemesh | Polys with more than 3 points are tesselated |
| PolySoup | trianglemesh | Polys with more than 3 points are tesselated |
| Mesh | trianglemesh | Tesselated to Polys |
| NURBSMesh | nurbs | |
| NURBCurve | curve | Order and basis restrictions apply, no auto-conversion done |
| BezierCurve | curve | Order and basis restrictions apply, no auto-conversion done |
| BezierMesh | trianglemesh | Tesselated to Polys |
| MetaBall | trianglemesh | Tesselated to Polys with lod set to 1, if other settings are required, pre-convert MetaBalls |
| Volume | medium | A trianglemesh will be created which bounds the volume along with a heterogeneous medium |
| Heightfield | heightfield | *technically Houdini uses Volumes for heightfields but these are auto-detected* |
| VDB | *not supported* | Convert to Houdini Volumes |
| Tetrahedron | trianglemesh | Tesselated to Polys |
| Packed Prims | *not supported* |

## Lights
## Materials and Textures
## Instancing

# The Helpers
## Mediums
## Spectrum
