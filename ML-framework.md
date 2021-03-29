The ML framework allows to train different NN architectures, evaluate them and plot performance plots. The code is located in "training" directory. Before running any code in this directory, you'll need to create a conda environment with python 3 and install several modules. Refer to instructions in [Environment setup](https://github.com/jniedzie/autoencodeSVJ/wiki/Environment-setup).

### Preparing input data

Before any training can be done, you need to prepare the input data - follow instructions in [Input data structure](https://github.com/jniedzie/autoencodeSVJ/wiki/Input-data-structure).

### Preparing config file

Next step is to prepare the config file - instructions on how to do that: [Preparing config file](https://github.com/jniedzie/autoencodeSVJ/wiki/Preparing-config-file)

### Training

Training is done in `train.py` script. You should run it providing path to the config:

```bash
python train.py -c config/ae_default.py
```

### Producing AUC's

After the training is done, you should produce files containing areas under ROC curves (AUC's) for different signals. You can run `produceMissingAucs.py` providing path to the config (same as during the training):

```bash
python produceMissingAucs.py -c configs/ae_default.py
```

### Plotting and analyzing results

In the ML framework directory, you will find a few scripts that can visualize training results. They all take the same config path as an argument. Here is a list of commands that may be useful:

```bash
# Produces a table with AUC's for different signals
python drawAUCtable.py -c configs/ae_default.py

# Draws ROC curves for different signals (you may want to modify masses and r_invs inside of the script)
python drawROCcurves.py -c configs/ae_default.py

# Draws comparison of input and reconstructed variables distributions 
# (you may want to modify masses and r_invs inside of the script)
python drawReconstructedVariables.py -c configs/ae_default.py

# Draws reconstruction loss for background and signals 
# (you may want to modify masses and r_invs inside of the script)
python drawReconstructionLoss.py -c configs/ae_default.py

# Prepares histograms for the statistical analysis 
# (you may want to modify masses and r_invs inside of the script)
python produceMtPlots.py -c configs/ae_default.py

```

### Adding new architecture to the framework

In case you want to extend the ML framework adding a new architecture, follow instructions here:
* [Implementing new Trainer class](https://github.com/jniedzie/autoencodeSVJ/wiki/Creating-new-Trainer-class)
* Implementing new Evaluator class (documentation missing)

