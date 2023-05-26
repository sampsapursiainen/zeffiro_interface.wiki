TODO

## Lead field generation via the GUI

TODO

## Generating a lead field programmatically

To generate a lead field matrix programmatically, one must first start up an instance of Zeffiro Interface and capture its core [`struct`][struct], usually referred to as `zef`, so that the lead field -related fields can be modified:

[struct]: https://se.mathworks.com/help/matlab/ref/struct.html

```matlab
% Start up Zeffiro.

zef = zeffiro_interface('start_mode', 'nodisplay');

% Set meshing-related fields.

zef.lead_field_field_1 = some_value;

...

zef.lead_field_field_N = some_value;

% Call one of the lead field generation routines.

zef = zef_eeg_lead_field(zef);
% or
zef = zef_meg_lead_field(zef);
% or
zef = zef_meg_grad_lead_field(zef);
% or
zef = zef_tes_lead_field(zef);
% or
zef = zef_eit_lead_field(zef);

% Save the project.

zef_save(zef,'zef_meshing_example.mat','data/');
```

The list of the meshing-related fields is given below.


### Fields of `zef` related to lead field generation

TODO