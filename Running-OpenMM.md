First, fill out the `config.txt` file with all the necessary information, which includes:

* `deployedMCRroot = path_to_matlab_runtime`
* `openface = /path_to_openface/OpenFace/bin/FeatureExtraction`
* `syntaxnet = /path_to_syntaxnet/models/syntaxnet`
* `GOOGLE_SPEECH_RECOGNITION_API_KEY = 'GOOGLE_KEY'`
* `IBM_USERNAME = "IBM_USERNAME"`
* `IBM_PASSWORD = "PASSWORD"`

OpenMM takes as input a video (.mp4 only). To run OpenMM use the following command:

`python OpenMM/scripts/FeatureExtract.py video.mp4`

OpenMM will output the following files:
* video.wav
* video_transcript.txt
* video_openface.csv
* video_covarep.csv
* video_ling.csv
* video_multimodal.csv


