This page contains information on the plugins currently available in Zeffiro Interface.

# SESAME

Electroencephalography (EEG) and magnetoencephalography (MEG) are two non-invasive neuroimaging techniques focused on localizing neural activity within the brain by measuring the electromagnetic field on the surface of the skull. To address the inverse problem associated with MEG and EEG, various approaches have been employed, including regularization, machine learning, and probabilistic methods. 

Among probabilistic methods, one notable approach is SESAME (SEquential SemiAnalytic Monte Carlo Estimation) by Sommariva and Sorrentino, which is based on Sequential Monte Carlo (SMC) samplers. SMC samplers are iterative algorithms designed to approximate complex probability distributions. SESAME, as a specific SMC sampler, provides an approximation of the posterior distribution concerning the number, position, and intensity of active neural sources. This outcome enables the estimation of point estimates and the quantification of associated uncertainty. 
In particular, SESAME is based on the assumption that the positions of sources remain constant during the analysed time window. 
For more information, please refer to  

In 2022, it was implemented as an inverse tool for the Zeffiro Interface. 
In this tutorial, we will provide some examples of how to use SESAME within the Zeffiro interface: initially, two examples will be presented in which a single time instant will be analysed, then the same two examples will be proposed but analysing a time window, finally, we will proceed to visualize the dynamics of a reconstruction. 

## To begin
The first step is to open a new project. 

<img width="960" alt="001" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/7e390d70-8e45-4f48-a4ba-07d83def816e">

Then in "example_projects" let us select "multicompartment_head_project", which is a compartmental model of the head. At this point, all windows of Zeffiro will close automatically, don't worry: after a few seconds, they will reopen. 
Now we can visualize the model's surface: in "Mesh visualization tool" we must select "Visualize surfaces", then in "Figure tool" we will see the model’s surface.

<img width=30% alt="002" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/5fdfedc4-8d4d-482b-8b18-222321fc3d86">
<img width=45% alt="003" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/71b866b1-efb3-4cd8-ba7e-b9421cfcb570">

Now we need to create a mesh: in "Mesh tool" we select "Create FEM mesh"; now a window like the one shown in the figure will open, displaying the time required to create the mesh.
The required time varies based on your computer's processing power. If you do not have a particularly powerful computer and cannot afford to wait for an extended period, you can increase the mesh resolution. However, please keep in mind that this might lead to a loss of accuracy. 
 
<img width=40% alt="004" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/0c37484a-00a6-4054-b429-264368fd73e3">
<img width=32% alt="005" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/9a03c33b-3d57-4aeb-aacd-f18d5988664a">

Now we can visualize the volume: like the case of the surface, in "Mesh visualization tool" we must select "Visualize volume", then in "Figure tool" we will see the model’s volume. 
Now we can also see the mesh by pressing "Toggle edges" in "Figure tool".

<img width="398" alt="006" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/0781aaa9-b092-4e26-8a1e-b6a3168db281">

As can be seen in the figure, the mesh is of adaptive type; this is because we have selected “Refinement” and “Mash smoothing” in “Mesh tool” before creating a mesh. 

Before proceeding with the forward problem, we need to select a script from the “Mesh tool”. At the top right of the mesh tool, we can select a script that best represents the problem we are interested in; in this case, we select the first one and then press "Run script".

<img width="401" alt="007" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/a1c9ab41-b76f-4b77-b8e8-e4ba3ad81479">

Now, a loading window will open, like when the mesh was created. Once the loading is complete, we can proceed with the forward problem. 

## Forward problem 
Now we can proceed with the forward problem. 
### Generate synthetic data
What we want to do is insert one or more electrical currents inside the model. To do this, we will not use the predefined synthetic sources on Zeffiro, but we'll load different ones by entering the following commands in the MATLAB command window: 

load scripts/data/SEP_synth_source_data.mat 

zef.synth_source_data = SEP_synth_source_data 

Now in Menu tool we select “Forward tools” and then “Find synthetic source”. 

<img width="726" alt="008" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/3005dcc8-4755-4c63-b672-913e3e4600c5">

Now the window “Find synthetic source” will open. 

On the left, we will find a series of synthetic sources. For this first example, we will select a single source, for instance the first one, Deep(14).  

Be sure to change the selection from “All sources” to “Selected sources”; otherwise, all the sources listed on the left side of the window will be considered. 

Before generating synthetic data, it is possible to visualize the position of the sources within the model by using the bottom “Plot source(s)”. Now the source can be displayed in the “Figure tool”.
To view the source, especially for the deeper ones, it is necessary to increase the transparency of the surface (“Transp. Sur.”). 

<img width="350" alt="010" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/1ccf6318-7f28-4cc0-a9ee-24db2de7f93a">
<img width="278" alt="009" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/36560ef8-33d7-4bcd-8ac8-fc175805607c">

At this point, to generate synthetic data, it is necessary to press “Generate time sequence” and “Create synthetic data” in this order in the window “Find synthetic source”. 

### Butterfly plot

Now we are ready to plot the butterfly plot: in the Menu Tool we select Forwards tools and then Butterfly plot; at this point, window “butterfly_plot” will open. We need to make sure that the "Sampling frequency (Hz)" is the same in both windows “Find synthetic source” and window “butterfly_plot”. 

<img width=26% alt="012" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/700a0019-8380-4aea-ad5f-2a5f3285104a">
<img width=40% alt="011" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/68327579-a5d3-4f13-b01b-72ecfc145264">

Now it’s important to open another “Figure tool” window, otherwise Zeffiro will plot a tow-dimensional graph on a three-dimensional one, consequently the butterfly plot won’t be displayed correctly. So, in “Menu tool” we select “Multi-tools” and then “figure tool”, we can also press Ctrl+5; so, a new “Figure tool” window will open, and now we con plot the butterfly plot by clicking “Plot” in window “butterfly_plot”. 

Now a graph like the one in the figure should be displayed. 

<img width="369" alt="013" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/c005f7a7-d45b-482c-9b51-2c23eb92fcd6">

It’s possible that the “Time interval start” needs to be changed in window “butterfly_plot”: if in this case we had set the start time to 0, a graph like the one below would have been obtained. It’s clear, therefore, that no neural activity was detected in this time window. Thus, it’s necessary to change the “Time interval start”.

<img width="369" alt="014" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/c8485347-f8ed-41af-ae2b-b5a58bcc3595">

## Inverse problem 

After generating the synthetic data, we can proceed to the inverse problem: reconstructing neural currents from measurements of the electromagnetic field present on the surface of the skull. 

 
In “Menu tool” we select “Inverse tools” and then “SESAME” which is the last item we will find. 

<img width="726" alt="015" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/9a33a3b3-735a-46a0-8cee-fc142a14e229">

Now the window “SESAME App” will open. 

In this window, we need to consider a few things: 
*  The first item we find is “Signal to noise ratio”; it refers to the signal-to-noise ratio estimation given to SESAME in decibels. Determining the ideal signal to noise ratio (SNR) for a specific dataset is not immediately evident due to the potential variety of noise sources. 
* The second item is “Sample size”; the ideal sample size is around 100. 
* “Sampling frequency (Hz)”; also in this case, this value should match what is found in the window “Find Synthetic Source”. 
*“Low-cut frequency (Hz)”; the default setting for the low-cut frequency is 30Hz. However, it should be adjusted to a value that is appropriate for the specific data processing in the task question. The choice of 30Hz comes from a reference in a textbook suggesting the use of a 30-3000Hz bandwidth for localizing peaks of somatosensory evoked responses (Aminoff’s Electrodiagnosis in Clinical Neurology), available at [trepo.tuni.fi/handle/10024/136311](https://trepo.tuni.fi/handle/10024/136311). However, setting the value to 0 for simulated data is the best choice. 
*“High-cut frequency (Hz)”; it sets the upper bound for the applied signal. 
*“Time interval start (s)”; it marks the beginning of the time interval from which the algorithm starts; it’s important to choose a start time when the signal isn’t just noise, otherwise, the algorithm won’t detect neural currents. To find the optimal start time, we can look at the butterfly plot when a field variation is recorded (simply click near the peak) and use the time indicated as “Time interval start”. 
*“Time window (s)”; it is the length of the time interval that is considered as a single time point; the data is averaged over the time window before a reconstruction is found. The default length is 0, i.e., that there is no averaging. 
*“Number of time steps”; it refers to the number of time points for which the brain activity is reconstructed (one reconstruction per time value). 
*“Time step (s)”; it is the time interval that the inverse routine jumps forward between the reconstructions. 

After these premises, we modify the algorithm parameters in a way that they are optimal, or nearly so, for our case. 

<img width="610" alt="016" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/d41387e4-5e74-45fd-ae82-b43f94e2f70c">

At this point, we can press “Start” in the window “SESAME App” to initiate the algorithm.

Once the algorithm has finished, we can view the result on the model by clicking “Plot source (s)”.  In this case as well, we need to pay attention to which window “Figure tool” we are viewing the reconstructed sources. If you haven't interacted with any windows, the last selected one will be the butterfly plot window. Therefore, you need to select the one with the brain model – for example, by slightly rotating the model or performing a similar action – and then proceed to plot the reconstructed sources. If you're unable to view them, the advice is to close the brain model window and open a new one, following the same steps as you did for the butterfly plot (Ctrl+5). Then, press “Visualize surfaces” in the window “Mesh visualization tool” to view the model's surface, click “Plot source (s)” in the window “Find Synthetic Source” to view the previously created synthetic source, and finally plot the reconstructed source.


<img width="390" alt="017bis" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/c6cd7b9b-aad2-4b4a-bc4c-a5044a714e9e">

Now we can see the synthetic source in green and the reconstructed source in black. In this case, it can be observed that the performed reconstruction is a good reconstruction, and this is due to the input of the correct parameters in the window “SESAME App” before executing the SESAME algorithm. 

To view the details of the reconstruction, we need to type the following command in the Command Window: 

zef.SESAME 

Below is a brief description of some attributes that can be found:
*data are the sensor measurements  
*sourspace are the head discretization coordinates 
*pmap is the posterior probability map 
*mod_sel is the posterior distribution on the number of dipoles  
*estimated_dipoles  are the source space grid points indices in which a source is estimated 
*Q_estimated are the intensity of the sources estimated in the final iteration 
*QV_estimated are the moments of the sources estimated in the final iteration 
*dipole_positions are the coordinates of the estimated dipoles 

## Example with two synthetic sources 

We will now see an example in which two synthetic sources are present.

We need to repeat all the steps of the example with a single source until the window “Find synthetic source” is opened, alternatively, if you have previously tried the example with a single source or encountered other scenarios using the multicompartment head model, you can directly open the window “Find synthetic source”. 

In the window “Find synthetic source” we will now select two synthetic sources by first choosing one and then, while holding down the Ctrl key, selecting the other. For example, let us choose the sources cortex(20) and deep(20).  

<img width=35% alt="022" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/2ea67bd7-bc53-4ae5-876b-5878d501841a">
<img width=39% alt="018" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/7559a83d-c04d-4536-bd91-034f7bf060a2">

It's important to always remember to switch from “All sources” to “Selected sources”. Then we need to click “Generate time sequence” and subsequently “Create synthetic data”. Just like in the previous case, to visualize the selected sources on the model, we need to click “Plot source(s)”. 

So, let us open a new window “Figure tool” to visualize the butterfly plot, always making sure that the “Sampling frequency (Hz)” is the same in both windows “Find synthetic source” and “butterfly_plot”. 

<img width="437" alt="019" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/fa28525b-0311-4ff1-9b9f-303a7b2b7f72">

In this case, we can see that the peak in the butterfly plot is around 0.125s. 

Consequently, we will set the parameters for the SESAME algorithm as follow: 

<img width="224" alt="021biss" src="https://github.com/sampsapursiainen/zeffiro_interface/assets/81352022/fa18fe5a-4735-470a-91d4-290e32097f0b">



## References
[[1]](https://iopscience.iop.org/article/10.1088/0266-5611/30/11/114020/meta)] Sommariva, Sara, and Alberto Sorrentino. "Sequential Monte Carlo samplers for semi-linear inverse problems and application to magnetoencephalography." Inverse Problems 30.11 (2014): 114020. 