# Documentation Index

## Complete Documentation Map for FRUC Dataset Apparatus

---

## **Getting Started**

### For End Users
1. **[Home](Home)** Start here
   - Overview and quick navigation
   - System summary and key features
   - Prerequisites

2. **[User Manual](User-Manual)** Core user guide
   - Hardware and software requirements
   - Installation walkthrough
   - Configuration guides
   - Recording procedures
   - Post-recording workflows
   - Troubleshooting for users

3. **[Installation & Setup](Installation-Setup)** Detailed setup
   - System preparation
   - Docker installation
   - Sensor configuration
   - Container building
   - Verification procedures
   - Post-installation configuration

### For Your First Recording
1. Read: [User Manual - Quick Start](User-Manual#recording-your-first-dataset)
2. Setup: [Installation & Setup](Installation-Setup)
3. Configure: [User Manual - Configuration](User-Manual#configuration)
4. Record: [User Manual - Recording](User-Manual#recording-your-first-dataset)

---

## **System Architecture & Design**

### Understanding the System
1. **[Technical Architecture](Technical-Architecture)** System design
   - High-level architecture overview
   - Container structure and roles
   - Data flow pipelines
   - Topic organization
   - Time synchronization
   - Network architecture
   - Performance characteristics
   - Hardware requirements

2. **[Tools, Libraries & Dependencies](Tools-Libraries-Dependencies)** Technical stack
   - Programming languages used
   - ROS2 frameworks
   - Sensor drivers and packages
   - Build tools and compilation
   - Communication protocols
   - Version compatibility matrix
   - Dependency tree visualization

### Sensor-Specific Details
- IMU Sensor: Xsens (see [Technical Architecture](Technical-Architecture#xsens-imu-container))
- LiDAR: Ouster (see [Technical Architecture](Technical-Architecture#ouster-lidar-container))
- Camera: RealSense (see [Technical Architecture](Technical-Architecture#realsense-container))
- GNSS: Emlid (see [Technical Architecture](Technical-Architecture#emlid-gnss-container))

---

## **For Developers**

### Development Resources
1. **[Developer Guide](Developer-Guide)** Comprehensive developer reference
   - Project structure overview
   - Adding new sensors
   - Working with ROS2 launch files
   - Modifying launch system scripts
   - Building custom containers
   - Debugging techniques
   - Contributing guidelines
   - Performance optimization

2. **[Scripts Reference](Scripts-Reference)** Script documentation
   - Main launch scripts (launch-system.sh, gnome-launch-system.sh)
   - Stop scripts (stop-system.sh, gnome-stop-system.sh)
   - Specialized scripts (tty-perms.sh, pre_recording_test.sh)
   - Container control scripts
   - Python utility scripts
   - Usage patterns and examples

### How To...
- **Add a new sensor**: See [Developer Guide - Adding New Sensor](Developer-Guide#adding-a-new-sensor)
- **Modify launch files**: See [Developer Guide - Working with ROS2](Developer-Guide#working-with-ros2-launch-files)
- **Create custom containers**: See [Developer Guide - Building Custom Containers](Developer-Guide#building-custom-containers)
- **Debug issues**: See [Developer Guide - Troubleshooting](Developer-Guide#troubleshooting-common-issues)
- **Optimize performance**: See [Developer Guide - Performance Optimization](Developer-Guide#performance-optimization)

---

## **Configuration & Operation**

### Pre-Recording
- **[Pre-recording Checklist](Pre-recording-Checklist)** Verification steps
- **[Scripts Reference - pre_recording_test.sh](Scripts-Reference#pre_recording_testsh)** Automated testing

### Recording Operations
- **[Recording Procedure](Recording-Procedure)** Step-by-step recording guide
- **[User Manual - Recording Your First Dataset](User-Manual#recording-your-first-dataset)** Detailed recording walkthrough

### Post-Recording
- **[Post-Recording Procedure](Post-Recording-Procedure)** Data handling and processing
- **[User Manual - After Recording](User-Manual#after-recording)** Data verification and playback

### Networking
- **[Networking](Networking)** Network setup and configuration

---

## **Platform-Specific Guides**

### Steam Deck
- **[Steam Deck](Steam-Deck)** SteamDeck-specific deployment
- Hardware mapping and button configuration
- Desktop environment setup

### Docker
- **[Docker Images](Docker-Images)** Container definitions
- Dockerfile documentation
- Image building procedures

---

## **Troubleshooting & Support**

### General Troubleshooting
- **[Troubleshooting](Troubleshoot)** Common issues and solutions
- **[Developer Guide - Troubleshooting](Developer-Guide#troubleshooting-common-issues)** for developers

### By Problem Type
| Issue | First Check |
|-------|---|
| Installation Problems | [Installation & Setup](Installation-Setup#troubleshooting-installation) |
| Sensor Not Found | [User Manual - Troubleshooting](User-Manual#troubleshooting) |
| Recording Issues | [User Manual - Troubleshooting](User-Manual#troubleshooting) |
| Docker Problems | [Developer Guide - Debugging](Developer-Guide#debugging-tips) |
| Network Issues | [Networking](Networking) |
| Script Errors | [Scripts Reference](Scripts-Reference) |

---

## **Quick Reference**

### Key Scripts
| Script | Purpose | Documentation |
|--------|---------|---|
| `launch-system.sh` | Start recording (KDE) | [Scripts Reference](Scripts-Reference#launch-systemsh) |
| `gnome-launch-system.sh` | Start recording (GNOME) | [Scripts Reference](Scripts-Reference#gnome-launch-systemsh) |
| `stop-system.sh` | Stop all containers | [Scripts Reference](Scripts-Reference#stop-systemsh) |
| `tty-perms.sh` | Set serial permissions | [Scripts Reference](Scripts-Reference#tty-permsh) |
| `pre_recording_test.sh` | Run diagnostics | [Scripts Reference](Scripts-Reference#pre_recording_testsh) |

### Key Topics
| Topic | Source | Description |
|-------|--------|---|
| IMU Data | Xsens | `/imu/data`, `/imu/mag`, `/heading` |
| Camera Data | RealSense | `/camera/color/image_raw`, `/camera/aligned_depth_to_color/image_raw` |
| LiDAR Data | Ouster | `/ouster/lidar_packets`, `/ouster/points` |
| GNSS Data | Emlid | `/fix`, `/fix_velocity` |

See complete topic list in [Technical Architecture](Technical-Architecture#topic-organization)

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
1. [Home](Home)
2. [Installation & Setup](Installation-Setup)
3. [User Manual](User-Manual)
4. [Recording Procedure](Recording-Procedure)
5. [Post-Recording Procedure](Post-Recording-Procedure)

### Path 2: System Administrator
1. [Installation & Setup](Installation-Setup) (full)
2. [Technical Architecture](Technical-Architecture)
3. [Networking](Networking)
4. [Pre-recording Checklist](Pre-recording-Checklist)
5. [Docker Images](Docker-Images)

### Path 3: Software Developer
1. [Developer Guide](Developer-Guide)
2. [Technical Architecture](Technical-Architecture)
3. [Tools & Dependencies](Tools-Libraries-Dependencies)
4. [Scripts Reference](Scripts-Reference)
5. [Docker Images](Docker-Images)

### Path 4: System Customization
1. [Technical Architecture](Technical-Architecture)
2. [Developer Guide](Developer-Guide)
3. [Tools & Dependencies](Tools-Libraries-Dependencies)
4. [Scripts Reference](Scripts-Reference)

---

## **Document Overview**

### Core Documentation (Created 2026-03-30)

| Document | Purpose | Audience | Length |
|----------|---------|----------|--------|
| [Home](Home) | Overview & navigation | All users | 1-2 min read |
| [User Manual](User-Manual) | Complete user guide | End users | 30-45 min read |
| [Installation & Setup](Installation-Setup) | Installation procedures | Administrators | 30-40 min read |
| [Technical Architecture](Technical-Architecture) | System design details | Developers & admins | 20-30 min read |
| [Tools & Dependencies](Tools-Libraries-Dependencies) | Technical stack reference | Developers | 15-25 min read |
| [Developer Guide](Developer-Guide) | Development reference | Developers | 30-45 min read |
| [Scripts Reference](Scripts-Reference) | Script documentation | Developers & admins | 20-40 min read |

### Existing Documentation (Reference)

- [Docker Images](Docker-Images)
- [Networking](Networking)
- [Pre-recording Checklist](Pre-recording-Checklist)
- [Recording Procedure](Recording-Procedure)
- [Post-Recording Procedure](Post-Recording-Procedure)
- [Steam Deck](Steam-Deck)
- [Troubleshooting](Troubleshoot)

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
- Check the [Home](Home) page for quick navigation
- Use table of contents at top of each document

---

**Created**: 2026-03-30  
**For corrections or suggestions**, please refer to the [Developer Guide](Developer-Guide#contributing-changes)  
**Questions?** Check [Troubleshooting](Troubleshoot) or relevant section
