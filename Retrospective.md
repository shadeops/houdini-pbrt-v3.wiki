Over the course of development much was learned about pbrt and Houdini's export system. Below are some future considerations and possible design changes to experiment with.

##  Left vs Right handed coordinate system.  
 Houdini is right handed, and pbrt is left handed.  This is actually quite standard and its common to flip the z of camera space. While this solves the problem another approach is to convert all geometry and params instead of flipping camera space.
    * https://www.okino.com/conv/exp_xof.htm
    * https://www.gamedev.net/forums/topic/385001-converting-a-transformation-matrix-from-right-handed-to-left-handed-coord-system/?page=2

## SOHO versus hou.
 The original intent was to fully use SOHO for processing geometry, parameters and shaders however that was met with many restrictions, mainly shopclerks and sohog.tesselate. Currently a hybrid approach is being used where SOHO is used to define the overall scene and its parameters, then handles the processing of geometry and shaders to hou.

### shopclerks

### SHOP_Types Enum

### sohog


