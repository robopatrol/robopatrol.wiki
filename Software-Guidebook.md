## Contents
> Not fully completed chapters are written in _italic_

- [[The vision of Robo-Patrol|software-guidebook#the-vision-of-robo-patrol]]
- _[[Goals and Functionality|software-guidebook#goals-and-functionality]]_
  - [[Features|software-guidebook#features]]
  - [[User Stories|software-guidebook#user-stories]]
- [[Context|software-guidebook#context]]
- _[[Quality Attributes|software-guidebook#quality-attributes]]_
- [[Principles|software-guidebook#principles]]
  - [[Testing|software-guidebook#testing]]
- [[Architecture|software-guidebook#architecture]]
  - [[REST Server|software-guidebook#rest-server]]
  - [[Client Web application|software-guidebook#client-web-application]]
  - [[ROS Bridge and Nodes|software-guidebook#ros-bridge-and-nodes]]
- _[[Deployment|software-guidebook#deployment]]_

# The vision of Robo-Patrol

Robo-Patrol is a multirole, adaptive little robot helper for anybody's household. He maps the layout of his family's house by itself as he curiously explores his surroundings. He ventures out on his patrols, checking if everything is as expected. Especially useful when nobody is home.

Robo-Patrol connects to your WiFi network and provides an easy-to-use interface on any device. Pictures, live video, and patrol reports are only a click or tap away.

# Goals and Functionality

Our goal is to create a fun robot-companion that requires very little configuration, and can be used by anyone with a web browser.

## Features

- Robo-Patrol can automatically explore and map his surroundings.
- The robot follows user-defined patrolling routes and schedules.
- Continuously, the map is kept up-to-date as changes are detected during patrolling.

For more advanced features, there's an interactive UI, where the user can:
- edit the robots patrolling schedules
- view reports that show what happened in previous patrols
- capture photos or videos during the patrol
- set patrol routes manually

## User Stories

These are the main user stories, ordered by priority. Each Story is broken down into smaller tasks during Sprint Plannings.

* [RP-10 On command, the robot explores and maps his surroundings](https://robopatrol.myjetbrains.com/youtrack/issue/RP-10)
* [RP-9 The robot knowns where his charging station is located](https://robopatrol.myjetbrains.com/youtrack/issue/RP-9)
* [RP-57 Bot drives a route defined by user](https://robopatrol.myjetbrains.com/youtrack/issue/RP-57)
* [RP-16 The user can access the GUI](https://robopatrol.myjetbrains.com/youtrack/issue/RP-16)
* [RP-49 User can set waypoints on a map](https://robopatrol.myjetbrains.com/youtrack/issue/RP-49)
* [RP-37 During a patrol, the turtlebot takes photos or video](https://robopatrol.myjetbrains.com/youtrack/issue/RP-37)


# Context

The hardware basis for Robo-Patrol is the Roomba-like [Turtlebot](http://www.turtlebot.com). The bot runs [ROS (Robot Operating System)](http://www.ros.org), an Ubuntu-based collection of tools and frameworks for robotics.

Our Robo-Patrol project has two main tasks:
* Interface with ROS to control the robots movements, camera, and other built-in hardware.
* Provide a user-facing application that provides information and configuration options.

# Quality Attributes

> TODO

# Principles

* All code changes shall be peer-reviewed.
  * Author creates pull request. ([GitHub documentation](https://help.github.com/categories/collaborating-on-projects-using-issues-and-pull-requests/))
  * Any other team member can approve and/or merge pull requests.
* Documentation (especially developer documentation) shall always be kept up-to-date.
* All pull requests shall run a successful build on the Continuous Integration server.

## Testing

Testing has proven to be a challenge when interfacing with Robot-APIs directly.

* Code shall be covered by unit tests whenever possible.
* Because physical robot hardware is not always available, end-to-end robot tests are performed on the simulator. We have arranged periodical meeting where access to an actual robot is possible.

# Architecture

The main parts of the application run on the Turtlebot's Ubuntu machine:
* A REST server acts as the central storage of configuration and other shared resources. ([Repository](https://github.com/robopatrol/robopatrol-server))
* A static web-server serves an JavaScript based client-side web application that provides all GUI-based features for the end-user. ([Repository](https://github.com/robopatrol/robopatrol-webapp))
* The robot is controlled using Python modules called ROS Nodes (Robot OS Nodes). ([Repository](https://github.com/robopatrol/robopatrol))

![Architecture](img/Architecture.png)

Usability and easy set-up is an integral part of the products vision. Only a WiFi connection for the robot and a web browser are required to use Robo-Patrol.

## REST Server

The REST server stores central resources such as maps, patrol schedules, images, etc.

The Java-based technology stack of the REST server consists of:
* Java SE based embedded HTTP server, provided by [`com.sun.net.httpserver`](https://docs.oracle.com/javase/8/docs/jre/api/net/httpserver/spec/com/sun/net/httpserver/package-summary.html). No Java application server is used, which facilitates development and deployment.
* [`Jersey`](https://jersey.java.net) implementation of the [`JAX-RS`](https://jax-rs-spec.java.net) specification.
* [`MOXy`](https://jersey.java.net/documentation/latest/media.html#json.moxy) as a POJO to JSON mapper. All REST resources all modeled in Java and JSON can be generated automatically.
* [`MapDB`](http://www.mapdb.org) as a fast and lean storage layer. The use of the `java.util.Map` interface as the API to the persistent storage layer is very interesting and has proven be very effective at covering the needs of this project.

## Client Web Application

The web application is written in JavaScript and using the framework [Aurelia](http://aurelia.io/). 

Aurelia follows the ES 2016 standard and offers features such as two-way data binding, has a broad language support and is easily testable. Thanks to Aurelia’s ES 2016 support modern JavaScript can be utilized, which then gets translated to a previous version of JavaScript, so that slightly older or non-standard-compliant browsers can still run the application.

The resources are fetched from the server via REST, and it communicates with the TurtleBot via [ROS Topics](http://wiki.ros.org/Topics).

## ROS Bridge and Nodes

The ROS bridge is the main interface for our application. It provides access to ROS functionality modules (called "nodes"). The communication runs on WebSockets. This can be integrated into our JavaScript application using the (roslib)[http://wiki.ros.org/roslib].

A name service provides access to all registered nodes.
Nodes store arbitrary data structures on the parameter server.

Communication between nodes via topics (message streams) is asynchronous.
Services are synchronous remote procedure calls.

![ROS Computation Graph Architecture](img/ROSComputationGraph.png)

# Release / Deployment

The modules (ROS nodes, REST server, web app) are released as Docker images. All images are published on the [Docker Hub](https://hub.docker.com/u/robopatrol/). Releasing instructions for each module can be found in he corresponding repository.

The [Installer](https://github.com/robopatrol/robopatrol-install) uses "Docker Compose" do launch and link all components together. Installation instructions can also be found in that repository's `README.md`.