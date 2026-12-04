# APPM3310Fall26ProjectCG
Project code for Conjugate Gradient Method in Matrix Methods class (APPM 3310) in Fall of 2026 semester. This code is intended to be run in Matlab, and the repository should contain all relevant files, as well as recent outputs.

Please import all files to Matlab environment. 

MMProjectBase.m is a dependency included in the other scripts, and the file is ran automatically as necessary. It imports the matrix of data, and sets some common variables.

MMPRojectPlot.m runs the plotting, which includes the comparison centrality method built into Matlab.

MMProjectTiming.m runs a script similar to MMPRojectPlot.m , but only includes the centrality, and commented-out a few lines for a loop that runs the built in script for timing the functions. They are commented out for safety, as the nTimes variable, which is the amount of loops it does, is set to 10^6 like in the report, and should be used with intentionality depending on the device. As in the report it took Matlab's server hardware 6 minutes to evaluate finish this loop.

MMProjectCG.m runs the algorithm explored within the report. This also has commented-out code, which like MMProjectTiming.m's timing code (mentioned above, please read) should be reinstated intentionally, as depending on the device it will be about 4 times more computing strain, or about 24 minutes to evaluate on Matlab's server hardware.
