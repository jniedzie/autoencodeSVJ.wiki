The `autoencode` directory contains setup and build scripts that prepare the module (python scripts in `module` directory), as well as two directories with the main executables: `scripts` and `notebooks`.

`autoencodeSVJ` is a helper module, whose components can be used in python code analyses. A few current examples of such analyses are given in the `notebooks` directory.

The environment used for training is python 2.7.*, with keras/tensorflow. On lxplus or any tier 3 server you might use the provided setup.sh.

In order to run Jupyter notebooks from `notebooks` directory, follow the [instructions here](https://github.com/jniedzie/autoencodeSVJ/wiki/Environment-setup-(old)).

---
### Description of notebooks

* **test.ipynb**

This notebooks allows to verify that all imports work, perform some example autoencoder training and plot basic plots (input variable distributions for signal and background, corresponding reconstructed distributions, as well as ROC curves). Keep in mind to set correct input paths for the signal and background samples.



