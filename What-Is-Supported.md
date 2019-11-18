# General
The goal is to support everything pbrt has to offer in a somewhat extensible way so if a developer wants to add functionality they can do so in a easily with little to no modifications to the exporter it self.

With the exception of Shapes, Mediums and Transforms, everything has a node based interface through Houdini VOP nodes. 

# Scene Wide Options

A base set of parameters can be found on the PBRT ROP which covers most of the scene wide options. If additional functionality is required that is not exposed then the corresponding VOP node can be plugged into. In these cases the ROPs values will be disabled and the VOP node's values will be used instead. This makes it easy to add new Integrators, Samplers, etc without having to modify the ROP and Python scripts.

[[/imgs/pbrt_rop.png|PBRT ROP]]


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
### Fast Point Instancing
Houdini fast point instancing is supported with caveats. Fast point instancing uses PBRT's ObjectInstance API to share geometry. This is fast but does not support different materials between instances. See [Exercise B.2](http://www.pbr-book.org/3ed-2018/Scene_Description_Interface/Exercises.html) in the book.
### Full Point Instancing
This does not use instancing with PBRT, instead its a pbrt scene file generation time a way to create many objects based off of point representations. This allows for the creation of many objects without needing lots of Object nodes in Houdini. Not at this time the instancepoint() expression does not work on the various PBRT Materials or Textures.

It is recommended that if you are full point "instancing" a lot of large geometry to use the `#include filename.pbrt` functionality but adding a `pbrt_include` PBRT Render Property. This saves time on having to generate the same chunk of geometry for every instanced object.
### Further Details
[SideFX Documentation on Instancing](https://www.sidefx.com/docs/houdini/nodes/obj/instance.html)

# The Helpers
## Mediums
## Spectrum
