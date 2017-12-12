# Welcome to the vrep_teleop wiki!
## Using vrep_teleop:
For running this project you need to install V-REP and setup its RosInterface plugin. Follow the guide given below for the setup.

Download and extract this project in the same catkin workspace as used for the RosInterface. Open _meta/messages.txt_ of vrep_ros_interface package and add 

    vrep_teleop/Joints

In _CMakeLists.txt_ of vrep_ros_interface package add 'vrep_teleop' to the list of package names in catkin_package(). Open _package.xml_, and add these two lines:

    <build_depend>vrep_teleop</build_depend>
    <run_depend>vrep_teleop</run_depend>

Rebuild your catkin workspace and copy the library file _libv_repExtRosInterface.so_ in _devel/lib_ folder to your V-REP installation folder.


The following tutorial walks you through the manual installation of RosInterface for ROS Kinetic.

## 1. Install the required softwares:
### ROS kinetic:
Follow the instruction on [ROS Kinetic](http://wiki.ros.org/kinetic/Installation) to properly install the desktop-full version of ROS kinetic.
### V-REP
Download V-REP PRO EDU from http://www.coppeliarobotics.com/downloads.html and then do

    $ cd ~
    $ tar zvxf ~/Downloads/V-REP_PRO_EDU*.tar.gz
   
    # set the VREP_ROOT variable in ~/.bashrc:
    $ echo 'export VREP_ROOT="$HOME/V-REP_PRO_EDU_V3_4_0_Linux"' >> ~/.bashrc
    $ source ~/.bashrc
### Some required Ubuntu packages:
    $ sudo apt install git cmake python-tempita python-catkin-tools python-lxml default-jre xsltproc
### Saxon(only if you aren't using V-REP version 3.4.0 or later):
    $ cd ~/Downloads
    $ wget http://downloads.sourceforge.net/project/saxon/Saxon-HE/9.7/SaxonHE9-7-0-8J.zip
    $ cd ~
    $ mkdir -p saxon/bin
    $ cd saxon
    $ unzip ~/Downloads/SaxonHE9-7-0-8J.zip
    $ echo -e '#!/bin/sh\njava -jar "`dirname "$0"`/../saxon9he.jar" "$@"' > bin/saxon
    $ chmod a+x bin/saxon

    # update PATH env var with the location of saxon executable:
    $ echo 'export PATH="$PATH:$HOME/saxon/bin"' >> ~/.bashrc
    $ source ~/.bashrc

## 2. Create a catkin workspace and initialize it:
    $ mkdir -p ~/vrep_ws/src
    $ cd ~/vrep_ws
    $ catkin init

## 3. Copy the required plugins
* From the _programming/ros_packages_ folder copy all the folders to _vrep_ws/src_. 
* Rename the _v_repExtRosInterface_ folder to _vrep_ros_interface_.

## 4. Install v_repStubsGen:
    $ cd ~/vrep_ws/src/vrep_ros_interface
    $ mkdir external
    $ cd external
    $ git clone --recursive https://github.com/fferri/v_repStubsGen.git
    $ export PYTHONPATH=$PYTHONPATH:$PWD

## 5. Add ROS messages
Edit _meta/messages.txt_ and _meta/services.txt_ if you need to include more ROS messages/services. You need to specify the full message/service type, i.e. geometry_msgs/Twist rather than Twist.

## 6. Compile
    $ cd ~/vrep_ws
    $ catkin build
    $ source devel/setup.bash
If there are any warnings like:
> CMake Warning at /opt/ros/kinetic/share/catkin/cmake/catkin_package.cmake:166 (message):
  catkin_package() DEPENDS on 'nav_msgs' but neither 'nav_msgs_INCLUDE_DIRS'
  nor 'nav_msgs_LIBRARIES' is defined.
Call Stack (most recent call first):
  /opt/ros/kinetic/share/catkin/cmake/catkin_package.cmake:102 (_catkin_package)
  CMakeLists.txt:12 (catkin_package)

Make sure you have those packages installed. If they are already installed then add those package names to the find package list in _CMakeList.txt_ of _vrep_ros_interface_ folder and also add them to the _package.xml_ file. Before you rebuild the workspace clean it using:

    $ catkin clean

## 7. Copy library in your V-REP installation folder
    $ cp -iv devel/lib/libv_repExtRosInterface.so "$VREP_ROOT/"

## 8. Open a new terminal and launch roscore:
    $ roscore

## 9. Open another terminal and launch V-REP
    $ cd $VREP_ROOT
    $ ./vrep.sh
Check if the RosInterface gets loaded successfully.