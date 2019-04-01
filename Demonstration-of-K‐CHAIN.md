A Jupyter Notebook provides an interactive demonstration of the different functionality and capabilities of the Knowledge-consistent hybrid AI networks (K-CHAIN). Specifically, the demonstration will cover the following aspects:

-  Setup of K-CHAIN
-  Building models:
    -  with physics models with simple equations provided as strings
    -  with physics models captured in TF-compatible python code, where the code itself was derived from extracted text
    -  with experimental data
    -  with default values of certain inputs
-  Visualizing models with TensorBoard  
-  Evaluating models during inference:
    -  agnostic to whether model was built as data-driven or physics-based
    -  with ability to use default values from model build and inform user about all default values used in the computation 
    -  with ability to inform user that key variables are missing to conduct inference

**Options for launching demonstration:**

1. Please use the link ([K-CHAIN Demo Notebook](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/blob/master/Notebooks/Demo%20for%20KCHAIN%20Services.ipynb)) to see the static version of the jupyter notebook on GitHub.

2. If you have AWS instance access (details given [here](https://github.com/GEGlobalResearch/DARPA-ASKE-TA1/wiki/Accessing-the-GE-ASKE-Demonstration-Environment-on-AWS)), then follow these instructions:
    -  Once on the AWS instance, in the terminal change directory to "/home/ubuntu/DARPA-ASKE/git/DARPA-ASKE-TA1/Notebooks/" with command: `cd DARPA-ASKE/git/DARPA-ASKE-TA1/Notebooks/`.
    -  Launch Jupyter Notebook from that folder with command `jupyter notebook`.
    -  Open the Notebook 'Demo for KCHAIN Services.ipynb' and then Enjoy!
 
3. Once you clone or download the repository from _Notebooks_ folder open _Demo for KCHAIN Services.ipynb_ in a jupyter notebook (relevant imports of tensorflow, requests, and connexion will be needed). 