## Overview

_Zeffiro Interface_ is a simple tool for finite element based EEG and MEG forward and inverse simulations. With Zeffiro, one can segment a realistic multilayer geometry and generate a finite element mesh, if triangular surface grids (in ASCII DAT file format) are available. As a special feature one can generate a time-lapse of inverse estimates for a given data sequence. The current version also allows using a graphics card (GPU) to speed up the mesh segmentation as well as forward (lead field) and inversion computations. Since GPU can speed up these processes substantially, it is used as a default setting. A quick introduction to the essential properties and functions can be found below.

## Creating a 3D finite element mesh

An accurate tetrahedral finite element (FE) mesh can be created based on a polygonal (triangular) surface segmentation of the head and its compartments. To create the FE mesh, proceed as follows:

(1) Go to the home folder and start Zeffiro with the command _zeffiro_interface_.
(2) Start a project by loading the points and triangles of the surface meshes in the 

![Surface meshes](https://github.com/sampsapursiainen/zeffiro_interface/blob/master/data/media/surface_meshes.png)

![Volumetric mesh](https://github.com/sampsapursiainen/zeffiro_interface/blob/master/data/media/volume_mesh.png)


