## ROOT to h5 conversion

ROOT to h5 converter allows to translate events from ROOT files - both Delphes and PFnanoAOD, as well as (with some limited capacity) plain nanoAOD - to the h5 format which is used as an input for the Machine Learning algorithms. The code can be found in `rootToH5converter` directory.

### Installation

The converter is all in python, so no compilation is needed. However, there are some libraries that need to be installed, especially the Energy Flow Polynomials (EFPs) library. In order to prepare the environment, run the setup script:

```
./setup.sh
```

### Running

To run the converter, you will need a text file with a list of ROOT files and events selected in from each file. In case you are running with Delphes, this file can be produced using pre-selections module - read more about how to use it [here](https://github.com/jniedzie/autoencodeSVJ/wiki/Pre-selections).

Otherwise, if you just want to include all events, or pick a few manually, create a file that contains name of the ROOT file, followed by colon, followed by event numbers separated by spaces, e.g.:

```
myRootFile.root: 0 1 2 3 4 5 6 7 8 9
```

You can also have a look at example files in `rootToH5converter` directory (`test_selections*.txt`).

Once you have the selections file ready, open rootToH5.py and edit these two variables:

```
input_path = "my_selections.txt"
output_path = "my_output.h5"
```

pointing to your selections file and desired output file name. Finally, run simply with:

```
python rootToH5.py
```




