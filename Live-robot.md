## Network setup (IMPORTANT)
Before going through this section make sure that the network settings of both your PC and Ridgeback have been configured as described in [Getting started](https://github.com/kth-ros-pkg/ridgeback/wiki/Getting-started) and [Network setup](https://github.com/kth-ros-pkg/ridgeback/wiki/Network-setup)


## Visualization in Rviz
Run the following command to visualize the robot in Rviz:

```
roslaunch ridgeback_viz view_robot.launch
```


## Topics published by the real robot
To visualize the topics being published by the real robot at the moment:

```
rostopic list
```
