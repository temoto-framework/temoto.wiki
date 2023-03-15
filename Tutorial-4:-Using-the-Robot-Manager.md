
> ***Note**: This tutorial assumes that you are familiar with the concept of TeMoto Robot Manager and Robot Manager Interface. See [[Overview 4: "Robot Manager"|Overview 4: Robot Manager]] for more information.*

> ***Note**: All examples shown in this tutorial can be found and replicated via [Temoto Tutorials](https://github.com/temoto-framework-demos/temoto_tutorials) repository.*

---

In order to use TeMoto Robot Manager subsystem within TeMoto, you need to run the temoto_robot_manager node. 
* Make sure you have the following lines in your temoto.launch file:

``` xml
<arg name="robot_config_base_path" default="$(find my_temoto_config)/config" />

<node name="temoto_robot_manager" 
      pkg="temoto_robot_manager" 
      type="temoto_robot_manager" 
      output="screen" 
      respawn="$(arg respawn_nodes)"
      args="--config-base-path $(arg robot_config_base_path)"/>
```
Note that the robot_config_base_path points to the config folder that holds the robot_description.yaml file. 

* Include temoto_robot_manager in the find_package section of the CMakeList.txt

* Add the dependency to the package.xml
```bash
<depend>temoto_robot_manager</depend>
```
* To use the Robot Manager Interface either in a regular ROS c++ Node or in a TeMoto action, include the following header

```c++
#include "temoto_robot_manager/robot_manager_interface.h"
```

* To create a Robot Manager Interface Object

```c++
temoto_robot_manager::RobotManagerInterface rmi_;
rmi_.initialize();
```
Now you should be able to either initialize or command a robot using the RMI. 


# Demo 1: Using Robot Manager Interface (ROS Node)

In order to run the demo, make sure you have the [Temoto Tutorials](https://github.com/temoto-framework-demos/temoto_tutorials) package in your catkin workspace. 

> ***Note**: In previos tutorials, we created a *"my_temoto_config"* package from scratch to understand the structure of the TeMoto config. You can now delete/replace it with the one provided on the TeMoto Tutorials repository, which contains a set of TeMoto actions to control a robot.*

This demo launches a dual arm mobile manipulator (husky robot), that provides a navigation and manipulation funtionalities, and by using a regular ROS node with the RMI, we can load and command the robot.

This node creates a RMI object, that provides a simplified API for communicating with the Robot Manager. 
The first step is to initialize the robot, which basically launches the drivers and controllers defined on the robot_description.yaml file, then it sends a navigation goal for the mobile base, and once the robot reaches the goal, the node commands the arm to move the arm to a target pose. At the end, the process manager unloads all of the resources.

Start TeMoto 
``` bash
roslaunch my_temoto_config temoto_husky.launch temoto_namespace:=my_temoto
```

Run the node that uses the RMI to command the robot. 
``` bash
rosrun my_temoto_config rmi_command_robot __ns:=my_temoto
```


# Demo 2: Run the Husky autonomous navigation example

For this demo we are gonna trigger a UMRF graph that contains three navigation actions in a loop (same action with diferent input parameters).


Launch TeMoto:
```bash
roslaunch my_temoto_config temoto_husky.launch temoto_namespace:=my_temoto
```

Now let's invoke an UMRF graph (combines TeMoto actions to a graph) which orchestrates our navigation behavior. First open another terminal and go to the umrf graphs directory
```bash
roscd my_temoto_config/../umrf_graphs
```

Run an action that initializes the robot:
```bash
rosrun temoto_action_engine parser_node vaultbot_initialize.umrfg.json my_temoto
```

After husky Gazebo sim has been successfully loaded, make it navigate through 3 goal locations repeatedly 
(invoke the command in the same terminal as the last one):
```bash
rosrun temoto_action_engine parser_node vaultbot_nav_cycle.umrfg.json my_temoto
```

In order to stop the navigation graph, run:
```bash
rostopic pub /broadcast_stop_umrf_graph temoto_action_engine/BroadcastStopUmrfGraph "umrf_graph_name: 'vaultbot_nav_cycle'
targets:
- 'my_temoto'"
```
