
# Create a TeMoto Workspace

The TeMoto Workspace or TeMoto config folder corresponds to a set of directories where users can store, install and modify in an organized way ROS packages and configuration files related to TeMoto, such as TeMoto actions or resource descriptions.

In a Terminal window, type the following command to make a TeMoto Workspace:


``` bash
rosrun temoto_workspace_generator generate_workspace my_temoto_config <path>
```

Once you generate the temoto_config package, dont forget to build and source your catkin workspace.

This command creates a ROS Packaga and two folders as follow:

* my_temoto_config/my_temoto_config: 
Contains the basic files to launch temoto and the action assistan so the user is able to generate custom TeMoto Actions.

* my_temoto_config/temoto_actions: 
Folder intended to hold the TeMoto actions packages with custom logic.

* my_temoto_config/umrf_graphs: 
Stores umrf graphs



