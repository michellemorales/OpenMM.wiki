These instructions were tested on a Mac running macOS Sierra Version 10.12.4. 

## Prerequisites
In order to run OpenMM, you'll need to install [Python 2.7](https://www.python.org/downloads/) (Python 3 support is not available yet) and the following Python modules:

* numpy (package for scientific computing): `pip install numpy`
* pandas (package for data analysis): `pip install pandas`
* glob (package for handling path names): `pip install glob`
* speech_recognition (package for interacting with speech recognition APIs):  `pip install speech_recognition`


## Submodules
OpenMM requires two GitHub submodules to extract the full set of multimodal features: [OpenFace](https://github.com/TadasBaltrusaitis/OpenFace) and [SyntaxNet](https://github.com/tensorflow/models/tree/master/syntaxnet). In order to extract visual features, OpenFace is required. However, visual feature extraction isn't required to run OpenMM. OpenMM is modular and each component can be turned on and off using OpenMM's list of arguments. Unlike OpenFace, SyntaxNet is completely optional, however highly recommended given its extremely high accuracy performance for tagging and parsing.
 