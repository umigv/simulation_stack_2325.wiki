## URDF Basics
Unified Robotics Description Format (URDF) is an XML specification used to model robots. It is made up of links (parts of robot) and joints (connection between links). The file describes the following information:
1. Robot Structure: This includes links, joints, and their hierarchical relationships, defining the robot's physical structure.
2. Visual and Collision Geometry: Descriptions of the visual appearance (for visualization) and collision geometries (for collision detection)
3. Joint Properties: Characteristics of the joints connecting the links, such as type (e.g., revolute, fixed), limits, and dynamics.
4. Inertial Properties: Mass, moments of inertia, and center of mass for each link, used in dynamics calculations.

![urdf](https://github.com/umigv/simulation_stack/assets/71594512/180735b9-08fd-4447-94c5-ac05f7632a4e)

You can imagine the model structure to be a [tree](https://en.wikipedia.org/wiki/Tree_(data_structure)) with links as nodes and joints as edges. The root, or fixed frame  is the core of the model. All other links are defined relative to the fixed frame. 

## Sources to learn more about URDF
The official URDF tutorial can be found [here](https://wiki.ros.org/urdf/Tutorials/Create%20your%20own%20urdf%20file). To create reusable URDF blocks, we use xacro, or xml macros. You can read more about it [here](https://wiki.ros.org/xacro)

You can also check out [this](https://www.youtube.com/watch?v=CwdbsvcpOHM&t=1348s&ab_channel=ArticulatedRobotics) and [this](https://www.youtube.com/watch?v=BcjHyhV0kIs&ab_channel=ArticulatedRobotics) video by Articulated Robotics which goes through setting up URDF files. The entire channel is a goldmine for learning ROS and I will recommend referring to the channel when you want to learn anything new.

Of course, the best way to learn to set up URDF files for the team will be to look at how our past robots are set up. [Marvin_simulation](https://github.com/umigv/simulation_stack/tree/main/marvin_simulation/urdf) includes a great example for this.

## URDF Conventions
The following links have special meanings as per [REP105](https://www.ros.org/reps/rep-0105.html)
- base_link is connected to the robot and acts as the parent link. It 
- base_footprint is the projection of the base_link onto the x-y plane. It is meant to consistently be on floor plane so that SLAM can be done in 2D. 
- odom is the origin of the world

## Special rules
Here are some special rules associated with URDF files
1. To run the URDF in Gazebo, the root link can not have any inertial property defined with it. Instead, create a child link with all the inertial properties instead. This is why in the URDF file, the base link is an empty link and the chassis is defined in a separate link.
2. If you have a link with multiple visuals and want to give them all a color in Gazebo. Do not name the individual visuals. This is a bug with Gazebo.