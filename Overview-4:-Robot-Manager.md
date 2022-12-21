# Robot Manager

The TeMoto Robot Manager (TRM) maintains information about robotic manipulators, grippers, and mobile bases and can dynamically provide access to all drivers comprising a single robot through a unified interface, i.e., Robot Manager Interface. A single device or an assembly of robotic devices compose a robot resource. 

Robot Manager utilizes ROS MoveIt and ROS Navigation for manipulation and navigation related functionalities accordingly, and it is currently strictly limited to 4 basic behaviors:
* EEF pose movement via following a planned trajectory
* Move a particular planning group to a pre defined namedTargetPose
* Mobile base movement via ROS navigation
* Gripper opening and closing via custom interfaces


Each of these behaviors are strictly associated with a driver, which starts up the hardware component, and a controller, which provides access to the hardware.


# Configuration YAML File: 

TRM was designed to integrate the control of the main robotic components and provide the application developer a unified structure for controlling a robot as a whole unit rather than controlling each feature separately. In order to let TRM know the capabilities of a robot, they need to be listed in a robot description file. For instance, a mobila base will contain just navigation feature whereas a mobile manipulator will have a manipulation, navigation and gripper feature listed on the robot description. Note that in case of a multi-robot system, it is required to include a robot definition with different robot_name for each robot, even if the hardware is the same (in the case of homogeneous MRS).

<p align="center">
  <img src="figures/temoto_overview_4_robot_features.png" alt="Enabling features" class="center" width="40%"/>
</p>

>**Figure 1:** Robot features described in a robot description yaml file.

All of the information related to the robots, are outlined in a robot description YAML file that, at the user's disposal, can be stored together with the respective ROS package of the robot (one file for each robot), or into a single file with the description of various robots. Each robot must have a unique robot_name key, thus TeMoto can identify them within the system. 

The robot description describes all elements of the robot and provides TRM the necessary information to know how to access each resource.

***"Manipulation feature"***

TRM makes use of the MoveIt! package for controlling manipulators, hence the controller in
the robot description YAML outlines the settings for the move_group node

***"Navigation feature"***

Navigation ---They contain the executables and parameters that are in charge of setting up the move_base node

***"Gripper feature"***

TeMoto requires an intermediate node between TRM and the gripper hardware, which acts as a converter node or translator between different types of service definitions. This node is in charge of creating a temoto_gripper_control Server to receive commands, adjust the values received from the TeMoto definition to the custom value for the gripper, and then sends the adjusted command to the gripper control interface.

Example of robot_description for a dual arm mobile manipulator

``` yaml
Robots:
- robot_name: "dual_arm_robot"
  description: "Dual arm simulation"
  reliability: 0.8
  urdf:
    package_name: "dual_arm_robot_description"
    executable: "urdf/dual_arm_robot.urdf.xacro"
  navigation:
    controller:
      package_name: "dual_arm_robot_config"
      executable: "dual_arm_robot_nav_controller.launch"
      global_planner: "navfn/NavfnROS"
      local_planner: "base_local_planner/TrajectoryPlannerROS"
      scan_topic: "scan"
      pose_topic: "amcl_pose"
    driver:
      package_name: "dual_arm_robot_config" 
      executable: "dual_arm_robot_nav_driver.launch"
      odom_topic: "odometry/filtered"
      cmd_vel_topic: "cmd_vel"
  manipulation:
    controller:
      package_name: "dual_arm_robot_config" 
      executable: "dual_arm_robot_manip_controller.launch"
      args: "debug:=false"
      planning_groups: ["l_arm", "r_arm"]
    driver:
      package_name: "dual_arm_robot_config"
      executable: "dual_arm_robot_manip_driver.launch"
  gripper:
    controller:
      package_name: "temoto_gripper_converter"
      executable: "gripper_temoto_controller.launch"      
    driver:      
      package_name: "gripper_bringup" 
      executable: "gripper_driver.launch"
```


# Robot Manager Interface


The Robot Manager Interface or RMI provides a bridge to users or other applications to access the functionalities of Temoto Robot Manager. Its main objective is to simplify the use of TRM via providing a C++ based API.


# Tutorial: 

=======================
In order to use TeMoto Robot Manager within TeMoto, don't forget to run the node 
You can add the following lines to your temoto.launch file:

``` bash
<arg name="robot_config_base_path" default="$(find my_temoto_config)/config" />

<node name="temoto_robot_manager" 
          pkg="temoto_robot_manager" 
          type="temoto_robot_manager" 
          output="screen" 
          respawn="$(arg respawn_nodes)"
          args="--config-base-path $(arg robot_config_base_path)"/>
```

Include the temoto_robot_manager in the find_package section of the CMakeList.txt

Add the dependency to the package.xml
<depend>temoto_robot_manager</depend>

now you can include the header 
#include "temoto_robot_manager/robot_manager_interface.h"


======================


# Run the Demo

In order to run the demo, make sure you have the [Temoto Tutorials](https://github.com/temoto-framework-demos/temoto_tutorials) package in your catkin workspace 

Start TeMoto 
``` bash
roslaunch my_temoto_config temoto_husky.launch temoto_namespace:=husky
```

Run the node that uses the RMI to command the robot. 
``` bash
rosrun my_temoto_config rmi_command_robot __ns:=husky
```

This node creates a RMI object, that provides a simplified API for communicating with the Robot Manager. 
The first step is to initialize the robot, which basically launches th drivers and controllers defined on the robot_description.yaml file, then it sends a goal pose for the mobile base, and once the robot reaches the goal, the node commands the arm to move to a target pose. At the end, the process manager unloads all of the resources.