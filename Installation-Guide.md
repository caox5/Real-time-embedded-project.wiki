### Prerequisites
Hardware: 
- Place the camera in a high place (could see the overall of the room)

Installation Prerequisites: 
- Have the latest Raspbian installed on your Raspberry Pi
- Based on Debian 10 Buster
### Installation Guide
Follow the steps to install [OpenCV 4](https://opencv.org/) with Python and C++ support on Raspberry Pi.
- 1 . Download the already built OpenCV 4 from [article](https://github.com/sol-prog/raspberry-pi-opencv/releases/), there are four versions, choose the proper version for your Pi. <b>I use the full GUI version on an RPi 2 and up</b>. If you are using other versions, make sure you change the file name properly.
- 2 . Open the terminal and download it:

        wget https://github.com/sol-prog/raspberry-pi-opencv/releases/download/opencv4rpi2.1/opencv-4.1.0-armhf.tar.bz2        
- 3 . extract the archive:

        tar xvf opencv-4.1.0-armhf.tar.bz2 
- 4 . move the resulting opencv-4.1.0 folder to /opt and then remove the archive:

        sudo mv opencv-4.1.0 /opt
        rm opencv-4.1.0-armhf.tar.bz2
- 5 . Install couple of necessary libraries on OpenCV:

        sudo apt install libtiff-dev zlib1g-dev
        sudo apt install libjpeg-dev libpng-dev
        sudo apt install libavcodec-dev libavformat-dev libswscale-dev libv4l-dev
        sudo apt-get install libxvidcore-dev libx264-dev
        sudo apt install python-numpy python3-numpy
- 6 . If you are using GUI version, install these two libraries, else ignore it:
          
        sudo apt install libgtk-3-dev libcanberra-gtk3-dev
- 7 . Add OpenCV to the system library path and run it on root:
        
        cd ~
        echo 'export LD_LIBRARY_PATH=/opt/opencv-4.1.0/lib:$LD_LIBRARY_PATH' >> .bashrc
        . .bashrc
- 8 . Restart the terminal and then create symbolic links that will allow Python to load the newly created libraries:
        
        sudo ln -s /opt/opencv-4.1.0/lib/python2.7/dist-packages/cv2 /usr/lib/python2.7/dist-packages/cv2
        sudo ln -s /opt/opencv-4.1.0/lib/python3.7/dist-packages/cv2 /usr/lib/python3/dist-packages/cv2
- 9 . Install git
        
        sudo apt install git
- 10 . Clone a simple config file useful if you want to be able to use OpenCV from C++:
        
        git clone https://gist.github.com/sol-prog/ed383474872958081985de733eaf352d opencv_cpp_compile_settings
        cd opencv_cpp_compile_settings/
        sudo cp opencv.pc /usr/lib/arm-linux-gnueabihf/pkgconfig
        cd ~
        rm -rf opencv_cpp_compile_settings/
 <b>When you done these steps, you should be able to use the OpenCV library from C++ or Python. You could use following test case on next part.</b>
 
 ### OpenCV Test
 - (Optional)You can download the code on your Pi to test:
 
        git clone https://github.com/sol-prog/raspberry-pi-opencv.git
        cd raspberry-pi-opencv/tests   
 - Build and Run C++ test: 
 
        g++ cli_cpp_test.cpp -o cli_cpp_test `pkg-config --cflags --libs opencv`
        ./cli_cpp_test
 - If you have dispalys:
 
        g++ gui_cpp_test.cpp -o gui_cpp_test `pkg-config --cflags --libs opencv`
        ./gui_cpp_test
