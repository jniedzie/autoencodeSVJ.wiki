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
