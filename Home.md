This code implements the methodology and algorithms to simulate growing plates and shells, as simulated by the 2018 Soft Matter paper "Shape of phytomimetic printed layers"

The code consists of three parts:
* a library that contains all the common methods and classes (`src/libshell`)
* an executable that implements different simulation cases (`src/simulations`)
* a set of test functions to test basic parts of the library (`test/testshell`)

Please see the following two pages for instructions on compiling and running the code:
* [compiling](how-to-compile)
* [running](how-to-run)

For reproducing the results in the paper, we provide the shell scripts in the `scripts/` folder of the repository that have all the settings for those specific cases. The script `scripts/run_all_4dprinting_testcases.sh` rely on the printpath files in the `printpaths/` folder.