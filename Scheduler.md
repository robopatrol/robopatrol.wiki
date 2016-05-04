# Setup
In order to use the Scheduler you need to resolve some python dependencies.

Add the robopatrol repository
This is only required to resolve system-dependencies (Python specific dependencies):<br>
Create the file: `/etc/ros/rosdep/sources.list.d/10-robopatrol.list` having the following content<br>
```yaml https://raw.githubusercontent.com/robopatrol/rosdistro/master/rosdep/python.yaml```

Update your rosdep repository cache:<br>
```sh
rosdep update
```

If you have not already done so, go to your catkin workspace, build it and source the setup file:<br>
```sh
cd catkin_ws
catkin_make
. devel/setup.bash
```

Now you should be able to resolve and install the dependencies declared in the [package.xml](https://github.com/robopatrol/robopatrol/blob/master/package.xml):
```sh
rosdep install robopatrol
```

Since the apscheduler has a broken pip package, we have to install it from source:
```sh
sudo pip install git+https://github.com/agronholm/apscheduler.git
```
Hopefully we can remove this last task in the near future as the owner [announced](https://github.com/agronholm/apscheduler/issues/130#issuecomment-212179008) to release the fixed code soon

# Usage
Make sure the [Robopatrol-Server](https://github.com/robopatrol/robopatrol-server) is up and running! It does not matter if the server is running in docker context or not. Assuming you worked through the setup, you can run the scheduler like this:
```sh
rosrun robopatrol scheduler
```
# Write your own job
The initialization part is pretty hard coded at the moment.