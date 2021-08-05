1. Preparation of mt plots

First we need to prepare a ROOT file containing mt histograms for background and signals, categorized by number of semi-visible jets (0, 1 or 2).

For that we have to set some threshold to mark jet as semi-visible in the config file:

```python
svj_jet_cut = 0.04
```

Then just run the script that produces this ROOT file:

```
python produceMtPlots.py -c ../configs/ae_default.py
```

The file will be created in the directory specified for plots in the config file.


2. Plotting the limits

In order to simplify preparation of limit plots, all commands that need to be run were collected in one script. Simply call:

```
python getLimits.py
```

This script will create data cards, copy them (together with the ROOT file with histograms) to lxplus node, run combine, copy results back to your local machine, extract limits from combine logs and create brazil plots.

In order for this to work, you need to make sure that:

* you have CMSSW (I was using version 10_2_13) installed on lxplus,
* you have the repo cloned also on lxplus,
* update all paths in the `getLimits.py` script





