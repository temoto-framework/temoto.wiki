# Installing TeMoto

TeMoto is comprised of different subsystems which, if needed, can be installed separately, e.g., if you only need 
[temoto_action_engine](https://github.com/temoto-framework/temoto_action_engine) then you can set it up individually.
If you want to get the whole TeMoto framework, then follow the instructions below:

**1) Set up ROS and create a catkin workspace:**

You can skip this part if you already have ROS and catkin workspace set up.

- [Setting up ROS](http://wiki.ros.org/ROS/Installation)
- [Creating a catkin workspace](http://wiki.ros.org/catkin/Tutorials/create_a_workspace>)

**2) git clone temoto repository:**

``` bash
#install dependencies
sudo apt install ros-noetic-moveit-ros-planning-interface

# Navigate to your catkin workspace
cd <catkin_workspace>/src

# Clone TeMoto and all it's dependencies
git clone --recursive https://github.com/temoto-telerobotics/temoto
```

**3) Build your catkin workspace:**

``` bash
cd <your_catkin_ws_dir>
catkin build  
```