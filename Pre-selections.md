## Pre-selections

This part of the repo allows to apply some pre-selections to events stored in Delphes ROOT files. As a result one obtains a txt file with list of ROOT files and corresponding event numbers for events passing selections.

In the future, this module is going to be extended to handle PFnanoAOD as well, or merged with another tool based on RDataFrames of Coffea.

### Installation

In `preselections' directory, if on lxplus - setup the environment:

```
. setenv.sh
```

Then, run cmake to configure and create makefile:

```
cmake .
```

and then compile with:

```
make
```

If everything goes well, you should now have an executable called `SVJselection`.

### Running

In order to run preselections code, you need to create a txt file containing list of input files. An example file is provided in the repo (`preselections/input_file_list.txt`). Once this is done, run application as follows:

```
./SVJselection input_file_list.txt QCD results/ 0 1000
```

where first argument is a path to the input file list, second one is the name of the sample which is used as a prefix for the output files, followed by the output path in which results will be stored. The last two arguments specify first and last event number to analyze.

### Running on Condor

As usually one works with a large number of samples, it's easier to apply selections to all of them simultaneously using HTCondor. The submission script is provided: "runSelections.sub" which will call the bash script "runSelections.sh". By default it will run on all SVJ samples - in case you want to run on a single sample, add some more samples, modify paths etc., you will need to modify runSelections.sub and/or runSelections.sh.

Before submitting jobs, make sure that you have directories for the condor output:

```
mkdir log output error
```

Then submit jobs with:

```
condor_submit runSelections.sub
```

You can monitor progress of the jobs with `condor_q`. After the jobs are finished, you should see output and errors in the corresponding directories, and results of the selections in "results" directory.

### Modifying

In case you want to change values or logic of the cuts, you need to do that directly in the source file. Open `SVJselection.cpp` - values of the cuts are listed on the top, while logic is implemented in the main function. After applying modifications, remember to re-compile with `make`!





