# General
The goal is to support everything pbrt has to offer in a somewhat extensible way so if a developer wants to add functionality they can do so in a easily with little to no modifications to the exporter it self.

With the exception of Shapes, Mediums and Transforms, everything has a node based interface through Houdini VOP nodes. A base set of parameters can be found on the PBRT ROP which covers most of the scene wide options. If additional functionality is required that is not exposed then the corresponding VOP node can be plugged into. In these cases the ROPs values will be disabled and the VOP node's values will be used instead. This makes it easy to add new Integrators, Samplers, etc without having to modify the ROP and Python scripts.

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
| NURBCurve | *not supported* | Support for this coming. |
| BezierCurve | curve | Order and basis restrictions apply, no auto-conversion done |
| BezierMesh | trianglemesh | Tesselated to Polys |
| MetaBall | trianglemesh | Tesselated to Polys with lod set to 1, if other settings are required, pre-convert MetaBalls |
| Volume | medium | A trianglemesh will be created which bounds the volume along with a heterogeneous medium |
| Heightfield | heightfield | *technically Houdini uses Volumes for heightfields but these are auto-detected* |
| Tetrahedron | trianglemesh | Tesselated to Polys |
| VDB | *not supported* | Recommend: Convert to Houdini Volumes |
| Packed Prims | *not supported* | |

Overriding of Material parameters is supported through [Houdini's Material Overrides](http://www.sidefx.com/docs/houdini/shade/overrides.html#overriding-material-parameters-on-primitives). This can easily be done via a Material SOP.

Houdini supports arbitrary attributes on the primitives, points and vertices. The exporter will **not** export all of these attributes to pbrt parms, only the ones that are supported by pbrt are currently exported.
## Lights
The two default Houdini lights, Light and Environment Light, will automatically be converted to the appropriate pbrt light type at export. If direct control of the parameter values (or light type) is required then you can add the light_node property. This will allow you to hook up a pbrt light VOP and to the light. The light's transforms will still be wrangled but the parameters on the light will be ignored.
## Materials and Textures
## Instancing

# The Helpers
## Mediums
## Spectrum
