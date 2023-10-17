# Overview
This project implements an embedded facial recognition system on a Raspberry Pi using a USB camera. It leverages a client-server model.

The clients (Raspberry Pis) send live video feeds from a connected USB camera to the host PC server. The frames within the video feed are marked up with a bounding box around the face and the name of the recognized person.

In this architecture, the facial recognition task is distributed to each Raspberry Pi (offloading the task from the server).

The server acts as a centralized application for administrative tasks. These tasks include:
* Taking photos for training purposes
* Training an SVM facial recognition model (using scikit-learn)
* Testing the facial recognition model with live video from the host server's camera
* Pushing the trained model to the Raspberry Pi(s) over a secure WiFi connection using SCP
* Monitoring the client's live video stream and displaying recognized individuals

Although beyond the scope of the current project, it could be extended to support multiple Raspberry Pi's connecting to the central server.

Note: The developer only had 1 Raspberry Pi for testing purposes.

### System Block Diagram:

<img src="https://github.com/cu-ecen-aeld/final-project-bwaggle/blob/master/media/project_block_diagram.png" width="900" height="500">

# Target Build System
This project uses buildroot for the target build system.

# Hardware Platform
The hardware platform for this project is a Raspberry Pi 3B+ connected to a Logitech webcam.

# Open Source Projects Used
This project leverages an open source project for the facial recognition portion of the project at the following link:

* https://github.com/opencv/opencv
* https://github.com/scikit-learn/scikit-learn

# Previously Discussed Content
Use parts of the aesdsocket application to stream live video over a socket connection.

# New Content
1. Live video stream from Raspberry Pi to server
2. Custom Linux image (using Buildroot) with software support for:
   * Python modules
   * Webcam Driver
   * Facial recognition application code
   * Wifi networking
   * Docker
3. Server side Python application:
   * Hosts application to control Raspberry Pi
   * Sends model the Raspberry Pi
   * Accepts live video stream from Raspberry Pi over socket connection
4. A flash.sh script that automates the task of flashing to a micro-sd card

# Shared Material
For Buildroot configuration of OpenCV was followed:

https://github.com/cu-ecen-aeld/buildroot-assignments-base/wiki/OpenCV-3-Setup-in-Buildroot

# Source Code Organization
Buildroot and socket application source code can be found at: 
https://github.com/cu-ecen-aeld/final-project-bwaggle

Facial recognition Python code can be found at:
https://github.com/cu-ecen-aeld/final-project-bwaggle

# Group Overview
This project will be completed individually.

## Team Project members:
Brad Waggle is the only team project member.

# Schedule Page
https://github.com/users/bwaggle/projects/1/views/1?groupedBy%5BcolumnId%5D=58508554

