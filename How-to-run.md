The compilation gives an executable `shell` in the `growth_SM2018/bin` directory. This executable is the main simulation tool.

## Setup
To run, typically my workflow is as follows:
1.  create a new directory somewhere (I typically use `growth_SM2018/run/RUNNAME`) where `RUNNAME` is some identifier of the case you're about to run.
2.  copy the executable `shell` into that directory
3.  run the copied executable (see next section)

## Running a simulation
The communication between the user and the program happens at runtime through command-line arguments. If you just type

`./shell`

the solver will tell you that you need to specify a testcase. The testcases are all chosen inside [src/simulations/main.cpp](https://github.com/wimvanrees/growth_SM2018/blob/master/src/simulations/main.cpp) using the `-sim` argument: check that file to see ho\
w it's done. Specifically, you can try running

`./shell -sim monolayer_growth`

which will make sure that control moves to the code in [Sim_Monolayer_Growth](https://github.com/wimvanrees/growth_SM2018/blob/master/src/simulations/Sim_Monolayer_Growth.cpp). You can check that file and notice that in the `run` method, it wants you to speci\
fy a specific testcase out of all the testcases implemented in that file. So you can run `./shell -sim monolayer_growth -case basic_disk` to run a simulation of a growing disk, as implemented in the function `run_basic_disk` in `Sim_MonolayerGrowth`. Inside t\
hat function you can look at the arguments again, to see how you can modify the testcase to your liking by changing the disk dimensions, growth pattern, thickness, material properties,, etc. So your final command might look something like (for example)

`./shell -case basic_disk -growthcase ortho -h 0.01 -innerR 0.05 -res 512 -s1 0.05 -s2 0.05`

which sets custom values for the growth profile (orthotropic with growth factors 0.05 in radial dimension, 0.0 in azimuthal), thickness, inner radius (i.e. disk is transformed to annulus), and resolution.

For every testcase, therefore, it's important to look through the code and see what options are possible. The syntax is, for example, `const Real thickness = parser.parse<Real>("-h", 0.01);`. This means the variable `thickness` is set to the argument coming a\
fter "-h" in the command lines, parsed as a floating point number. In this case, the value `0.01` is substituted as a default value in case the command line argument "-h" is not specified. A separate form of parsing exists, which would look like `const Real t\
hickness = parser.parse<Real>("-h");`. In this case no default value is specified, and the simulation will abort if "-h" is not specified on the command line.

After running a simulation, you should see a file `argumentparser.log` inside the run directory. This file contains all the arguments that have been parsed, either as specified by the user or those that were given default values in the code.

## Interpreting the output
The specific output will differ per testcase. In most cases, however, the deformed structure is provided as an output. This is given as a triangulated surface in three-dimensional space, in the form of a VTK file with extension  .vtp. This file can be read in\
 a range of visualization softwares, but I typically use [Paraview](https://www.paraview.org/), which is free and cross-platform. For some simulation cases, I also report specific data such as computed displacements at special points; this can be found in the\
 code for each simulation case.

## Troubleshooting
* If the simulation takes too long to run, try changing the resolution of the triangle mesh discretization. Most of the times, this can be set through the `-res` argument - be sure to look in the code of the testcase you're trying to run what this means. It s\
ometimes is an integer specifying the number of points along the boundary (so that higher numbers mean more triangles), or sometimes it's a floating point number (<<1) specifying the relative target area of each triangle compared to the area of the structure \
(so that lower numberse mean more triangles).
* If you see the message `Linesearch is failed !` this is not necessarily cause for panic. I run my energy minimization through the quasi-newton algorithm L-BFGS. To determine convergence, I typically run with target residuals set to machine precision. Someti\
mes the algorithm is converged, but due to floating-point roundoff errors and/or large dimensional numbers in the problem description, the residual is still larger than machine precision. Typically each simulation writes a file `***_diagnostics.dat` with *** \
some prefix. In that file you'll see the result of the minimizations performed, in terms of number of iterations, number of function evaluations, function value (i.e. the energy), and sum of squares of the gradient (i.e a measure of the convergence). You'll n\
eed to judge based on these numbers (specifically the last two columns) whether the simulation is converged or not.
