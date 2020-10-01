This page explain how to setup the environment to run the code with bare python scripts. This version of the framework is meant to be ran with Python 3, but some hints will be also given in case you want to run with Python 2.

1. Create conda environment:

```
conda create --name ml [python=2.7]
```

2. Activate newly created conda environment:

```
conda activate ml
```

3. Install additional packages:

```
conda install ipython keras
pip install h5py sklearn pandas numpy matplotlib prettytable theano
```

4. Test by running the default script:

```
python runAnalysis.py
```

* Running the code with python 2:
In Python 2, Keras had support for different backends. Make sure to use TensorFlow backend by setting this variable:

```
export KERAS_BACKEND=tensorflow
```





* Fixing autoencode module import issues with Python 2:

If you get import errors for the autoencode modules, replace lines starting with:

```
import autoencode.module.autoencodeSVJ.XXX
```

by:

```
import autoencodeSVJ.XXX
```


* Fixing matplotlib error:

In case you get an error like this:

```
RuntimeError: Python is not installed as a framework. The Mac OS X backend will not be able to function correctly if Python is not installed as a framework. See the Python documentation for more information on installing Python as a framework on Mac OS X. Please either reinstall Python as a framework, or try one of the other backends. If you are using (Ana)Conda please install python.app and replace the use of 'python' with 'pythonw'. See 'Working with Matplotlib on OSX' in the Matplotlib FAQ for more information.
```

run the following commands:

```
touch ~/.matplotlib/matplotlibrc
echo "backend: TkAgg" > ~/.matplotlib/matplotlibrc
```

