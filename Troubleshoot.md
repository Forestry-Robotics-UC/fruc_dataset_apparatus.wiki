```markdown
## Network Connectivity Issues

### Can't establish SSH connection to compute system

First check if you are connected to the hotspot:

`nmcli con show`

If the bolt connection is not shown in green, try to connect:
`nmcli con up bolt`

If you are connected and still can't SSH, try to ping the connection:

`ping 10.42.0.1`

If you **can ping**, you probably lack the permissions or have a typo in your command.

If you **can't ping**, check your IP:

`ip a`

Try again to ping, replacing the last digit of your IP with a 1 (by default the bolt ends with .1) and attempt SSH again.

## Recording and Sensor Issues

### No topics appearing when launching system

1. **Check Docker containers are running**:
   ```bash
   docker ps  # or: podman ps
   ```
   All sensor containers should show as "Up"

2. **Check container logs for errors**:
   ```bash
   docker logs ros2-apparatus-realsense  # or replace with other container name
   ```

3. **Verify sensor hardware connections**:
   - Check USB connections are secure
   - Verify Ethernet connections (for LiDAR)
   - Ensure devices are powered on

### Topics missing after launch

Some topics may not appear if:
- The topic is disabled in the launch configuration
- The sensor driver failed to initialize (check container logs)
- The sensor hardware is disconnected or not responding

### Recording stops prematurely

1. **Check available disk space**: `df -h`
2. **Review recording container logs**: `docker logs ros2-apparatus-recording`
3. **Verify rosbag directory permissions**: `ls -ld rosbags/`

## ROS2 Specific Debugging

### List all ROS2 topics

To see all active topics on the system:
```bash
ros2 topic list
```

To see detailed information about a specific topic:
```bash
ros2 topic echo /topic_name
```

### Check ROS2 graph

Visualize the running ROS2 nodes and connections:
```bash
rqt_graph  # Requires GUI display
```

Or from command line:
```bash
ros2 node list
```

### Common ROS2 Issues

**ROS2 domain ID mismatch**: Ensure all containers and client machines use the same `ROS_DOMAIN_ID` (default is 0)

**Network connectivity**: ROS2 requires UDP multicast on the local network. Some firewalls may block this.
```