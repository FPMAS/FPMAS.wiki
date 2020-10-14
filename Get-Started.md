# Get Started

This tutorial contains instructions about how to set up a basic and minimalist
FPMAS Multi-Agent model.

An example [GitHub project template](https://docs.github.com/en/free-pro-team@latest/github/creating-cloning-and-archiving-repositories/creating-a-repository-from-a-template#creating-a-repository-from-a-template) a minimalist FPMAS set up is available in the [fpmas-project-template](https://github.com/FPMAS/fpmas-project-template) repository.

## Project set up
### CMake set up

First, create a project directory. We will use `fpmas-get-started` is this
tutorial.

Then, initiates an `fpmas-get-started/CMakeLists.txt` file :
```cmake
cmake_minimum_required(VERSION 3.10)

project(fpmas-get-started)

find_package(MPI REQUIRED)
```

Also create `fpmas-get-started/include` and `fpmas-get-started/src`
directories.

### Project initialization

Create an `src/main.cpp` file :
```cpp
#include "fpmas.h"

int main(int argc, char** argv) {
	fpmas::init(argc, argv);

	fpmas::finalize();
}
```
then define an executable in `CMakeLists.txt` and link it to the required
libraries :
```cmake
cmake_minimum_required(VERSION 3.10)

project(fpmas-get-started)

add_executable(fpmas-get-started src/main.cpp)

target_link_libraries(fpmas-get-started PUBLIC fpmas MPI::MPI_CXX zoltan)
```

### Build and run the project

Create an `fpmas-get-started/build` directory.
Then run :
```
cd fpmas-get-started/build
cmake ..
cmake --build .
```
Once built, you can run the project using the `mpiexec` (or `mpirun`) command.
The `-n` parameter is used to specify the number of cores on which you program
will be run. See the `mpiexec` manual for more options.
```
mpiexec -n 4 ./fpmas-get-started
```

# Next Step

The [[Distributed Graph]] section explains low-level graph features with
working examples.
If you only want to design agent models, you can go directly to the [[Agent
Model]] section.
