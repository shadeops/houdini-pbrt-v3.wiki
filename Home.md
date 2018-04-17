# TODOs
* Finish AreaLightSources
* Shapes
* Volumes
* Textures
* Materials

# Considerations
* Left vs Right handed coordinate system.  
 Houdini is right handed, and pbrt is left handed.  This is actually quite standard and its common to flip the z of camera space. However proper testing is required in that some parts of pbrt might not work well with negative scales within the system.
    * https://www.okino.com/conv/exp_xof.htm
    * https://www.gamedev.net/forums/topic/385001-converting-a-transformation-matrix-from-right-handed-to-left-handed-coord-system/?page=2

# Possible Bugs?
* Disk Shape and AreaLights, seems to emit from opposite side (-z by default). ReverseOrientation doesn't seem to fix it, but a Scale 1 1 -1 does.