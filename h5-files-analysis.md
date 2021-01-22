## h5 files analysis

The `analysis/h5analysis` directory contains code that can be used to parse h5 files from C++ code and create plots of variables stored in those files. This requires to install HDF5 libraries - 

### h5 libraries installation

On macOS, you can install h5 libraries with:

```
brew install hdf5
```

On other platforms, go to the [HDF website](https://portal.hdfgroup.org/display/support/Downloads), download the software and follow instructions to install libraries.

### h5 parser compilation

Once h5 libraries are installed, compile the application with (you should put correct paths to the h5 libraries/includes):

```
g++ h5parser.cpp -o h5parser `root-config --libs` `root-config --cflags` -I/usr/local/Cellar/hdf5/1.12.0_1/include/ -L/usr/local/Cellar/hdf5/1.12.0_1/lib/ -lhdf5_cpp -lhdf5
```
