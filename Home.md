Welcome to the autoencodeSVJ wiki!

This is a first attempt to document the repo in a consistent way.

---

* Main directory:
1. bdt_aucs.csv 

Table with AUC (Area Under Curve) for different r_inv and masses. Seems to be an output of some macro.

2. CITATIONS.md

Links to interesting papers with short comments on the main conclusions that can be useful for the implementation of this framework.      

3. default.sh

This seems to setup and build autoencode module.

4. driver.py

Script that allows to apply selections and convert input ROOT files to h5 format. To see general driver behavior, run python driver.py -h using any old python installation. Options:

select: select events from a delphes root file, use -h for more info

convert: convert selections into h5 files (trainable data)

5. newplots.ipynb

Script that allows to plot AUC plots (2D, distributions as a function of r_inv or Z' mass). It also plots distributions of input variables for QCD and signals + reconstructions. Finally, it plots reconstruction error and ROC curves.

6. plotAUC.py

Another plotting macro for AUC. This one requires JSON file as an input (which doesn't seem to be present in the repo).

7. plots.ipynb

This is probably and old plotting macro that was replaced by new plots.ipynb. Most likely it can be removed.

8. README.md

The main readme file of the repo.

9. test.ipynb

Script that loads/downloads events and performs training of a basic autoencoder.


---
-> [autoencode](https://github.com/jniedzie/autoencodeSVJ/wiki/autoencode-module)

---
-> conversion

* h5converted.py

Converts data to Energy Flow Polynomials (EPFs) using the energyflow module.


* setup.sh

Sets the environment (including DELPHES) and imports energyflow module (or installs it if needed).


---
-> data

Directory empty. Maybe this is where downloaded data is cached - to be seen.

---
-> plot
* compare.cpp

This just draws a comparison of plots in two input files. I don't think we need to keep this in the repo.

* plot.cpp

Simple plotting macro for jet pt and n leptons. This I think we can also delete.

* plot.py

Entry point to plotting macros. I don't think we need it neither.

---
-> selection

* setup.sh

Sets up CMSSW.


* SVJselection.py

Empty file -> to be removed.

* bin

Directory containing code to pre-select events for the analysis (can be added to CMSSW?).



---
