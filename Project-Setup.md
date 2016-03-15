# Project Setup

Create a catkin workspace (e.g. in you home directory):
```sh
mkdir -p catkin_ws/src
cd catkin_ws
catkin_init_workspace ./src
```

Clone the robopatrol github repository into the src-folder of your catkin workspace
```sh
git clone git@github.com:DeeVeX/Robo-Patrol.git src/robopatrol
```

# Build packages

To build all packages in the catkin workspace, change into your catkin_ws folder and run

```sh
catkin_make
```

# Running the tests

To run the tests for all packages and show test results, change into your catkin_ws folder and run

```sh
catkin_make run_tests
catkin_test_results
```
