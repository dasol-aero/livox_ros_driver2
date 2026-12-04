```bash
# livox_ros_driver2 (Mid-360, after Livox-SDK2)
mkdir -p ~/ws_livox_ros_driver2/src/
cd ~/ws_livox_ros_driver2/src/
git clone https://github.com/dasol-aero/livox_ros_driver2.git -b dasol/dsfusion
cd ~/ws_livox_ros_driver2/src/livox_ros_driver2/
source /opt/ros/jazzy/setup.bash
./build.sh jazzy
```

```bash
# time sync report in CustomMsg (xfer_format 1): rsvd = [time type, 2, 0]
# time type (Livox-SDK2 codes): 0 none, 1 gPTP or PTP, 2 GPS, 255 changed within the frame
source ~/ws_livox_ros_driver2/install/setup.bash
ros2 topic echo --field rsvd /livox/lidar
```
