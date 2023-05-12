This page describes how one might generate a finite element mesh from an imported surface segmentation. The meshing algorithm is based on the article *Highly Adaptive and Automated Tetrahedral Mesh Generator for Multi-Compartment Human Head Model with Deep Brain Structures in EEG* ([arXiv]).

[arXiv]: https://arxiv.org/abs/2203.10000

## Generating a Mesh via the GUI

There are 2 windows in Zeffiro Interface one needs to concern themselves with, when attempting to generate a mesh from an imported surface segmentation: the *Mesh tool* and Forward and inverse processing options. The latter can be found under **Menu tool > Settings > Forward and inverse processing options**.

<div>
<figure>
<img width="80%" alt="Mesh tool" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/19917000/a2583689-0dcf-435e-8edf-d303bfcdbe5e"><br>
<div>
<figcaption><b>Figure 1:</b> Mesh tool.</figcaption>
</div>
</figure>
</div>

<div>
<figure>
<img width="80%" alt="Forward and inverse processing options" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/19917000/36a1c690-76ec-43b2-a149-b817ca45700d">
<div>
<figcaption><b>Figure 2:</b> Forward and inverse processing options.</figcaption>
</div>
</figure>
</div>

TODO

## Generating a Mesh Programmatically

To generate a mesh programmatically, one must first start up an instance of Zeffiro Interface and capture its core [`struct`][struct], usually referred to as `zef`, so that the meshing-related fields can be modified:

[struct]: https://se.mathworks.com/help/matlab/ref/struct.html

```matlab
% Start up Zeffiro.

zef = zeffiro_interface('start_mode', 'nodisplay');

% Set meshing-related fields.

zef.meshing_field_1 = some_value;
⋮
zef.meshing_field_N = some_value;

% Call the meshing routine to generate a mesh.

zef = zef_create_finite_element_mesh(zef);

% Save the project.

zef_save(zef,'zef_meshing_example.mat','data/');
```

The list of the meshing-related fields is given below.

## Meshing-related `zef` fields

Below is a listing of the fields of `zef` needed in mesh generation. The fields titles have the format

    zef.fieldname (size) type { validators }

in the spirit of Matlab's class property and function argument validation syntax.

### zef.mesh_resolution (1,1) double { mustBePositive }

Describes the base resolution of the mesh before any refinement or other post-processing has taken place. The units are in millimeters (mm).

### zef.mesh_smoothing_on (1,1) logical

Describes whether smoothing will be applied, after the base mesh has been generated. Without this, the resulting mesh will look rather blocky.

### zef.mesh_relabeling TODO

TODO

### zef.initial_mesh_mode TODO

TODO

### zef.meshing_accuracy (1,1) double

TODO

### zef.meshing_threshold (1,1) double

TODO

### zef.use_fem_mesh_inflation (1,1) logical

TODO

### zef.fem_mesh_inflation_strength (1,1) double

TODO

### zef.mesh_smoothing_repetitions (1,1) logical

TODO

### zef.mesh_optimization_repetitions (1,1) uint32

TODO

### zef.mesh_optimization_parameter (1,1) double

TODO

### zef.mesh_labeling_approach (1,1) TODO { TODO }

TODO

### zef.fieldname (size) type { validators }

Add missing fields here.