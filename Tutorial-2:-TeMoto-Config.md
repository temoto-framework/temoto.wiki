
# Overview

TeMoto configuration package, or TeMoto config in short, organizes all your application specific assets as a single neat ROS package. These assets include:
 * Configuration files
 * TeMoto actions
 * UMRF graphs
 * Custom scripts and source files
 * etc

The idea is that each robot you set up TeMoto for has its dedicated TeMoto config. Therefore we highly recommend to create and use a TeMoto configuration package as the basis of your TeMoto setup.

> ***Note**: As each robot is expected to have a unique TeMoto config name, this name is by default
used as a ROS namespace of robot-specific ROS nodes and topics. For example, when launching `temoto.launch` without any further arguments, then the name of the TeMoto config is assumed to be the namespace.*

# Generate a TeMoto Config Package
> ***Note**: Use the following commands to create a TeMoto Config from scratch, or clone the [Temoto Tutorials](https://github.com/temoto-framework-demos/temoto_tutorials) package, which already contains the TeMoto config and a set of TeMoto actions for the upcoming tutorials.*

Open a terminal window and type:

``` bash
rosrun temoto_workspace_generator generate_workspace <my_temoto_config> <path>
```
It generates a TeMoto config package with the name <my_temoto_config> at your desired location.  

Since TeMoto config is a ROS package, the following makes the most sense:

``` bash
# Navigate to the source folder of your catkin workspace
cd <catkin-ws>
rosrun temoto_workspace_generator generate_workspace my_temoto_config src

# Don't forget to build and source your catkin workspace
catkin build
source devel/setup.bash
```

# Structure of TeMoto Config

TeMoto config package has following folder structure:

```
my_temoto_config/
|__temoto_actions/
|__umrf_graphs/
|__my_temoto_config/
     |__config/
     |__launch/
     |    |__action_assistant.launch
     |    |__temoto.launch
     |__CMakeLists.txt
     |__package.xml
```

where

* `my_temoto_config/my_temoto_config`:
Contains the launch files to launch TeMoto and the Action Assistant, as well as config folder where ,e.g., Component Manager, Robot Manager or other configuration files can be stored.

* `my_temoto_config/temoto_actions`:
The default directory where the Action Assistant will generate the TeMoto Actions.

* `my_temoto_config/umrf_graphs`:
The default directory where the Action Assistant will generate the UMRF graphs.
