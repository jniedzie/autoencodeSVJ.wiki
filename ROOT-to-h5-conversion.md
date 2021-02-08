## ROOT to h5 conversion

ROOT to h5 converter allows to translate events from ROOT files - both Delphes and PFnanoAOD, as well as (with some limited capacity) plain nanoAOD - to the h5 format which is used as an input for the Machine Learning algorithms. The code can be found in `rootToH5converter` directory.

### Installation

The converter is all in python, so no compilation is needed. However, there are some libraries that need to be installed, especially the Energy Flow Polynomials (EFPs) library and Uproot. In order to prepare the environment, run the following commands:

```
conda create -n ml python=3.6.12
conda activate ml
pip install awkward
pip install uproot
pip install energyflow --user

. /cvmfs/sft.cern.ch/lcg/app/releases/ROOT/6.22.02/x86_64-centos7-gcc48-opt/bin/thisroot.sh

```

Important: on lxplus conda may complain a bit about non-existing or unaccessible directories - patiently create these directories and change permissions as advised by conda. It should work.

### Preparing selections file

To run the converter, you will need a text file with a list of ROOT files and events selected in from each file. In case you are running with Delphes, this file can be produced using pre-selections module - read more about how to use it [here](https://github.com/jniedzie/autoencodeSVJ/wiki/Pre-selections).

Otherwise, if you just want to include all events, or pick a few manually, create a file that contains name of the ROOT file, followed by colon, followed by event numbers separated by spaces, e.g.:

```
myRootFile.root: 0 1 2 3 4 5 6 7 8 9
```

You can also have a look at example files in `rootToH5converter` directory (`test_selections*.txt`).

### Running

Before running, you will always need to activate conda environment and source ROOT:

```
conda activate ml
. /cvmfs/sft.cern.ch/lcg/app/releases/ROOT/6.22.02/x86_64-centos7-gcc48-opt/bin/thisroot.sh
```

Once you have the selections file ready, you can run the converter specifying path to the selections file:

```
python rootToH5.py -i my_selections.txt -o my_data.h5
```

To see other options, you can run `--help` command:

```
python rootToH5.py --help
usage: rootToH5.py [-h] -i INPUT_PATH [-o OUTPUT_PATH] [-c] [-m MAX_CONSTITUENTS] [-e EFP_BASIS_DEGREE]

Process some integers.

optional arguments:
  -h, --help            show this help message and exit
  -i INPUT_PATH, --input INPUT_PATH
                        path to text file with ROOT files' paths and selected events
  -o OUTPUT_PATH, --output OUTPUT_PATH
                        output file name (default: output.h5)
  -c, --constituents    If specified, jte constituents will be stored in the output file.
  -m MAX_CONSTITUENTS, --max_constituents MAX_CONSTITUENTS
                        Maximum number of constituents per jet to be stored (default: 100).
  -e EFP_BASIS_DEGREE, --efp_basis_degree EFP_BASIS_DEGREE
                        EFPs degree to be calculated and stored in the output file (default: not stored)
```


If everything goes fine, you should see events being processed and then your h5 file being produced.


