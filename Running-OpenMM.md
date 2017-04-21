First, fill out the `config.txt` file with all the necessary information, which includes:

* deployedMCRroot = /Applications/MATLAB/MATLAB_Runtime/v92/
* openface = /Users/morales/GitHub/OpenFace/bin/FeatureExtraction
* syntaxnet = /Users/morales/Github/models/syntaxnet
* GOOGLE_SPEECH_RECOGNITION_API_KEY = 'AIzaSyCQNG-Jeageo_myq7MJTBzoxAdSq8oqASc'
* IBM_USERNAME = "28e8d133-29a7-477e-9544-d3ac977218ab"
* IBM_PASSWORD = "JPyxiE3a4ADK"

OpenMM takes as input a video (.mp4 only). To run OpenMM use the following command:

`python OpenMM/scripts/FeatureExtract.py video.mp4`

OpenMM will output the following files:
* video.wav
* video_transcript.txt
* video_openface.csv
* video_covarep.csv
* video_ling.csv
* video_multimodal.csv


