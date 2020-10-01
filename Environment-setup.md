This page explain how to setup the environment to run the code with bare python scripts. This version of the framework is meant to be ran with Python 3, but some hints will be also given in case you want to run with Python 2.

1. Create conda environment:

```
conda create --name ml [python=2.7]
```

2. Install additional packages:

```
conda install ipython
pip install h5py sklearn pandas numpy matplotlib prettytable
```

* Fixing matplotlib error:

In case you get an error like this:

```
```

run the following commands:

```
touch ~/.matplotlib/matplotlibrc
echo "backend: TkAgg" > ~/.matplotlib/matplotlibrc
```

