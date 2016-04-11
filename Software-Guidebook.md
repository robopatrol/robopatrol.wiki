# The vision of Robo-Patrol

Robo-Patrol is a multirole, adaptive little robot helper for anybody's household. He maps the layout of his family's house by itself as he curiously explores his surroundings. He ventures out on his patrols, checking if everything is as expected. Especially useful when nobody is home.

Robo-Patrol connects to your WiFi network and provides an easy-to-use interface on any device. Pictures, live video, and patrol reports are only a click or tap away.

# Goals and Functionality

> TODO: Link to user-stories here...

Our goal is to create a fun robot-companion that requires very little configuration, and can be used by anyone with a web browser.

## Features

- Robo-Patrol can automatically explore and map his surroundings.
- The robot creates automatically generates patrolling routes and schedules.
- Continuously, the map is kept up-to-date as changes are detected during patrolling.

For more advanced features, there's an interactive UI, where the user can:
- edit the robots patrolling schedules
- view reports that show what happened in previous patrols
- capture photos or videos during the patrol
- set patrol routes manually

# Context

The hardware basis for Robo-Patrol is the Roomba-like [Turtlebot](http://www.turtlebot.com). The bot runs [ROS (Robot Operating System)](http://www.ros.org), an Ubuntu-based collection of tools and frameworks for robotics.

Our Robo-Patrol project has two main tasks:
* Interface with ROS to control the robots movements, camera, and other built-in hardware.
* Provide a user-facing application that provides information and configuration options.

# Quality Attributes

> TODO

# Principles

* All code changes are peer-reviewed.
 * Author creates pull request. ([GitHub documentation](https://help.github.com/categories/collaborating-on-projects-using-issues-and-pull-requests/))
 * Any other team member can approve and/or merge pull requests.
* Documentation (especially developer documentation) should always be kept up-to-date.

# Architecture

The main parts of the application run on the Turtlebot's Ubuntu machine:
* The robot is controlled using modules called ROS (Robot OS) "nodes".
* A static web-server serves an JavaScript based web-application that provides all GUI-based features for the end-user.

![Architecture](img/Architecture.png)

Usability and easy set-up is an integral part of the products vision. Only a WiFi connection for the robot and a web browser are required to use Robo-Patrol.

Our web server stores central information such as maps, patrol schedules, images, etc. It provides access to these resources to various other components via a REST interface.

## ROS Architecture Details

The ROS bridge is the main interface for our application. It provides access to ROS functionality modules (called "nodes"). The communication runs on WebSockets. This can be integrated into our JavaScript application using the (roslib)[http://wiki.ros.org/roslib].

A name service provides access to all registered nodes.
Nodes store arbitrary data structures on the parameter server.

Communication between nodes via topics (message streams) is asynchronous.
Services are synchronous remote procedure calls.

![ROS Computation Graph Architecture](https://github.com/DeeVeX/Robo-Patrol/blob/master/ROSComputationGraph.png)

# Deployment

> TODO: How to install all software components onto a Turtlebot?