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


2. Creating data-cards


In order to prepare data-cards, you need to login to lxplus, install CMSSW (I was using version 10_2_13) and source the environment (`cmsenv`). Then, you can run:

```
python createDatacards.py -i stat_hists.root -d output_path -m hist -c all 
```


