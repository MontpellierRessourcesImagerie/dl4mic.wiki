# Prerequisites

You must have [Fiji](https://imagej.net/Fiji/Downloads) and [anaconda](https://www.anaconda.com/products/individual) or [miniconda](https://docs.conda.io/en/latest/miniconda.html) installed. If you do not already have a conda installed, I recommend miniconda. 
On windows make sure that the system variables for anaconda are set as described [here](https://medium.com/@GalarnykMichael/install-python-on-windows-anaconda-c63c7c3d1444). It must be possible to run conda from a cmd-window. For miniconda, select the option to set the system variables during the installation.

# Installation

1. Download the zip-file of the [latest release](https://github.com/MontpellierRessourcesImagerie/dl4mic/releases/latest). 
1. Unpack the folders ``macros`` and ``dl4mic`` into the base-folder of your Fiji installation.
1. Start Fiji and select the ``DL4Mic_Toolset``.
1. From the parameter-menu-button (the one with a gear-icon) select ``install deep-lerning env.``. This will create a conda environment containing the python packages needed to use dl4mic.
