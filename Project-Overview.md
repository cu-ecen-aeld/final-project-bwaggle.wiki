# Overview
This project implements an embedded facial recognition system on a Raspberry Pi using a USB camera. It leverages a client-server model. The clients (Raspberry Pis) send a socket message to the server over Wifi when they recognize a face. The server can also send socket messages to the client(s) for administrative tasks such as training, re-training, and testing the facial recognition model. Although beyond the scope of the current project, it could be extended to support multiple Raspberry Pi's connecting to the central server.

<img src="https://github.com/cu-ecen-aeld/final-project-bwaggle/blob/master/media/face_recognition_block_diagram.jpg" width="500" height="500">

# Target Build System
This project uses buildroot for the target build system.

# Hardware Platform
The hardware platform for this project is a Raspberry Pi 3B+ connected to a Logitech webcam.

# Open Source Projects Used
This project leverages an open source project for the facial recognition portion of the project at the following link:

* https://github.com/opencv/opencv
* https://github.com/scikit-learn/scikit-learn

# Previously Discussed Content
The aesdsocket application will be used for this project. It will be modified to accept custom commands over the socket connection. These commands will provide an interface to the facial recognition code.

# New Content
1. Modification of aesdsocket to accept multiple commands from the socket stream.
2. Modification of aesdsocket to interface with a local application (i.e. facial recognition Python code)
3. Custom Linux image (using Buildroot) with software support for:
   * Python modules
   * Webcam Driver
   * Facial recognition application code
   * Wifi networking
   * Docker
4. Server side Python application:
   * Hosts application to control Raspberry Pi
   * Sends commands to the Raspberry Pi to train facial recognition model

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

