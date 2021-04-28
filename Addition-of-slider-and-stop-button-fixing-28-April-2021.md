The slider enables to move from a frame to another while a reconstruction has been loaded. 
Besides, the stop button wasn't working while the animation was running. To fix that, the FPS was decreased and callback function of the button was modified.

- modified zef_visualize_surface.m : Added lines to reset the stop and pause button when animation ends
- modified zeffiro_interface_figure_tool.m : 
 * Addition of the slider 
 * The pause and stop button had their states determined by a single variable. Their class was changed from 'pushbutton' to 'togglebutton' to enable their state to be determined by an inner attribute
 * The attribute zef.stop_movie is now determined by the state of the button

- modified plot_meshes.m : fps was decreased and a line was added to have the position of the slider coherent with the frame displayed. 

- creation of callback functions (previously declared inside zeffiro_interface_figure_tool.m):
 * zef_callbackpause.m , for the pause button
 * zef_callbackpause.m , for the stop button
 * zef_sliddingcallback.m , for the slider

Note : Do not use the slider while paused. The slider call the same function which is used for the animation. If the slider is used, this may trigger an error.

Contact : theo.farenc@centrale-marseille.fr