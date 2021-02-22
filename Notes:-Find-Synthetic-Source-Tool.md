Instructions for Find Synthetic Source Tool

For creating a time series, the value table has the following parameters: 
- Sampling frequency - resiprocal of time step. In practice, this value should be the same for every source. Thereby, I made it so that if you change the value for one synthetic source, it will change for every one of them simultaneously.
- Peak Times - This parameter tells, when Gaussian envelope reach its maximum. One can put multiple values here with same kind of syntaxing that is used with older version of the interface.
- Pulse amplitudes - Maximum values of Gaussian envelopes, I recommend to use a value between -1 and 1, because the time sequence will be eventually multipled with amplitude of the source. 
- Pulse length - Width of the envelopes.
- Oscillation frequency - Every envelope is multipled with the cosine function that has own oscillation over time.
- Oscillation phase - This value is in radians. One can use input syntax pi, pi/2 if wanted.
- Length (visual) - This has the same meaning than before but now one can set a different value for every source
- Color (visual) - One can also choose a different color for every source.
Note that there should be the same amount of values in Peak times, Pulse amplitudes, Pulse lenght, Oscillation frequency and Oscillation phase.

By pressing the Generate time sequence button, the script creates the time_sequence and time_variable fields in the zef structure. time_sequence contains sequences itself and time_variable contains the corresponding time values. If one wants to look the series, they can be plotted as the following:
plot(zef.time_variable,zef.time_sequence(1,:))

If one uses an alredy existing file with this. It will search if zef has parameters for synthetic sources and covert them to the form that the app uses. 