# Simultaneous Mapping And Localisation (SLAM) with Robopatrol

   ```sh
   cd ~/catkin_ws
   source devel/setup.bash
   roslaunch robopatrol simulation.launch
   ```
This launches Gazebo Simulator with a map_server and gmapping for SLAM.
The robot patrols the map autonomously. Gmapping registers scan and tf messages.

Save the map to a bitmap file:
   ```sh
   cd ~/catkin_ws/src/robopatrol/src/slam
   python createMap.py
   ```
Alternative with map_server node:
   ```sh
   rosrun map_server map_saver
   ```

# Explore and map with ROSBAG

## Recording map data

1.  Start roscore

    ```sh
    roscore
    ```

2.  Launch Gazebo Simulator with our map in another terminal. Specify the path to your local testmap.

    ```sh
    roslaunch turtlebot_gazebo turtlebot_world.launch world_file:=/home/$user/catkin_ws/src/robopatrol/resources/testmap/testmap.world
    ```

3.  (Optionally) Launch RViz in a third terminal.

    ```sh
    rosrun rviz rviz
    ```

4.  Bring up Robopatrol autonomous driving in another terminal.

    ```sh
    cd ~/catkin_ws/
    source devel/setup.bash
    rosrun robopatrol robopatrol
    ```
    select mode a (autonomous)


5.  Start yet another terminal and record the sensor messages with rosbag.

    ```sh
    cd ~/catkin_ws/src/robopatrol
    rosbag record -O robopatrol.bag scan tf
    ```
    Let it run for a while. Terminate the recording process (Ctrl-C).

6.  You can consult the metadata of your recording:

    ```sh
    rosbag info robopatrol.bag
    ```

## Building the map

7.  Terminate Gazebo Simulator and RViz before you continue.

8.  Set the ROS parameter 'simulation time':

    ```sh
    rosparam set use_sim_time true
    ```

9.  Start gmapping:

    ```sh
    rosrun gmapping slam_gmapping
    ```

10. In another terminal play back the recorded data:

    ```sh
    cd ~/catkin_ws/src/robopatrol
    rosbag play --clock robopatrol.bag
    ```
    Sit back and let it run.

11. After the playback is finished and without stopping slam_gmapping, run the map_saver node from the package map_server:

    ```sh
    cd ~/catkin_ws/src/robopatrol
    rosrun map_server map_saver
    ```
    slam_gmapping has created two files:
    - map.pgm       is the map in bitmap format
    - map.yaml      contains map metadata
