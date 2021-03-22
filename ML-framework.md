The ML framework allows to train different NN architectures, evaluate them and plot performance plots. The code is located in "training" directory. Before running any code in this directory, you'll need to create a conda environment with python 3 and install several modules.

TODO: list modules or link to the common conda env.


### Training

Training is done in `train.py` script. You should run it providing path to the config, but in the python style - with dots instead of slashes and without .py at the end of the name:

```bash
python train.py -c configs.autoencoderDefaultConfig
```

### Producing AUC's

After the training is done, you should produce files containing areas under ROC curves (AUC's) for different signals. What is important here is the structure of directories containing signal samples - you have to follow this convention:

```bash
1500GeV_0.15/base_3/sample.h5
1500GeV_0.30/base_3/sample.h5
1500GeV_0.45/base_3/sample.h5
1500GeV_0.60/base_3/sample.h5
1500GeV_0.75/base_3/sample.h5
2000GeV_0.15/base_3/sample.h5
...
```

so files for each sample should be stored in a separate directory, which contains mass and r_inv of the sample, then inside of this directory there is another one specifying EFP base.

**TODO: this is quite stupid - we should think of a better way to do that.**


Then, when the directories structure is set, you run `produceMissingAucs.py` providing path to the config (same as during the training):
```bash
python produceMissingAucs.py -c configs.autoencoderDefaultConfig
```


### Plotting and analyzing results

In the ML framework directory, you will find a few scripts that can visualize training results. They all take the same config path as an argument. Here is a list of commands that may be useful:

```bash
# Produces a table with AUC's for different signals
python drawAUCtable.py -c configs.autoencoderDefaultConfig

# Draws ROC curves for different signals (you may want to modify masses and r_invs inside of the script)
python drawROCcurves.py -c configs.autoencoderDefaultConfig

# Draws comparison of input and reconstructed variables distributions 
# (you may want to modify masses and r_invs inside of the script)
python drawReconstructedVariables.py -c configs.autoencoderDefaultConfig

# Draws reconstruction loss for background and signals 
# (you may want to modify masses and r_invs inside of the script)
python drawReconstructionLoss.py -c configs.autoencoderDefaultConfig

# Prepares histograms for the statistical analysis 
# (you may want to modify masses and r_invs inside of the script)
python produceMtPlots.py -c configs.autoencoderDefaultConfig

```



