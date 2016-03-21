Charging of a Turtlebot is done via Kobuki Framework. Using Kobuki, it is also possible to charge not only the robot but also the connected notebook. The actual charging count of the computer and the robot can be read via publisher / subscriber:

Notebook charging percentage:
```**Import file:** smart_battery_message.msg
```**Topic:** /laptop_charge

Robot charging percentage:
```**Import file:** kobuki_msg.msg
```**Topic:** /mobile_base/sensors/core


Kobuki also provides an out-of-the-box-function "autoDockingGoal" if the robot is located near the docking station (±1m range). The little bugger will navigate itself with the help of three IR blaster located on top of the station.