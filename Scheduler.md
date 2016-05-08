# Setup
In order to use the Scheduler you need to resolve some python dependencies.

Add the robopatrol repository
This is only required to resolve system-dependencies (Python specific dependencies):<br>
```sh
sudo sh -c "echo \"yaml https://raw.githubusercontent.com/robopatrol/rosdistro/master/rosdep/python.yaml\" > /etc/ros/rosdep/sources.list.d/10-robopatrol.list"
```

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

Now you should be able to resolve and install the dependencies declared in the [package.xml]:
```sh
rosdep install robopatrol
```

<br>
Since the apscheduler has a broken pip package, we have to install it from source:<br>
Upgrade pip first...
```sh
sudo pip install -U pip
hash -r
```
...and install the scheduler:
```sh
sudo pip install git+https://github.com/agronholm/apscheduler.git
```
Hopefully we can remove this last task in the near future as the owner [announced][issuecomment] to release the fixed code soon

# Usage
Make sure the [Robopatrol-Server] is up and running! It does not matter if the server is running in docker context or not.

Assuming you worked through the setup, you can run the scheduler like this:
```sh
rosrun robopatrol scheduler
```
# Write your own job
The initialization part is pretty hard coded at the moment. (I do not like it. But it works for the moment.)
Your job is initialized in the [scheduler][schedulerscript] script. There are two sections you have to extend.

To define your own job you can write a python function inside the designated section. Name your function as descriptive as possible:
```python
######################################################################################################
#CREATE YOUR FUNCTIONS FOR YOUR SCHEDULED JOB
def my_job():
    print('Tick! The time is: %s' % datetime.now())


#SCHEDULER FUNCTION SECTION END
#######################################################################################################
```
As we carry meta-data, we need to add them in the second section. Just follow my example. Note that you need to add your function to the "name" entry:
```python
######################################################################################################
#ADD YOUR JOB HERE.
job_listdict = [
    {
        "name": my_job,
        "description": "Testjob, which tests the scheduler. (Remove as soon as this script is productive)",
        "cron": "*/5 * * * * *"
    }#,
#    {
#        "name": my_function,
#        "description": "COPY ME ( I AM LE TEMPLATE)",
#        "cron": "* * * * * *"
#    }
]
# END JOB SECTION
######################################################################################################
```

#Cron
The cron string has the following format:

|second|minute|hour|day|month|day_of_week|
| :---: |:---:| :---:| :---: |:---:| :---:|
|*|*|*|*|*|*|

The format of the cron elements (*) are defined by the creator of the apscheduler.

Reference: https://apscheduler.readthedocs.io/en/v2.1.2/cronschedule.html

[package.xml]: https://github.com/robopatrol/robopatrol/blob/master/package.xml
[issuecomment]: https://github.com/agronholm/apscheduler/issues/130#issuecomment-212179008
[Robopatrol-Server]: https://github.com/robopatrol/robopatrol-server
[schedulerscript]: https://github.com/DeeVeX/robopatrol/blob/master/scripts/scheduler