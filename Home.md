# Introduction
houdini-pbrt-v3 is a [pbrt-v3](https://github.com/mmp/pbrt-v3) scene exporter for [SideFX's Houdini](https://www.sidefx.com). The goal is to support pbrt's feature-set using standing Houdini workflows. Additionally the implementation should be easily extensible to support experimental branches of pbrt.

# Requirements
* Houdini 16.5 _(other versions may also work)_
* pbrt-v3 _tested against master branch_


# Installation
The easiest way to install houdini-pbrt-v3 is to unzip (or git clone) into your $HOME/houdini16.5 directory.
Please see [Install-Options](install-options) for more details.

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