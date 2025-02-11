The recent update of the Zeffiro Interface introduced a new alternative approach to inversion calculations. In addition to the App Designer tools, which can still be found in the "inversion plugins" dropdown menu, class-defined inversion methods can be found in the `+inverse` folder. These methods allow more flexible use in pipelines, multi-trial experiments, and parallel and cluster computations.

# Introduction to CommonInverseParameters Superclass
All inversion methods listed in the `+inverse` folder are subclasses of the `CommonInverseParameters` class. This class is responsible to
1. Define all the parameters Zeffiro Interface needs for inversion as class properties automatically.
2. Provides a set of helpful functions that make scripting and usage fluent,
3. Works as a link between an inverter and a Zeffiro Interface structure.

One can set an independent Zeffiro Interface inversion parameter class object by typing the following command on the Matlab console:
```matlab
inverse_parameters = inverse.CommonInverseParameters;
```
Now, `inverse_parameters` will work like a parameter structure, where different properties (like fields in structures) represent different parameter names and value pairs. Simply typing `inverse_parameters.` and hitting the tab, the console will provide all the properties this class object has.

Individual inverters are placed subfolders of +inverse starting with "@" and ending with "Inverter". For example, `@MNEInverter`. The inverter object can be created using the following command:
```matlab
MNE = inverse.MNEInverter;
```

## Properties
The CommonInverseParameters class object has the following properties:
### low_cut_frequency

 Highpass passband edge frequency (Hz) used for the elliptic
 filter of order 3.

**size:** (1,1)  
**type:** double  
**validators:** mustBeNonnegative  


### high_cut_frequency

 Lowpass passband edge frequency (Hz) used for the elliptic
 filter of order 3.

**size:** (1,1)  
**type:** double  
**validators:** mustBeNonnegative  


### data_normalization_method

 Procedure type of data normalization. In ZI, the measurement data
 is considered as m x T matrix with m sensors and T time samples.
 Hence, all sensor outputs at the sample point t correspond to a
 column within this matrix. With that in mind, the normalization
 options are:
 - "Maximum entry" (maximum element of the data matrix)
 - "Maximum column norm" (maximum of columns' norms)
 - "Average column norm" (average of column norms)
 - "None"

**size:** (1,1)  
**type:** string  

### number_of_frames

 Number of subsequent sampling points taken into account starting
 from the start_time time point.

**size:** (1,1)  
**type:** double  
**validators:** mustBeInteger, mustBePositive


### sampling_frequency

 Sampling frequency of the given measurement data.

**size:** (1,1)  
*type:** double  
**validators:** mustBeReal, mustBePositive  


### time_start

 Measurement data time point (in seconds) at which the inversion
 calculation is supposed to begin. Setting sampling_frequency
 accordingly is advisable.

**size:** (1,1)  
**type:** double  
**validators:** mustBeReal, mustBeNonnegative  


### time_window

 Time interval used in average smoothing of the measurement data.

**size:** (1,1)  
**type:** double  
**validators:** mustBeReal, mustBeNonnegative  


### time_step

 The time interval used as a step size when progressing the
 measurement data over time. Using 1-over-sampling frequency is
 advisable to take every data sample point into account.

**size:** (1,1)  
**type:** double  
**validators:** mustBeReal, mustBePositive  


### signal_to_noise_ratio

 Value describes the ratio of pure signal power to
 noise power. The value is in decibels (dB) units.

**size:** (1,1)  
**type:** double  
**validators:** mustBeReal, mustBePositive  


### normalize reconstruction

 Logical value describing if the maximum reconstruction magnitude
 over discrete mesh-based source locations is normalized to one.
 In the case of time serial data, the reconstruction of each time
 steps is normalized by the maximum magnitude over the whole time
 series.

**size:** (1,1)  
**type:** logical  


### GMM

 Gaussian mixture model structure.

In the case of a time series, this dynamic structure is a cell of structures, so it does not have a fixed size or type.  

## Methods (functions)

### isAnInverter
A static validator method for checking whether the given argument inverter_candidate is a subclass of this class. Throws and exception if this is not the case.
**Input:** Any

### substituteCommonInverseParameters
Function to substitute a common set of inverse parameters between inverters or inverter and CommonInverseParameters object. The method automatically rejects the parameters that do not belong to the object where the parameters are substituted.  
**Input:** Class object where the parameters are substituted,   Class object from which the parameters are taken.  

Example usage:
```matlab
inverse_parameters = inverse.CommonInverseParameters;  
inverse_parameters.time_start = 0.125;
MNE = inverse.MNEInverter;
MNE.substituteCommonInverseParameters(MNE,inverse_parameters);
```

### withPropertiesFromZef
Function to load the inversion computing parameters from the Zeffiro Interface's `zef` structure.   
**Input:** zef structure   
Example usage:
```matlab
MNE = inverse.MNEInverter;
MNE.withPropertiesFromZef(zef);
```

### computeInversionWithZI
Function to automatically update the reconstruction information to the given `zef` structure.   
**Input:** zef structure   
**Output:** inverter, zef structure
Example usage:
```matlab
[MNE,zef]=MNE.computeInversionWithZI(zef);
```

### computeGMM
Zeffiro Interface provides a unique statistical way to determine the most likely activity or activities using Gaussian mixture models built from the given reconstruction. The method treats each reconstruction as a statistical probability field, assuming the activity should be somewhere but most likely at the source location where the reconstruction magnitude is maximized. The method gives `GMM` structure as the output with fields
- TimeVariables: Record of inspected time interval, sampling frequency, time step size, etc.
- Model: Gaussian mixture distribution object. For further information, check the [MathWorks link](https://www.mathworks.com/help/stats/gmdistribution.html).
- Dipoles: Estimated most probable dipoles of each component (cluster).
- Amplitudes: Estimated amplitudes of the most probable dipoles of each component.

Example usage:
```matlab
CSM = inverse.CSMInverter;
CSM.withPropertiesFromZef(zef);
CSM.method_type = "dSPM";
CSM..computeInversionWithZI(zef);
CSM.ComputeGMM('reconstruction',zef.reconstruction, 'zef',zef, 'number_of_clusters',2);
```

# Inverters
+inverse folder provides a group of typical and Zeffiro Interface team members' developed inversion methods. The folder contains, for example
- Beamformer inverter (LCMV, UNG, UG)
- Dipole Scan
- Minimum norm estimate (MNE)
- Standardized low-resolution brain electromagnetic tomography (sLORETA) and Dynamic statistical parametric mapping (dSPM) in CSMInverter   

and many others.

One can set up inverter class objects by the following kind of console command:
```matlab
MNE = inverse.MNEInverter;
DS = inverse.DipoleScanInverter;
```
If one starts using the class implementation with a blank project, a good practice would be to set a CommonInverseParameters object first and adjust the parameters, and then substitute those into the inverters one wants to use by commands:
```matlab
inverse_parameters = inverse.CommonInverseParameters;
inverse_parameters.signal_to_noise_ratio = 40;
%...
inverse_parameters.time_start = 0.125;
MNE.substituteCommonInverseParameters(MNE,inverse_parameters);
DS.substituteCommonInverseParameters(DS,inverse_parameters);
```
The parameters can also be substituted from one method to another:
```matlab
Beamformer = inverse.BeamformerInverter;
Beamformer.substituteCommonInverseParameters(Beamformer,MNE);
```

On the other hand, the parameters can be set if one already has inversion parameters set for a Zeffiro Interface project, for example, using an inversion app. The parameters from a `zef` structure can be substituted by using the command:
```matlab
MNE.withPropertiesFromZef(zef);
```
All the methods have method-specific parameters. The whole list of the inverter properties can be viewed, e.g., by typing `MNE.` and then hitting the tab button for the already established MNEInverter object or using `help inverse.MNEInverter`. These values can be set as in the case of structures:
```matlab
CSM = inverse.CSMInverter;
CSM.method_type = "sLORETA";
```

## Methods and functions
Inverter objects can have four different methods in use, one of which is required:
- initialize
- invert (REQUIRED)
- smoother
- terminateComputations

Due to an inversion method's possible recursivity and non-linearity, the Zeffiro Interface's inversion calculations are done one frame at a time. To optimize the computation that could be otherwise extremely slow with fine-resolution forward models, the inversion pipeline works as follows:
1. initialize: Initialize inversion parameters.
2. invert: Computes inversion for the given measurement epoch (frame)
3. smoother: Smooth or post-process the reconstruction.
4. terminateComputations: If there are parameters only needed in computations, they could be deleted here.  

The functions are and should be defined in the corresponding folder of the said inverter, either in the _xxx_Inverter file or as separate function files. If you are using `computeInversionWithZI,` these functions, if they exist, are run in the correct order automatically; otherwise, the user should pay attention to the functions and their usage, e.g., using the `help` command.

To run the invert function, one can use the command lines:
```matlab
[Leadfield,~, procFile] = zef_processLeadfields(zef);
[reconstruction, MNE] = invert(data, Leadfield, procFile, zef.source_direction_mode);
```

We recommend using `MNEInverter` or `CSMInverter` as examples and templates for future inversion methods.

The input arguments for each function are listed next, starting from the first input.

### initialize  
Initialize recursively updated variables before the computation of the first time step.
**Inputs:** 
- L: lead field matrix
- f_data: the measurement data from the whole period that is supposed to invert.  

**Outputs**: self  

### invert
Builds a reconstruction of source dipoles from a given lead field with the selected inversion method.  
**Inputs:**   
- f: measurement vector.
- L: The lead field that is being inverted.
- procFile: A struct with source space indices.
- source_direction_mode: The way the orientations of the sources should be interpreted.
- opts.use_gpu: a logical flag for choosing whether a GPU will be used in computations, if available.  

**Outputs:**
- reconstruction: The reconstruction of the dipoles.
- self: An instance of a possibly modified Inverter with the method-specific parameters.

### smoother
Computes the desired smoother for inversion solutions calculated over a time period.  
**Inputs:**
- z_inverse: The cell structure has all the reconstructions for each time step

**Outputs:**
- reconstruction: The smoothed reconstruction of the dipoles.
- self: An instance of Inverter with the method-specific parameters.

### terminateComputations
Function to reset the values that are changed during inverse computations.  
**Inputs:** (self: An instance of Inverter with the method-specific parameters.)  

**Outputs:** self: An instance of Inverter with the method-specific parameters.  