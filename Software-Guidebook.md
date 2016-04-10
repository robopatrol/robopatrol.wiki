# The vision of Robo-Patrol

Back in 1921 the young Czech writer Karl Čapek invented not just a word, but an idea to change the lives of all men to come: the robot.
Literally meaning “hard work”, the robot was thought to do any task given.
In the following years robots revolutionized nearly every industrial business and lived up to his legacy. But, there were also other interpretations of a robot. The machines should rather be autonomous, friendly and serve the personal needs of his masters. While this sounds more like modern slavery, a robot should be the new best friend of men. This exactly where Robo-Patrol comes into play.

A Robo-Patrol bot is a multirole, adaptive little helper in everybody's household. He maps the layout of his family's house by itself as he is curiously, exploring his surrounding. Whenever he feels like it is needed, he ventures out into the wilds of his home, checking if everything is as expected and his beloved folks are alright. Like man's best friend of yesteryear, one could also give him orders that he will obey... if he feels like it. If one treats himself right, he might also serve you some cold beverages.
But no just that, the little bugger is also smart! With built-in face recognition he knows exactly which room belongs to whom in the house. Making dispatching letters and packages a breeze.
One thing a Robo-Patrol bot can’t do is to take over the world. Because that is not what friends usually do. Probably.

## Features
- The robot can automatically map his surroundings and create patrolling routes and schedules
- Continuously the map is kept up-to-date

For more advanced features, there's an interactive UI, where a user can:
- edit the robots patrolling schedules
- view what happened in past patrols
- capture photos or videos during the patrol
- set patrol routes manually

# Architecture

The main parts of the application run on the Turtlebot's Ubuntu machine. The robot is controlled using modules called ROS (Robot OS) "nodes". A static web-servers serves an JavaScript based web-application that provides all GUI-based features to the end-user.

![Architecture](../img/Architecture.png)

## ROS Architecture Details

A name service provides access to all registered nodes.
Nodes store arbitrary data structures on the parameter server.

Communication between nodes via topics (message streams) is asynchronous.
Services are synchronous remote procedure calls.

![ROS Computation Graph Architecture](https://github.com/DeeVeX/Robo-Patrol/blob/master/ROSComputationGraph.png)