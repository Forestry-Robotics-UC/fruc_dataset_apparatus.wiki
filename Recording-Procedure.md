Please ensure that the **[Pre-recording checklist](https://github.com/Forestry-Robotics-UC/fruc_dataset_apparatus/wiki/Pre-recording-Checklist)** was completed before going to the field.

1. Upon arrival, insert the battery on the outer pocket and connect it to the system. When it's powered on, the fans will start spinning and the livox will begin to produce an audible sound (if not, check the connections, as the LiDAR is not working). 
2. Power on the Udoo Bolt
3. SSH into the udoo bolt. From your host computer:
    1. Add the bolt network: `nmcli device wifi connect bolt password 12345678`
    2. Connect to the bolt network: `nmcli con up bolt`
    3. SSH into the uddo bolt: `ssh bolt@10.42.0.1`
4. Connect your Android device network to the hotspot;
5. Run `docker-compose up`. You can open multiple SSH connections and run the `lazydocker` and `btop` command to see extra debugging;
6. Connect your Start a new run from your android device;
7. Start walking.
