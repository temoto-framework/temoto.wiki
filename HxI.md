# Human <computer/machine/robot> interfaces (HxI)

<details>
<summary>Pose estimation</summary>


Body, Hands, etc. Recognition

Speech Recognition

Sensors

Data and Signal Processing

* Body:
  * OpenPose ([Project page](https://github.com/CMU-Perceptual-Computing-Lab/openpose)) ([ROS wrapper](https://github.com/ravijo/ros_openpose))
  * [Kinect SDK](https://www.microsoft.com/en-us/download/details.aspx?id=44561)
  * [OpenKinect](https://github.com/OpenKinect/libfreenect)
  * [Azure Kinect SDK](https://github.com/microsoft/Azure-Kinect-Sensor-SDK)
  * [Alpha-Pose](https://github.com/MVIG-SJTU/AlphaPose)

* Head:
  * [OpenFace](https://github.com/TadasBaltrusaitis/OpenFace)
  * [OpenHeadPose](https://gitlab.idiap.ch/software/openheadpose)

* Hands:
  * UltraLeap / LeapMotion ([Project page](https://docs.ultraleap.com/linux/)) ([ROS wrapper](http://wiki.ros.org/leap_motion))
  * [OpenPose](https://github.com/CMU-Perceptual-Computing-Lab/openpose)
  * [OpenNI/NITE](https://robots.uc3m.es/installation-guides/install-openni-nite.html#install-openni2-ubuntu)

* Other
  * Social LEAP Estimates Animal Poses (SLEAP) ([Project page](https://sleap.ai/index.html))

</details>

<details>
<summary>Visual Data Processing</summary>

* [FaceReader](https://vicarvision.nl/products/facereader/)
* Affdex SDK
* [Face API](https://learn.microsoft.com/en-us/azure/cognitive-services/computer-vision/overview-identity) (~12 months free trial)

* [dlib](https://pyimagesearch.com/2021/04/19/face-detection-with-dlib-hog-and-cnn/)
* [OpenVINO](https://github.com/openvinotoolkit/openvino)
* GazeSense
* [EyeTracking](http://www.pygaze.org/)
</details>

<details>
<summary>Supervised object detection models</summary>

* [PyTorch](https://pytorch.org/) (image recognition and language processing)
* [YOLO](https://github.com/ultralytics/ultralytics)
</details>

<details>
<summary>Face detection</summary>

* [OpenCV](https://opencv.org/)
* Algorithms 
  * Viola-Jones or Haar classifier
  * [cascade classifier](https://docs.opencv.org/3.4/db/d28/tutorial_cascade_classifier.html)
</details>			

<details>
<summary>Automatic Speech Recognition (ASR)</summary>				

* VOSK ([Project page](https://alphacephei.com/vosk/)) ([ROS wrapper](https://github.com/alphacep/ros-vosk))
* CMUSphinx ([Project page](https://cmusphinx.github.io/))
* Google Speech-to-Text ([Project page](https://cloud.google.com/speech-to-text)) ([ROS wrapper](https://github.com/achuwilson/gspeech))
* Microsoft Speech-to-Text ([Project page](https://azure.microsoft.com/en-us/products/cognitive-services/speech-to-text))
* Amazon Speech-to-Text ([Project page](https://aws.amazon.com/transcribe/))
* Kaldi ([Project page](https://github.com/kaldi-asr/kaldi)) ([Tutorial](https://www.assemblyai.com/blog/kaldi-speech-recognition-for-beginners-a-simple-tutorial/))
* Julius ([Project page](https://github.com/julius-speech/julius))
</details>

<details>
<summary>Audio features / signal processing</summary>

* [TorchAudio](https://pytorch.org/audio/stable/index.html)
* [Honk (Keyword Spotting)](https://github.com/castorini/honk)
* openEAR ()
* [openSMILE](https://github.com/audeering/opensmile)

</details>

<details>
<summary>Natural Language processing</summary>

* [OpenAI](https://platform.openai.com/docs/api-reference/introduction)
* [Opennlp](https://opennlp.apache.org/)

</details>

<details>
<summary>Hardware / Software components</summary>

* Hardware components
  * usb_cam ([ROS package](https://github.com/ros-drivers/usb_cam))
  * realsense_ros ([ROS package](https://github.com/IntelRealSense/realsense-ros/tree/ros1-legacy))
  * UltraLeap / LeapMotion ([Project page](https://docs.ultraleap.com/linux/)) ([ROS wrapper](http://wiki.ros.org/leap_motion))

* Software components
  * ar_track_alvar ([ROS package](http://wiki.ros.org/ar_track_alvar))

</details>