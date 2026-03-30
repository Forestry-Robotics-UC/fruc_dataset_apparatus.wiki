# Documentation Index

## Complete Documentation Map for FRUC Dataset Apparatus

---

## **Getting Started**

### For End Users
1. **[Home](Home.md)** Start here
   - Overview and quick navigation
   - System summary and key features
   - Prerequisites

2. **[User Manual](User-Manual.md)** Core user guide
   - Hardware and software requirements
   - Installation walkthrough
   - Configuration guides
   - Recording procedures
   - Post-recording workflows
   - Troubleshooting for users

3. **[Installation & Setup](Installation-Setup.md)** Detailed setup
   - System preparation
   - Docker installation
   - Sensor configuration
   - Container building
   - Verification procedures
   - Post-installation configuration

### For Your First Recording
1. Read: [User Manual - Quick Start](User-Manual.md#recording-your-first-dataset)
2. Setup: [Installation & Setup](Installation-Setup.md)
3. Configure: [User Manual - Configuration](User-Manual.md#configuration)
4. Record: [User Manual - Recording](User-Manual.md#recording-your-first-dataset)

---

## **System Architecture & Design**

### Understanding the System
1. **[Technical Architecture](Technical-Architecture.md)** System design
   - High-level architecture overview
   - Container structure and roles
   - Data flow pipelines
   - Topic organization
   - Time synchronization
   - Network architecture
   - Performance characteristics
   - Hardware requirements

2. **[Tools, Libraries & Dependencies](Tools-Libraries-Dependencies.md)** Technical stack
   - Programming languages used
   - ROS2 frameworks
   - Sensor drivers and packages
   - Build tools and compilation
   - Communication protocols
   - Version compatibility matrix
   - Dependency tree visualization

### Sensor-Specific Details
- IMU Sensor: Xsens (see [Technical Architecture](Technical-Architecture.md#xsens-imu-container))
- LiDAR: Ouster (see [Technical Architecture](Technical-Architecture.md#ouster-lidar-container))
- Camera: RealSense (see [Technical Architecture](Technical-Architecture.md#realsense-container))
- GNSS: Emlid (see [Technical Architecture](Technical-Architecture.md#emlid-gnss-container))

---

## **For Developers**

### Development Resources
1. **[Developer Guide](Developer-Guide.md)** Comprehensive developer reference
   - Project structure overview
   - Adding new sensors
   - Working with ROS2 launch files
   - Modifying launch system scripts
   - Building custom containers
   - Debugging techniques
   - Contributing guidelines
   - Performance optimization

2. **[Scripts Reference](Scripts-Reference.md)** Script documentation
   - Main launch scripts (launch-system.sh, gnome-launch-system.sh)
   - Stop scripts (stop-system.sh, gnome-stop-system.sh)
   - Specialized scripts (tty-perms.sh, pre_recording_test.sh)
   - Container control scripts
   - Python utility scripts
   - Usage patterns and examples

### How To...
- **Add a new sensor**: See [Developer Guide - Adding New Sensor](Developer-Guide.md#adding-a-new-sensor)
- **Modify launch files**: See [Developer Guide - Working with ROS2](Developer-Guide.md#working-with-ros2-launch-files)
- **Create custom containers**: See [Developer Guide - Building Custom Containers](Developer-Guide.md#building-custom-containers)
- **Debug issues**: See [Developer Guide - Troubleshooting](Developer-Guide.md#troubleshooting-common-issues)
- **Optimize performance**: See [Developer Guide - Performance Optimization](Developer-Guide.md#performance-optimization)

---

## **Configuration & Operation**

### Pre-Recording
- **[Pre-recording Checklist](Pre-recording-Checklist.md)** Verification steps
- **[Scripts Reference - pre_recording_test.sh](Scripts-Reference.md#pre_recording_testsh)** Automated testing

### Recording Operations
- **[Recording Procedure](Recording-Procedure.md)** Step-by-step recording guide
- **[User Manual - Recording Your First Dataset](User-Manual.md#recording-your-first-dataset)** Detailed recording walkthrough

### Post-Recording
- **[Post-Recording Procedure](Post-Recording-Procedure.md)** Data handling and processing
- **[User Manual - After Recording](User-Manual.md#after-recording)** Data verification and playback

### Networking
- **[Networking](Networking.md)** Network setup and configuration

---

## **Platform-Specific Guides**

### Steam Deck
- **[Steam Deck](Steam-Deck.md)** SteamDeck-specific deployment
- Hardware mapping and button configuration
- Desktop environment setup

### Docker
- **[Docker Images](Docker-Images.md)** Container definitions
- Dockerfile documentation
- Image building procedures

---

## **Troubleshooting & Support**

### General Troubleshooting
- **[Troubleshooting](Troubleshoot.md)** Common issues and solutions
- **[Developer Guide - Troubleshooting](Developer-Guide.md#troubleshooting-common-issues)** for developers

### By Problem Type
| Issue | First Check |
|-------|---|
| Installation Problems | [Installation & Setup](Installation-Setup.md#troubleshooting-installation) |
| Sensor Not Found | [User Manual - Troubleshooting](User-Manual.md#troubleshooting) |
| Recording Issues | [User Manual - Troubleshooting](User-Manual.md#troubleshooting) |
| Docker Problems | [Developer Guide - Debugging](Developer-Guide.md#debugging-tips) |
| Network Issues | [Networking](Networking.md) |
| Script Errors | [Scripts Reference](Scripts-Reference.md) |

---

## **Quick Reference**

### Key Scripts
| Script | Purpose | Documentation |
|--------|---------|---|
| `launch-system.sh` | Start recording (KDE) | [Scripts Reference](Scripts-Reference.md#launch-systemsh) |
| `gnome-launch-system.sh` | Start recording (GNOME) | [Scripts Reference](Scripts-Reference.md#gnome-launch-systemsh) |
| `stop-system.sh` | Stop all containers | [Scripts Reference](Scripts-Reference.md#stop-systemsh) |
| `tty-perms.sh` | Set serial permissions | [Scripts Reference](Scripts-Reference.md#tty-permsh) |
| `pre_recording_test.sh` | Run diagnostics | [Scripts Reference](Scripts-Reference.md#pre_recording_testsh) |

### Key Topics
| Topic | Source | Description |
|-------|--------|---|
| IMU Data | Xsens | `/imu/data`, `/imu/mag`, `/heading` |
| Camera Data | RealSense | `/camera/color/image_raw`, `/camera/aligned_depth_to_color/image_raw` |
| LiDAR Data | Ouster | `/ouster/lidar_packets`, `/ouster/points` |
| GNSS Data | Emlid | `/fix`, `/fix_velocity` |

See complete topic list in [Technical Architecture](Technical-Architecture.md#topic-organization)

### Common Commands
```bash
# Record data
./launch-system.sh

# Stop recording
./stop-system.sh

# Check topics
ros2 topic list

# Monitor topic (IMU example)
ros2 topic hz /imu/data

# View recording
ros2 bag info rosbags/2026-*/

# Playback
ros2 bag play rosbags/2026-*/ --loop

# Run diagnostics
cd docker && bash pre_recording_test.sh
```

---

## **Learning Paths**

### Path 1: End User (Just Want to Record Data)
1. [Home](Home.md)
2. [Installation & Setup](Installation-Setup.md)
3. [User Manual](User-Manual.md)
4. [Recording Procedure](Recording-Procedure.md)
5. [Post-Recording Procedure](Post-Recording-Procedure.md)

### Path 2: System Administrator
1. [Installation & Setup](Installation-Setup.md) (full)
2. [Technical Architecture](Technical-Architecture.md)
3. [Networking](Networking.md)
4. [Pre-recording Checklist](Pre-recording-Checklist.md)
5. [Docker Images](Docker-Images.md)

### Path 3: Software Developer
1. [Developer Guide](Developer-Guide.md)
2. [Technical Architecture](Technical-Architecture.md)
3. [Tools & Dependencies](Tools-Libraries-Dependencies.md)
4. [Scripts Reference](Scripts-Reference.md)
5. [Docker Images](Docker-Images.md)

### Path 4: System Customization
1. [Technical Architecture](Technical-Architecture.md)
2. [Developer Guide](Developer-Guide.md)
3. [Tools & Dependencies](Tools-Libraries-Dependencies.md)
4. [Scripts Reference](Scripts-Reference.md)

---

## **Document Overview**

### Core Documentation (Created 2026-03-30)

| Document | Purpose | Audience | Length |
|----------|---------|----------|--------|
| [Home.md](Home.md) | Overview & navigation | All users | 1-2 min read |
| [User Manual](User-Manual.md) | Complete user guide | End users | 30-45 min read |
| [Installation & Setup](Installation-Setup.md) | Installation procedures | Administrators | 30-40 min read |
| [Technical Architecture](Technical-Architecture.md) | System design details | Developers & admins | 20-30 min read |
| [Tools & Dependencies](Tools-Libraries-Dependencies.md) | Technical stack reference | Developers | 15-25 min read |
| [Developer Guide](Developer-Guide.md) | Development reference | Developers | 30-45 min read |
| [Scripts Reference](Scripts-Reference.md) | Script documentation | Developers & admins | 20-40 min read |

### Existing Documentation (Reference)

- [Docker Images](Docker-Images.md)
- [Networking](Networking.md)
- [Pre-recording Checklist](Pre-recording-Checklist.md)
- [Recording Procedure](Recording-Procedure.md)
- [Post-Recording Procedure](Post-Recording-Procedure.md)
- [Steam Deck](Steam-Deck.md)
- [Troubleshooting](Troubleshoot.md)

---

## **Related Resources**

### External Documentation
- [ROS2 Jazzy Docs](https://docs.ros.org/en/jazzy/)
- [Docker Documentation](https://docs.docker.com/)
- [Ubuntu Server Guide](https://ubuntu.com/server/docs)

### Sensor Manufacturers
- [Xsens IMU](https://www.xsens.com/)
- [Intel RealSense](https://www.intelrealsense.com/)
- [Ouster LiDAR](https://www.ouster.com/)
- [Emlid Reach](https://emlid.com/reach/)

---

## **Document Versions**

| Document | Last Updated | Status |
|----------|---|---|
| Home.md | 2026-03-30 | Updated with new documentation links |
| User Manual.md | 2026-03-30 | Complete |
| Installation-Setup.md | 2026-03-30 | Complete |
| Technical-Architecture.md | 2026-03-30 | Complete |
| Tools-Libraries-Dependencies.md | 2026-03-30 | Complete |
| Developer-Guide.md | 2026-03-30 | Complete |
| Scripts-Reference.md | 2026-03-30 | Complete |

---

## **Navigation Tips**

- Use **Ctrl+F** to search within documents
- Click document links to jump between sections
- Return here using the **Documentation Index** link
- Check the [Home](Home.md) page for quick navigation
- Use table of contents at top of each document

---

**Created**: 2026-03-30  
**For corrections or suggestions**, please refer to the [Developer Guide](Developer-Guide.md#contributing-changes)  
**Questions?** Check [Troubleshooting](Troubleshoot.md) or relevant section
