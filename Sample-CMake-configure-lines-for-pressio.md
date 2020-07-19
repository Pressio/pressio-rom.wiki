Sample configure line for configuring `pressio` with both unit and regression tests with gtest and eigen enabled (provided you already have gtest and eigen):
```bash
cmake \
-D CMAKE_BUILD_TYPE:STRING=Debug \
-D CMAKE_VERBOSE_MAKEFILE:BOOL=TRUE \
-D CMAKE_C_COMPILER:FILEPATH=<your-c-compiler-wrapper> \
-D CMAKE_CXX_COMPILER:FILEPATH=<your-cxx-compiler-wrapper> \
-D PRESSIO_ENABLE_TESTS:BOOL=ON \
\
-D PRESSIO_ENABLE_TPL_EIGEN=ON \
-D EIGEN_INCLUDE_DIR=<where-your-eigen-is> \
-D GTEST_ROOT=<root-of-your-gtest> \
\
-D PRESSIO_ENABLE_DEBUG_PRINT=ON \
-D CMAKE_INSTALL_PREFIX:PATH=<where-you-want-to-install-pressio> \
<where-your-pressio-source-is>
```

Sample configure line for configuring `pressio` with both unit and regression tests with mpi, trilinos, gtest and eigen enabled (provided you already have mpi, trilinos, gtest and eigen):
```bash
cmake \
-D CMAKE_BUILD_TYPE:STRING=Debug \
-D CMAKE_VERBOSE_MAKEFILE:BOOL=TRUE \
-D PRESSIO_ENABLE_TPL_MPI:BOOL=ON \
-D CMAKE_C_COMPILER:FILEPATH=<your-mpi-c-compiler-wrapper> \
-D CMAKE_CXX_COMPILER:FILEPATH=<your-mpi-cxx-compiler-wrapper> \
-D MPI_Fortran_COMPILER:FILEPATH=<your-mpi-fortran-compiler-wrapper> \
-D PRESSIO_ENABLE_TESTS:BOOL=ON \
\
-D PRESSIO_ENABLE_TPL_BLAS=ON \
-D BLAS_DIR=<where-your-blas-is> \ 
\
-D PRESSIO_ENABLE_TPL_LAPACK=ON \
-D LAPACK_DIR=<where-your-lapack-is> \
\
-D PRESSIO_ENABLE_TPL_EIGEN=ON \
-D EIGEN_INCLUDE_DIR=<where-your-eigen-is> \
-D GTEST_ROOT=<root-of-your-gtest> \
\
-D PRESSIO_ENABLE_TPL_TRILINOS=ON \
-D TRILINOS_INC_DIR=<where-your-trilinos-include-is> \
-D TRILINOS_LIB_DIR=<where-your-trilinos-lib-is> \
-D PRESSIO_ENABLE_TPL_KOKKOS=ON \
\
-D PRESSIO_ENABLE_DEBUG_PRINT=ON \
\
-D CMAKE_INSTALL_PREFIX:PATH=<where-you-want-to-install-pressio> \
<where-your-pressio-source-is>
```

