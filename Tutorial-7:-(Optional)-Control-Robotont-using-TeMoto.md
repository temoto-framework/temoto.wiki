# Robotont

Robotont is an omnidirectional mobile base with ROS support, developed by the Institute of Technology at the University of Tartu.

<p align="center">
  <img src="figures/robotont.jpg" alt="Robotont" class="center" width="25%"/>
</p>

>**Figure 1:** Robotont mobile base.

## Get all the necessary packages

``` bash
cd <your_catkin_ws_dir>/src
mkdir -p robotont
cd robotont
git clone https://github.com/robotont/robotont_description.git
git clone https://github.com/robotont/robotont_nuc_description.git
git clone https://github.com/robotont/robotont_gazebo.git
git clone https://github.com/robotont/robotont_navigation.git
git clone https://github.com/robotont/robotont_demos.git
git clone https://github.com/robotont/robotont_msgs.git
sudo apt install ros-noetic-realsense2-description
sudo apt install ros-noetic-depthimage-to-laserscan
```

``` bash
cd <your_catkin_ws_dir>
catkin build
source devel/setup.bash
``` 

In order to test the robotont simulation, run the following commands

``` bash
roslaunch robotont_gazebo world_minimaze.launch
roslaunch robotont_demos 2d_slam.launch
roslaunch robotont_demos 2d_slam_display.launch
```

## Running Robotont using TeMoto
First we need to create some files to tell TeMoto Robot Manager how to control the robot. 
* Navigation driver:

It is a launch file that brings up the robot. This file should provide the model - description of the robot, the robot state and joint states. For the simulation we use gazebo, for the real robot, make sure the robotont_driver is running.
Create a robotont_nav_driver.launch file with the following lines: 

``` xml
<?xml version="1.0" ?>
<launch>
  <!--
    '__ns' is needed as an explicit argument because it does not propagate as an argument to the included launch files.
    as eval may not contain double underscore expressions, a new argument (eval_underscore_bypass) is defined to by-pass this issue.
    when a namespace is specified, it is also converted into prefix with a trailing slash. 'prefix' is passed to yaml file (enabled by subst_value="true").
  -->
  <arg name="__ns" default=""/>
  <arg name="eval_underscore_bypass" value="$(arg __ns)"/>
  <arg if="$(eval eval_underscore_bypass == '')" name="prefix" default=''/> 
  <arg unless="$(eval eval_underscore_bypass == '')" name="prefix" default="$(arg __ns)/"/>

  <arg name="world" default="worlds/mapping.world" />
  <!-- <arg name="world" default="worlds/empty.world" /> -->
  <arg name="x_pos" default="0"/>
  <arg name="model" default="robotont_gazebo_nuc"/>
  <include file="$(find gazebo_ros)/launch/empty_world.launch">
      <arg name="world_name" value="$(arg world)"/>
  </include>
  <include file="$(find robotont_gazebo)/launch/upload_description.launch">
      <arg name="__ns" value="$(arg __ns)"/>
      <arg name="model" default="$(arg model)"/>
  </include>
  <!-- topic for 3d_mapping -->
  <node if="$(eval model == 'robotont_gazebo_nuc')" name="relay" type="relay" pkg="topic_tools" args="camera/depth/image_rect_raw camera/aligned_depth_to_color/image_raw" />

  <param name="robot_description" command="$(find xacro)/xacro $(find robotont_gazebo)/urdf/$(arg model).urdf.xacro prefix:=$(arg prefix) __ns:=$(arg __ns)"/>

  <node name="spawn_urdf" pkg="gazebo_ros" type="spawn_model" args="-gazebo_namespace gazebo -param robot_description -urdf -x -$(arg x_pos) -model robotont"  output="screen"/>  
  <node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher" />
  <node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher" />
  
</launch>
```

* Navigation Controller:

It is a launch file that invokes the move_group node. It can contain the mapping method, or provide a map using a map_server. 
Create a robotont_nav_controller.launch file with the following lines:

``` xml
<?xml version="1.0" ?>
<launch>
  
  <!--
    '__ns' is needed as an explicit argument because it does not propagate as an argument to the included launch files.
    as eval may not contain double underscore expressions, a new argument (eval_underscore_bypass) is defined to by-pass this issue.
    when a namespace is specified, it is also converted into prefix with a trailing slash.
  -->
  <arg name="__ns" default=""/>
  <arg name="eval_underscore_bypass" value="$(arg __ns)"/>
  <arg if="$(eval eval_underscore_bypass == '')" name="prefix" default=''/> 
  <arg unless="$(eval eval_underscore_bypass == '')" name="prefix" default="$(arg __ns)/"/>
  <arg name="mapping_method" default="gmapping"/>
  <param name="odom/child_frame" value="base_footprint"/>
  <node pkg="depthimage_to_laserscan" type="depthimage_to_laserscan" name="depthimage_to_laserscan">
    <param name="scan_height" value="10"/>
    <param name="output_frame_id" value="$(arg prefix)camera_depth_frame"/>
    <param name="range_min" value="0.45"/>
    <remap from="image" to="camera/depth/image_rect_raw"/>
  </node>
  <!-- Mapping method-->
  <include file="$(find robotont_demos)/launch/$(arg mapping_method).launch">
    <arg name="prefix" value="$(arg prefix)"/>
  </include>

  <!-- Launch navigation stack -->
  <include file="$(find robotont_navigation)/launch/move_base.launch">
    <arg name="__ns" value="$(arg __ns)"/>
  </include>

</launch>
```

* Add the robot to the robot_description.yaml file

``` yaml
- robot_name: "robotont_sim"
  description: "robotont simulation"
  reliability: 0.8
  urdf:
    package_name: "robotont_nuc_description"
    executable: "urdf/robotont_realsense.urdf.xacro"
  navigation:
    controller:
      package_name: "tutorials_temoto_config"
      executable: "robotont_nav_controller.launch"
      global_planner: "navfn/NavfnROS"
      local_planner: "teb_local_planner/TebLocalPlannerROS"
      scan_topic: "scan"
    driver:
      package_name: "tutorials_temoto_config" 
      executable: "robotont_nav_driver.launch"
      odom_topic: "odom"
      cmd_vel_topic: "cmd_vel"
```

Now that we have all of the files set up, we can re-use the temoto actions to control robotont.
* Run TeMoto
``` bash
roslaunch tutorials_temoto_config temoto.launch temoto_namespace:=my_temoto
```

* Change the name of the robot_name input param to ***"robotont_sim"*** in the *"test/ta_initialize_robot.umrfg.json"* file

``` bash
roscd ta_initialize_robot
cd test/
gedit ta_initialize_robot.umrfg.json
```

* Load the robot
``` bash
roslaunch ta_initialize_robot invoke_action.launch wake_word:=my_temoto
```

* Change the name of the robot_name and (x,y,yaw) goal pose in the *"test/ta_navigate_robot.umrfg.json"* temoto action
``` bash
roscd ta_navigate_robot
cd test
gedit ta_navigate_robot.umrfg.json
```

* Trigger the navigation action to send the goal pose to the robotont base. 
``` bash
roslaunch ta_navigate_robot invoke_action.launch wake_word:=my_temoto
```

* If you want to visualize it on rviz run: 
``` bash
rviz __ns:=my_temoto/robot_manager/robots/robotont_sim
```
* Add **RobotModel**
* Add **map** and select the right topic from the drop down menu


