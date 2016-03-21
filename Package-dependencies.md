Edit the ```package.xml``` and add a build and run dependency (e.g. ```geometry_msg```):

```xml
<package>
  <name>robopatrol</name>
  ...
  <build_depend>geometry_msgs</build_depend>
  <run_depend>geometry_msgs</run_depend>
  ...
</package>
```
Additional add the dependency in the ```CMakeLists.txt``` file in the ```find_package``` function:

```sh
...
find_package(catkin REQUIRED COMPONENTS
  geometry_msgs
  rospy
)
...
```