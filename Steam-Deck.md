# How to setup Steam Deck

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


# How to Record with Steam Deck

1. Power-on the Steam Deck
2. Click on the "STEAM" Physical button (in-front bottom left);
3. Click on "Power" and then "Switch to Desktop";

<img width="451" height="514" alt="steam_boot" src="https://github.com/user-attachments/assets/b18542b7-f332-47c1-a9a0-fc1b31b275cf" />

4. To **start** a Recording session click simultaneously on the in-back bottom left button with a long press (red circle with a 1) and in-back bottom right with a single click (green circle with a 2);
5. Follow the prompted texts;
6. To **stop** recording click simultaneously on the in-back bottom left button with a long press (red circle with a 1) and in-back top left with a single click (blue circle with a 3);

<img width="592" height="239" alt="steam_deck" src="https://github.com/user-attachments/assets/0ce90f07-6e70-433b-a408-51156d218d85" />

7. The ros2 bags will be under `~/fruc/fruc_dataset_apparatus/recordings/`