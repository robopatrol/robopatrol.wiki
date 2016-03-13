# Robo-Patrol

## Technologies & Tools

* Hardware: TurtleBot 2 (http://www.turtlebot.com/)
* TurtleBot runs Ubuntu with ROS (http://wiki.ros.org/)
* Programming Language: Python (IDE: PyCharm)

# Install
1. Install ROS for Ubuntu (experimental instructions available for OSX): http://wiki.ros.org/indigo/Installation/Ubuntu
2. In addition, you will need to install the following debs for TurtleBot (as described [here] (http://wiki.ros.org/turtlebot/Tutorials/indigo/Turtlebot%20Installation#turtlebot.2BAC8-Tutorials.2BAC8-indigo.2BAC8-Debs_Installation.Debs_Installation) )

 ```
 sudo apt-get install ros-indigo-turtlebot ros-indigo-turtlebot-apps ros-indigo-turtlebot-interactions ros-indigo-turtlebot-simulator ros-indigo-kobuki-ftdi ros-indigo-rocon-remocon ros-indigo-rocon-qt-library ros-indigo-ar-track-alvar-msgs
 ```
3. For convenience, you may wish to source your setup.sh script from your .bashrc so that your environment is ready as soon as you log in. e.g.

 ```
 echo "source /opt/ros/indigo/setup.bash" >> ~/.bashrc
 ```

## Run

### ROS

```bash
roscore
```

### Turtle Simulation:

```bash
rosrun turtlesim turtlesim_node
```

### [Stage Simulation] (http://wiki.ros.org/turtlebot_stage/Tutorials/indigo/Bring%20up%20TurtleBot%20in%20stage):

```roslaunch turtlebot_stage turtlebot_in_stage.launch```

### [Gazebo Simulation] (http://wiki.ros.org/turtlebot_gazebo/Tutorials/indigo/Gazebo%20Bringup%20Guide)

Preparation: install additional deps


```sudo apt-get install ros-indigo-turtlebot-apps ros-indigo-turtlebot-rviz-launchers```

Start Gazebo
```roslaunch turtlebot_gazebo turtlebot_world.launch  ```

To control the bot, either: 
* In an additional terminal, start the keyboard control:
```roslaunch turtlebot_teleop keyboard_teleop.launch```
* Or start our own, as described below

##Robo patrol:
Change into your workspace folder/git root, e.g. ```cd /RoboPatrol ```

### Build and execute robopatrol:

```bash
catkin_make
source devel/setup.bash
rosrun robopatrol robopatrol
```
Or run the script:

```bash
python src/robopatrol/scripts/robopatrol
```

### Running the tests

```sh
source devel/setup.bash
catkin_make run_tests
```
Run tests with code coverage:

```sh
./devel/env.sh nosetests --where=src/robopatrol --with-coverage --cover-erase --cover-package=robopatrol
```

### Tutorials/Sample Codes

https://github.com/markwsilliman/turtlebot