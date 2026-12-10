# This example requires the pycte interface installed 

Using this Jupyter Lab Notebooks and Binder you will have all required libraries/packages. This is just a demo and the work will be lost once you close your browser.

[![Binder](https://mybinder.org/badge_logo.svg)](https://mybinder.org/v2/gh/gemshub/xgems-jupyter/main?urlpath=lab/tree/how-to-use-xgems-examples.ipynb)  

Wait until the Jupyter Lab Notebook server starts (~1 min) then double click on this `CalciteDolomite_pycte` tutorial notebook.

More information on Jupyter Notebooks: [Jupyter Documentation](https://jupyter.readthedocs.io/en/latest/index.html)

## Run xGEMS locally on your computer

Run Jupyter Notebooks examples/tutorials on jupyter notebook/lab running locally on your computer. First checkout this repository or simply click on code download zip. 

### Install xgems

For this you first need to have [Miniforge](https://github.com/conda-forge/miniforge/releases) or [Miniconda](https://conda.io/miniconda.html) installed (follow the instructions on their websites).

In the Linux/MacOS terminal or Windows miniconda/miniforge command prompt or terminal change to the directory jupyter (that you cloned from this repository) and execute the following commands: 

```
conda env create -f environment.yml
conda activate xgems
``` 
First command will create the `xgems` conda environment congaing all the necessary libraries to run xGEMS and associated codes. The second command will activate the environment and your terminal line should show `xgems`.

### Start jupyter lab

To start jupyter lab in your terminal/command prompt navigate to the desired folder (preferably where you have the notebook files) and execute:

```
jupyter lab
``` 

## pycte - GEMS examples

 
