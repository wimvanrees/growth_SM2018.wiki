The code has been successfully compiled and run on Mac and Linux. To compile the executable, there are a couple of things you will need handy before.

* a C++ compiler that supports C++11 - I have used the GNU compiler successfully
* the cmake build system : [cmake](https://cmake.org/)
* the VTK library, version 6 or higher: [VTK](https://www.vtk.org/)
* the Intel Threading Building Blocks library : [TBB](https://www.threadingbuildingblocks.org/)

On Mac, you can the first four through the [homebrew](https://brew.sh/) package manager - on Linux, for the main distributions, through their native package manager (eg APT). 

Once you have these, there are a few more steps. First clone the repository using the command

`git clone https://github.com/wimvanrees/growth_SM2018.git`

After that, we need to install [HLBFGS](https://xueyuhanlang.github.io/software/HLBFGS/). This is an open-source hybrid L-BFGS implementation, however we have changed a few things in their source files to provide a better interface with our code. Their open-source license is unclear so I could not directly include the modified sources with my repository. Therefore, the procedure for installing HLBFGS is as follows:
* Download [HLBFGS](https://xueyuhanlang.github.io/software/HLBFGS/)
* Unzip the source files in the directory `growth_SM2018/external/HLBFGS/`
* Change your working directory to this `growth_SM2018/external/HLBFGS` directory by `cd`-ing into it
* Once you're in that directory, you can apply the patch by typing `patch -s -p0 < ../hlbfgs.patch` 

After this is done, you can go into the main `growth_SM2018` folder and do the following:
* `mkdir build_cmake`
* `cd build_cmake`
* `cmake .. -DCMAKE_C_COMPILER=gcc -DCMAKE_CXX_COMPILER=g++ -DCMAKE_BUILD_TYPE=Release ..` (here you can replace gcc and g++ with your own compilers)
* `make -j`

In the middle step, cmake will attempt to find your installations of VTK and TBB, and give an error if they can not be found. In addition, cmake will download and compile the following external libraries on which the code relies:
* [Eigen3](http://eigen.tuxfamily.org/index.php?title=Main_Page)
* [libigl](http://libigl.github.io/libigl/)
* [triangle](https://www.cs.cmu.edu/~quake/triangle.html) -- but we use the LIBIGL repository to download the source if needed
* [Gtest](https://github.com/google/googletest)

All of these are required, if something goes wrong then the building will be stopped. 

Finally, cmake will look for the following (optional) libraries:
* [GSL](https://www.gnu.org/software/gsl/)
* [Doxygen](http://www.doxygen.org/)

If cmake finishes the build correctly, you can go ahead with the third command `make -j` to actually compile the code. The compilation will produce
* a library `lib/libshell` that contains all the basic structures and operators
* an executable `bin/testshell` that contains a couple of tests on the different operators
* an executable `bin/shell` that contains all the currently defined simulation cases

The latter is the one where all of the interesting stuff happens; find more [here](how-to-run).