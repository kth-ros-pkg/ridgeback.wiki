# Dependencies

```
sudo apt-get install ros-kinetic-amcl \
                     ros-kinetic-gmapping \
                     ros-kinetic-interactive-marker-twist-server \
                     ros-kinetic-lms1xx \
                     ros-kinetic-map-server \
                     ros-kinetic-robot-localization \
                     ros-kinetic-rosserial \
                     ros-kinetic-rosserial-server \
                     ros-kinetic-serial \
                     ros-kinetic-teleop-twist-joy
```


# Create the ridgeback ROS Workspace
Run the following commands in a terminal:

```
mkdir -p ridgeback_depends_ws/src
cd ridgeback_depends_ws/src
catkin_init_workspace
cd ..
catkin_make
echo "export RIDGEBACK_WS='$(pwd)'" >> ~/.bashrc
echo "source $(pwd)/devel/setup.bash" >> ~/.bashrc
bash
```


# Clone and build the ridgeback ROS package

```
bash
cd $RIDGEBACK_WS/src
git clone https://github.com/kth-ros-pkg/ridgeback.git
cd $RIDGEBACK_WS/
catkin_make -DCMAKE_BUILD_TYPE=Release
```


# Checkout recent changes in the ridgeback package:

**Warning**: this will erase any changes you have made to the original ridgeback package. Hence, save any changes made to the repo before running the commands shown below.

```
cd $RIDGEBACK_WS
rm -rf build/ devel/
cd src/
rm -rf ridgeback
git clone https://github.com/kth-ros-pkg/ridgeback.git
cd $RIDGEBACK_WS
catkin_make -DCMAKE_BUILD_TYPE=Release
```
                     