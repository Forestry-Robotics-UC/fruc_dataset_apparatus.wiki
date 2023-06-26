# How to setup Steam Deck for the FRUC apparatus

The Steam Deck is a powerful handheld gaming device developed by Valve Corporation. In FRUC, we are leveraging this device to replace our previous mainboard, to provide better performance and easier usage with a handheld interface to interact and monitor the different components. To set up the Steam Deck, users must follow a series of initialization and installation steps. 

After turning on the device for the first time, you will need to follow the installation steps, which are shown on the screen. After finishing the installation, you will be presented with the "Gaming Mode" screen, where you will have a small panel which would show the different games/ applications we have installed. We will not be using this mode, since we want to use this as just a PC for now, so we will need to go to the "Desktop Mode". This can be done by selecting the "Exit" button on the "Gaming Mode" screen and then selecting "Desktop Mode" from the menu. 

Once in Desktop Mode, users will need to open Konsole, a terminal emulator for KDE, and set a password for their local user:

```bash
passwd
```

I would advise a very simple password, since you may need to input it often, and security is not a very big concern at this point in the project.

Next, install Homebrew, a package manager for macOS and Linux, using the following command: 

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```


> ⚠️ **Warning** ⚠️: This will add Homebrew binaries to the PATH automatically, and there's some mentions that this might affect system behaviors. I did not notice any issues, but be warned in case unexpected behavior starts happening from nowhere (especially after installing software with Homebrew).


This command will initiate the installation process for Homebrew, which will allow users to easily install and manage various software packages on their Steam Deck. 

Next, we need to install podman, but first there's a small pre-requisite for using rootless podman, and for this we need to manually create the following files

```bash
sudo touch /etc/subgid /etc/subuid
```
Now we can install podman:

```bash
homebrew install podman podman-compose
```

Next, download the repository containing the necessary files for recording. You can do this by cloning the repository using Git or by downloading the repository as a ZIP file and extracting it to a local directory on your computer.

Within the downloaded repository, there may be Git submodules that need to be initialized. Git submodules are separate Git repositories embedded within a parent repository. To initialize the submodules, navigate to the repository's root directory using a terminal or command prompt and execute the following command:
```bash
git submodule init
git submodule update
```

Create a `.env` file in the `docker/` directory of the repository. This file will specify the topic names you want to record. Open the `.env` file in a text editor and define the topics using the following format:
   ```bash
   USER=username

   TOPICS="
       /imu/data
       /imu/mag
       /imu/temperature
       /livox/lidar
       /mynteye/left_rect/image_rect/compressed
       /mynteye/left_rect/camera_info
       /mynteye/right_rect/image_rect/compressed
       /mynteye/right_rect/camera_info
       /mynteye/depth/image_raw
       /realsense/color/image_raw/compressed
       /realsense/color/camera_info
       /realsense/aligned_depth_to_color/image_raw/compressedDepth
       /realsense/aligned_depth_to_color/camera_info
       /realsense/accel/sample
       /realsense/gyro/sample
       /mimix3/gps/assisted
   "
   ```

In the above example, we have provided a list of example topics that you may want to record. You can customize this list based on your specific requirements.

Connect the required sensors to your computer, making sure they are properly powered. This may involve connecting devices such as the Mynt Eye s1030 camera, Xsens IMU, Intel Realsense D435i camera, Livox LiDAR, and any other sensors you wish to use.

Open a terminal or command prompt and navigate to the `fruc_dataset_apparatus/docker` directory within the downloaded repository. Run the following command to start the recording system using Podman Compose:
```bash
BUILDAH_FORMAT=docker podman-compose up
```

Podman Compose will read the configuration from the `docker-compose.yml` file and launch the required containers with the specified settings. You will see the output and logs from each container in the terminal window.

The recording system is now up and running, capturing data from the selected topics and storing it in a rosbag file under `fruc_dataset_apparatus/docker`. You can customize the behavior and settings of the recording system by modifying the `docker-compose.yml` file or other relevant configuration files within the repository.
