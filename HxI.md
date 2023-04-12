# Human <computer/machine/robot> interfaces (HxI)

<details>
<summary>Body, Hands, Face, etc. Recognition</summary>

**OpenPose**
* Tracking capabilities: Body, arms, face, multi person tracking
* Info: [Project page](https://github.com/CMU-Perceptual-Computing-Lab/openpose), [ROS wrapper](https://github.com/ravijo/ros_openpose)
* Comments: Can be run on a CPU, but utilizing GPU is highly recommended

**OpenFace**
* Tracking capabilities: Head
* Info: [Project page](https://github.com/TadasBaltrusaitis/OpenFace)

**OpenHeadPose**
* Tracking capabilities: Head
* Info: [Project page]((https://gitlab.idiap.ch/software/openheadpose))

**UltraLeap / LeapMotion**
* Tracking capabilities: Hands, arms
* Info: [Project page](https://docs.ultraleap.com/linux/), [ROS wrapper](http://wiki.ros.org/leap_motion)
* Comments: Requires dedicated sensor (Leap Motion Controller)

**Social LEAP Estimates Animal Poses (SLEAP)**
* Tracking capabilities: Animal poses
* Info: [Project page](https://sleap.ai/index.html)

---

* [Kinect SDK](https://www.microsoft.com/en-us/download/details.aspx?id=44561)
* [OpenKinect](https://github.com/OpenKinect/libfreenect)
* [Azure Kinect SDK](https://github.com/microsoft/Azure-Kinect-Sensor-SDK)
* [Alpha-Pose](https://github.com/MVIG-SJTU/AlphaPose)
* [OpenNI/NITE](https://robots.uc3m.es/installation-guides/install-openni-nite.html#install-openni2-ubuntu) Hands
* [FaceReader](https://vicarvision.nl/products/facereader/)
* Affdex SDK
* [Face API](https://learn.microsoft.com/en-us/azure/cognitive-services/computer-vision/overview-identity) (~12 months free trial)
* [dlib](https://pyimagesearch.com/2021/04/19/face-detection-with-dlib-hog-and-cnn/)
* GazeSense
* [EyeTracking](http://www.pygaze.org/)

* Algorithms
  * Viola-Jones or Haar classifier
  * [cascade classifier](https://docs.opencv.org/3.4/db/d28/tutorial_cascade_classifier.html)
</details>

<details>
<summary>Speech Recognition</summary>

**VOSK**
* Info: [Project page](https://alphacephei.com/vosk/), [ROS wrapper](https://github.com/alphacep/ros-vosk)
* Comments: Doesn't require internet connection

**CMUSphinx**
* Info: [Project page](https://cmusphinx.github.io/)
* Comments: Doesn't require internet connection

**Google Speech-to-Text**
* Info: [Project page](https://cloud.google.com/speech-to-text), [ROS wrapper](https://github.com/achuwilson/gspeech)
* Comments: Requires internet connection and an account. Free up to 30 min of speech processing per month

**Microsoft Speech-to-Text**
* Info: [Project page](https://azure.microsoft.com/en-us/products/cognitive-services/speech-to-text)
* Comments: Requires internet connection. TODO free tier info

**Amazon Speech-to-Text**
* Info: [Project page](https://aws.amazon.com/transcribe/)
* Comments: Requires internet connection. TODO free tier info

**Kaldi**
* Info: [Project page](https://github.com/kaldi-asr/kaldi), [Tutorial](https://www.assemblyai.com/blog/kaldi-speech-recognition-for-beginners-a-simple-tutorial/)
* Comments:

**Julius**
* Info: [Project page](https://github.com/julius-speech/julius)
* Comments:
</details>

<details>
<summary>Natural Language Processing</summary>

**OpenAI**
* Capabilities: Question answering, text generation, etc.
* Info: [Project page](https://openai.com/), [Tutorial](https://platform.openai.com/docs/api-reference/introduction)
* Comments: 18$ free query credit for new users

**OpenNLP**
* Capabilities: Tokenization, part-of-speech tagging, sentence segmentation, named entity extraction, etc.
* Info: [Project page](https://opennlp.apache.org/)

**Natural Language Toolkit (NLTK)**
* Capabilities: Tokenization, tagging, stemming,  parsing, semantic reasoning, interfaces to corpora and lexical resources such as WordNet
* Info: [Project page](https://www.nltk.org/)

**MeTA**
* Capabilities: Tokenization, part-of-speech tagging, etc.
* Info: [Project page](https://meta-toolkit.org/)

</details>


<details>
<summary>Machine Learning and Signal Processing</summary>

* [PyTorch](https://pytorch.org/) (image recognition and language processing)
* [YOLO](https://github.com/ultralytics/ultralytics)
* [OpenVINO](https://github.com/openvinotoolkit/openvino)
* [HuggingFace](https://huggingface.co/) - repository of ML models
* [OpenCV](https://opencv.org/)
* [ar_track_alvar](http://wiki.ros.org/ar_track_alvar) - AR tag recognition

</details>


<details>
<summary>Sound Processing</summary>

* [TorchAudio](https://pytorch.org/audio/stable/index.html)
* [Honk (Keyword Spotting)](https://github.com/castorini/honk)
* [openSMILE](https://github.com/audeering/opensmile)

</details>

<details>
<summary>Hardware Interfaces</summary>

**usb_cam**
* About: Generic 2D camera driver for ROS applications
* Info: [ROS package](https://github.com/ros-drivers/usb_cam)

**realsense_ros**
* About: ROS driver for Intel Realsense 3D cameras
* Info: [ROS package](https://github.com/IntelRealSense/realsense-ros/tree/ros1-legacy)

**UltraLeap / LeapMotion**
* About: A dedicated sensor for tracking hands and arms
* Info: [Project page](https://docs.ultraleap.com/linux/), [ROS wrapper](http://wiki.ros.org/leap_motion)

</details>
