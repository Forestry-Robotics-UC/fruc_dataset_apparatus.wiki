# Hardware Check

Check if every component is connected and every screw is tight:

### Sensor Box
Check:
1. The 4 top shelf's screws;
2. The 4 LiDAR's screws;
3. The 4 screws of the middle shelf;
4. The 2 Mynt Eye's screws and the pilar's screw of the middle shelf;
5. The 8 screws of the bottom shelf;
6. The Realsense's screw and the IMU's screw;
7. Is every sensor connected?

### Backpack
Check:
1. Is the LiDAR connected? (Both power and Ethernet);
2. Is the the USB Hub is connected? Are the Mynt Eye and Xsens connected to the hub?
3. Is the Realsense D435i connected to the USB-C port?
4. Is the internet dongle connected?

## Power Checks

- [ ] Is the battery charged?
- [ ] Is the buzzer connected to the battery with the alarm ringing at 3.4V? **IMPORTANT, DON'T SKIP**
- [ ] Connect the battery to the Udoo bolt and check if the fans are spinning and the Livox LiDAR is making noise (if not it something is not connected).
- [ ] Is the Udoo powered-on?
- [ ] Is the android device charged?

# Software Checks

1. Does the hotspot connection `bolt` appear on your computer/android device and can you connect to it? If you have problems, please see the Troubleshooting section of the `Networking` page.
2. Can you SSH into the udoo-bolt computer? (`ssh bolt@10.42.0.1`)
3. In the docker-compose.yml file, does the `record` service align with your objectives (size of the bag, name and maximum bags to keep)?
4. Does the `.env` file have every topic you desire to record?
5. Can you run the `docker-compose up` command?
    1. Can you connect the android device to the running docker-bridge?
    2. Is the debug node working? (If the debug node isn't working, at least 1 topic was not advertised)
    3. Does every topic to be recorded appear on the debug at the desired frequency?
6. After stoping the docker-compose, did the rosbag closed properly and are the desired topics in there?