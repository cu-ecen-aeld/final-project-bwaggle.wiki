
This page provide's an overview of Brad Waggle's contribution to the AESD Final Project Facial Recognition System

# Video Outline
<a href="https://drive.google.com/file/d/1mHdaw6hPkR0RKAb9neBHOBBdrFPHKTA5/view?usp=share_link" target="_blank">Watch Video</a>

The video demonstrates:
* The hardware configuration
    * Raspberry Pi 3B+ connected to a Logitech Webcam
    * Keyboard mouse and monitor connected to Rpi 3B+ for development purposes
* All features of the Face Recognition Server Application
    * Taking photos
    * Training the facial recognition model
    * Testing the model in realtime
    * Updating a Raspberry Pi client model
    * Monitoring the client real-time video

## Challenges
My most difficult challenge when implementing this project were:
* Installing scikit-learn python package using Buildroot packages
* Fixing a kernel panic bug associated with the sdcard flashing process
* Attempting to get X11 working to share OpenCV video on the client
* Sending live video over socket connection

## Lessons Learned
The most important topics I learned from this project were:
* Buildroot configuration and deployment
* Facial recognition using OpenCV and scikit-learn
* Raspberry Pi architecture and capabilities

Additional lessons learned:
* Search through Buildroot .config files for setting before trying to navigate menus in the GUI (i.e. make menuconfig)
* Test as much as possible in the host environment before deploying and testing on the Raspberry Pi
* Should have used a native C++ ML library instead of scikit-learn (too slow for real-time facial recognition on Rpi)
* Would have been better to use a native Ubuntu install for development environment instead of Virtual Box (performance issues)
