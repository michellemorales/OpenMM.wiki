These instructions were tested on a Mac running macOS Sierra Version 10.12.4. 

In order to get OpenMM to work you need to have the following things installed...

## Python Modules
In order to run OpenMM, you'll need to install [Python 2.7](https://www.python.org/downloads/) (Python 3 support is not available yet) and the following Python modules:

* [numpy and scipy](https://www.scipy.org/install.html): packages for scientific computing
* [pandas](http://pandas.pydata.org/pandas-docs/stable/install.html): package for data structures and data analysis
* [speech_recognition](https://github.com/Uberi/speech_recognition): package for interacting with speech recognition APIs 

You can install them all at once using pip:
`pip install numpy scipy pandas SpeechRecognition`

## Matlab Runtime Version
In order to use Covarep to extract acoustic features, you also need the 2017 Matlab Runtime version for your machine, which is free and available to download on their [site](https://www.mathworks.com/products/compiler/mcr.html). 

## ffmpeg
In order to convert video to audio, you need to [ffmpeg](https://ffmpeg.org/download.html) installed:

`brew install ffmpeg`

## OpenFace
To perform visual feature extraction OpenMM requires [OpenFace](https://github.com/TadasBaltrusaitis/OpenFace).

## Parsers
To extract syntactic features, which are part of the linguistic analysis, [SyntaxNet](https://github.com/tensorflow/models/tree/master/syntaxnet) parser is required. We suggest following these [instructions](http://www.whycouch.com/2016/07/how-to-install-and-use-syntaxnet-and.html) to download. If you plan on working with German or Spanish data, make sure to also add those models to your Docker container. Here are the [instructions](https://github.com/tensorflow/models/blob/master/syntaxnet/g3doc/universal.md) for downloading the other language models. 

## Install
After all the prerequisities and dependencies are installed successfully. You can install OpenMM by cloning this repo:

`git clone https://github.com/michellemorales/OpenMM.git`

## Setting up OpenMM