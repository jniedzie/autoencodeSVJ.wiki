The ML framework allows to train different NN architectures, evaluate them and plot performance plots. The code is located in "training" directory. Before running any code in this directory, you'll need to create a conda environment with python 3 and install several modules.

TODO: list modules or link to the common conda env.

### Training

First, edit `train.py` script in case you want to train the auto-encoder for SV jets. Otherwise, probably the best would be to copy this script and modify for your application.

Training will create output files containing trained model, as well as training summary, values of losses after each epoch etc. In order to store them, set the following paths:

```
output_path = "trainingResults/"
summary_path = output_path+"summary/"
results_path = output_path+"trainingRuns/"
```


Next, specify which h5 files should be used for training:

```
qcd_path = "../../data/backgrounds/qcd/h5_qcd/*.h5"
```


Then, you can specify training parameters:

```
training_params = {
    'batch_size': 32,
    'loss': 'mse',
    'optimizer': 'adam',
    'epochs': 200,
    'learning_rate': 0.00051,
    'es_patience': 12,
    'lr_patience': 9,
    'lr_factor': 0.5
}

target_dim = 8
```

as well as number of models to be trained:

```
n_models = 100
```

Finally, uncomment the scaler you want to use, together with it's arguments (it was verified that the best one is the "StandardScaler":


```
norm_type="StandardScaler"
norm_args = {"with_mean"    : True,
             "copy"         : True,
             "with_std"     : True,
             }
```

Once this is done, you can just run the training:

```
python train.py
```

### Producing AUC's

After the training is done, you should produce files containing areas under ROC curves (AUC's) for different signals. What is important here is the structure of directories containing signal samples - you have to follow this convention:

```
1500GeV_0.15/base_3/sample.h5
1500GeV_0.30/base_3/sample.h5
1500GeV_0.45/base_3/sample.h5
1500GeV_0.60/base_3/sample.h5
1500GeV_0.75/base_3/sample.h5
2000GeV_0.15/base_3/sample.h5
...
```

so files for each sample should be stored in a separate directory, which contains mass and r_inv of the sample, then inside of this directory there is another one specifying EFP base.

TODO: this is quite stupid - we should think of a better way to do that.


Then, when the directories structure is set, you can modify `produceMissingAucs.py` providing path to training summary files (same as during the training) and path to signal samples:

```
summary_path = "trainingResults/summary/"
input_path = "../../data/training_data/all_signals/*/base_3/*.h5"
```

Next, specify the output path:

```
AUCs_path = "trainingResults/aucs/"
```

and run:

```
python produceMissingAucs.py
```





