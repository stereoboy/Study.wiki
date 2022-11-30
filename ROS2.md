## References
* https://design.ros2.org/

### Youtube 강좌
[<img src="https://img.youtube.com/vi/X9uYIumhU8E/0.jpg" alt="drawing" width="640"/>](https://youtu.be/X9uYIumhU8E)

  * https://www.youtube.com/watch?v=X9uYIumhU8E&list=PLieE0qnqO2kTNCznjLX_AaXe2hNJ-IpVQ
  * https://puzzling-cashew-c4c.notion.site/ROS-2-fdf98ed40c4e4bd386a8f1c5b76984a4

### Tutorials
* Official basic tutorials: https://docs.ros.org/en/humble/Tutorials.html
  * https://github.com/ros/ros_tutorials/tree/humble
* Robot Industrial Workshop: https://ros2-industrial-workshop.readthedocs.io/en/latest/
  * https://ros2-industrial-workshop.readthedocs.io/en/latest/_source/navigation/ROS2-Turtlebot.html
* Ros industrial: https://github.com/ros-industrial
  * Workshop repository: https://github.com/ros-industrial/ros2_i_training
### Gazebo
* Install: https://gazebosim.org/docs/garden/install_ubuntu

### Tips
```
rosdep install -i --from-path src --rosdistro humble -y
colcon build --syslink-install
colcon build --symlink-install --packages-select
```

```
rqt_graph
ros2 topic list
ros2 topic info /cmd_vel
ros2 interface show geometry_msgs/Twist

```

#
* https://puzzling-cashew-c4c.notion.site/ROS-2-Node-Package-9093c602cb5c466b94071eb096375b54
* https://ros.org/reps/rep-2005.html