# Overview

The system is composed of multiple services and software components, each running in separate containers. This is a brief overview of the containers called in the **docker-compose.yml** file and their overall purposes.

1. **ros-master**: This container is responsible for creating the ROS master, which acts as a central hub for all other containers to connect to. It facilitates communication and coordination between different ROS nodes.

2. **ros-melodic**: This container utilizes the melodic version of ROS and is specifically designed to handle communication with the **Mynt Eye s1030** camera and **Xsens IMU**. It enables data exchange and integration with these devices within the ROS ecosystem.

3. **ros-noetic**: Similar to the previous container, this one uses the noetic version of ROS. Its primary function is to establish communication with the **Intel Realsense D435i** camera and **Livox LiDAR**. By running ROS nodes compatible with these devices, it enables seamless integration and data exchange.

4. **ros-bridge**: Currently, this container runs the `rosbridge_server` node and exports port 9090 to allow remote devices to establish communication. This facilitates communication with the [Android application](https://github.com/mjpc13/SensorStreamer), ROS2, and potentially other applications that communicate via WebSockets. It may be necessary to update this container in the future to ROS2.

5. **debug**: This container serves the purpose of printing frequency information for every topic, aiding in debugging and performance analysis. It provides insights into the data flow and helps identify any potential issues or bottlenecks.

6. **record**: The record container is responsible for **recording desired topics** into a rosbag file. The specific topics to be recorded are passed to the container through an `.env` file. This feature enables data capture and analysis for later use or offline processing.

7. **viz**: The visualization container is primarily intended to run Rviz, a powerful 3D visualization tool for ROS. By default, this container is commented out.

Some of the images are explained with greater detail bellow.

# Custom Docker Images

## ros-melodic
This container is responsible to collect data of the the Mynt Eye camera and the Xsens IMU.

### Software 

- OS: **Ubuntu 18.04**
- ROS: **Melodic**
- OpenCV: **3.4.3** compile from source 
- [MYNT SDK](https://github.com/Forestry-Robotics-UC/MYNT-EYE-S-SDK.git) compiled from source
- catkin_tools

### Environment Variables

- **SETUP**: The path for the setup.bash file used in the source. default: "opt/ros/$ROS_DISTRO/devel/setup.bash"
- **BUILDLIST**: Packages to be compiled by catkin_tools
- **LAUNCHFILE**: The launch file to be executed when running the container
- **ROSPACKAGE**: The package of the desired launch file
- **XSENS_MODE**: Paramenters related to configuration of the IMU Xsens MTi Legacy (see options below)
- **XSENS_SETTINGS**: Paramenters related to configuration of the IMU Xsens MTi Legacy (see options below)

#### Xsense Options

Xsens allows configuration of their devices these environments change the configuration of the Legacy devices.

- **XSENS_MODE** - Select the information to output of Legacy infos. Can be a string composed of the following characters (in any order):
	- t temperature
	- c calibrated data
	- o orientation data
        - a auxiliary data
        - p position data (requires MTi-G)
        - v velocity data (requires MTi-G)
        - s status data
        - g raw GPS mode (requires MTi-G)
        - r raw (incompatible with others except raw GPS)

- **XSENS_SETTINGS** - Settings of the Legacy device. This is required for 'legacy-configure' command.Can be a string composed of the following characters (in any order):
	- t sample count (excludes 'n')
	- n no sample count (excludes 't')
	- u UTC time
	- q orientation in quaternion (excludes 'e' and 'm')
	- e orientation in Euler angles (excludes 'm' and 'q')
	- m orientation in matrix (excludes 'q' and 'e')
	- A acceleration in calibrated data
	- G rate of turn in calibrated data
	- M magnetic field in calibrated data
	- i only analog input 1 (excludes 'j')
	- j only analog input 2 (excludes 'i')
	- N North-East-Down instead of default: X North Z up

## ros-noetic

A base noetic image with the software necessary to use the Livox LiDAR and the Intel RealSense camera

### Software 

- OS: **Ubuntu 20.04**
- ROS: **Noetic**
- [librealsense2](https://github.com/IntelRealSense/librealsense/releases/tag/v2.50.0)
- catkin_tools

### Environment Variables

- **SETUP**: The path for the setup.bash file used in the source. default: "opt/ros/$ROS_DISTRO/devel/setup.bash"
- **BUILDLIST**: Packages to be compiled by catkin_tools
- **LAUNCHFILE**: The launch file to be executed when running the container
- **ROSPACKAGE**: The package of the desired launch file