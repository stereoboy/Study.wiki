
### `ROS_LOCALHOST_ONLY=`
* https://github.com/micro-ROS/micro-ROS-Agent/issues/49


### `tcpdump`
* https://docs.ros.org/en/rolling/Tutorials/Advanced/Security/Examine-Traffic.html

```
sudo apt install tcpdump
```
```
sudo tcpdump -X -i any udp port 7400
```
```
# In terminal 1:
ros2 run demo_nodes_cpp talker --ros-args --enclave /talker_listener/talker
```
```
# In terminal 2:
ros2 run demo_nodes_cpp listener --ros-args --enclave /talker_listener/listener
```

### `lsof -iUDP` or `ss -uap`
* https://answers.ros.org/question/327228/ros2-what-does-the-discovery-multicast-port-do/
* https://zetawiki.com/wiki/Bash:_ss:_command_not_found

```
sudo apt install iproute2
ss -uap
```