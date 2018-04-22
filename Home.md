## Overview

_Zeffiro Interface_ is a simple tool for finite element based EEG and MEG forward and inverse simulations. With Zeffiro, one can segment a realistic multilayer geometry and generate a finite element mesh, if triangular surface grids (in ASCII DAT file format) are available. As a special feature one can generate a time-lapse of inverse estimates for a given data sequence. The current version also allows using a graphics card (GPU) to speed up the mesh segmentation as well as forward (lead field) and inversion computations. Since GPU can speed up these processes substantially, it is used as a default setting. A quick introduction to the essential properties and functions can be found below.

## Creating a 3D finite element mesh

An accurate tetrahedral finite element (FE) mesh can be created based on a polygonal (triangular) surface segmentation of the head and its compartments. To create the FE mesh, proceed as follows:

**(1)** Go to the home folder and start Zeffiro with the command _zeffiro_interface_.

**(3)** Start a project by defining the _Sensor_ locations and (magnetometer) orientations together with the points and triangles of the surface meshes via the corresponding push-buttons in the main window. Each layer can be fine-tuned through rotation and scaling. 

**(4)** Check that each tissue layer will have the desired conductivity value (_Sigma_). The mutual segmentation order of the compartments can be controlled via the _Priority_ option. The 

**(5)** Visualize the surfaces by pushing the _Visualize surfaces_ button (**Figure 1**). The _Visible_ check box for each tissue layer will determine whether or not the layer in question will be shown. Checking the _Cutting plane_ check box will add a cutting plane. The drop-down menu _Visualization_

![Surface meshes](https://github.com/sampsapursiainen/zeffiro_interface/blob/master/data/media/surface_meshes.png)
**Figure 1:** Triangular surface meshes cut by a horizontal plane. Sensor (electrode) locations are shown by the black dots. 

![Volumetric mesh](https://github.com/sampsapursiainen/zeffiro_interface/blob/master/data/media/volume_mesh.png)