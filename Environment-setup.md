This page details how to setup a `conda` virtual environment with the necessary packages to run Python scripts in this repo.

### Install `conda`
We recommend creating a virtual environment. `conda` is already installed on `lxplus` machines, but this is not the case at `t3ui01.psi.ch`         
If you need to install `conda`, go to https://conda.io/projects/conda/en/latest/user-guide/install/linux.html#installing-on-linux and follow instructions there. At PSI T3, because your home has limited storage, you can install `conda` in `/work/<username>/anaconda3`.

### Create virtual environment
You can copy the following bash script and **source** it:
```bash
prefix=<path_to_where_you_want_to_install_the_virtual_env>

# Python 3.8 needed (at least it does not work with 3.6) for tensorflow 2
echo -e "\n=== Create Python 3.8 environment ==="
echo "Location: ${prefix}"
conda create --prefix ${prefix} python=3.8

echo -e "\n=== Activate ${prefix} ==="
conda activate ${prefix}

# For rootToH5converter / reading ROOT files
echo -e "\n=== Installing awkward ==="
conda install -c conda-forge awkward
echo -e "\n=== Installing uproot ==="
conda install -c conda-forge uproot
# In case you need uproot3 for some other applications
#echo -e "\n=== Installing uproot3 ==="
#conda install -c conda-forge uproot3

# For the ML framework
echo -e "\n=== Installing scikit-learn ==="
conda install -c anaconda scikit-learn
echo -e "\n=== Installing pandas ==="
conda install -c anaconda pandas
echo -e "\n=== Installing matplotlib ==="
conda install -c conda-forge matplotlib
echo -e "\n=== Installing seaborn ==="
conda install -c anaconda seaborn
echo -e "\n=== Installing tensorflow ==="
echo "Check tensorflow version! Tenserflow 2 needed!"
conda install -c conda-forge tensorflow
echo -e "\n=== Installing keras ==="
conda install -c conda-forge keras

# For rootToH5converter
echo -e "\n=== Installing energyflow ==="
pip install energyflow
echo -e "\n=== Installing ROOT ==="
conda install -c conda-forge root
```
Important: on `lxplus` `conda` may complain a bit about non-existing or unaccessible directories - patiently create these directories and change permissions as advised by `conda`. It should work.