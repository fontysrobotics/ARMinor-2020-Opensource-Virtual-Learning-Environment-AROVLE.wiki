## 9.1 intro:
In this tutorial we will learn how to set up graphical motion planning using moveit. To use the GUI that moveit provides we will need to create a moveit configuration package, then we will interface the created package with the control package that we have created in the previous tutorial in order to control our robot in gazebo using moveit.
Moveit installation guide can be found [here](http://docs.ros.org/melodic/api/moveit_tutorials/html/index.html).
We will be using trac-ik inverse kinematics solver run the following command to install it:
`$ sudo apt install ros-melodic-trac-ik`
## 9.2 setup assistant: 
Start a new terminal and run the following command:
`$ roslaunch moveit_setup_assistant setup_assistant.launch`
Select create new moveit configuration package.
Brows the urdf file provided in the example_urdf description package, if you have followed the previous tutorials the file can be found in the following path:
/home/i/catkin_ws/src/example_urdf/urdf/example_urdf.urdf.xacro
Click load files.
In the left panel select self_collisions and click generate collision matrix.
In the panel select planning groups and click add group
Set group name to “arm”
Select trac_ik kinematics plugin in Kinematic solver.
Select RRT as a default planner.
Click add joints and select jarmLink0 to jarmLink5
In the panel select Robot Poses and click add pose to store 2 valid poses.
Select ROS control and click auto add followJointTrajectory controllers for each planning group.
Select author information and enter your name and email.
Select configuration files, choose a path to generate the package “/home/i/catkin_ws/src/robot_moveit” and click the Generate package button then exit setup assistant.

## 9.3 Moveit package:
Navigate to the package folder and look at the generated files, try to get familiar with the launch and configuration files.
To test the package run the following command:

`$ roslaunch robot_moveit demo.launch`

Rviz will start with a preconfigured file in the left panel you will see a new section called motionPlanning.
You can test the package following some simple steps:
Go to the planning tab and choose the <current> as start state.
in Goal state you will find the poses that you have created in moveit setup assistant chose one of them.
Click plan.
Click execute.
You can see if executing the path is successful in rviz 3D preview.

Run the robot in a simulation environment by launching the gazebo.launch file from example_urdf package and try planning and executing a new path. You will find that moveit is not able to control the simulated robot in gazebo which will lead us to our next section in this tutorial on how to interface moveit with gazebo.

## 9.4 Moveit & Gazebo:
In the previous tutorial we have created a control package which started several new topics. If you did not follow the previous tutorial please go ahead and do it before continuing this one.

In this section we will configure the moveit generated package to interface it with gazebo.
Navigate to robot_moveit/config and create a new file, call it controllers.yaml with the following content:

`controller_list:`

 `- name: example_urdf/arm_controller`

   `action_ns: "follow_joint_trajectory"`

   `type: FollowJointTrajectory`

   `joints:`

     `- jarmLink0`

     `- jarmLink1`

     `- jarmLink2`

     `- jarmLink3`

     `- jarmLink4`

     `- jarmLink5`

Notice that we are referring to the chosen namespace in the previous tutorial “example_urdf/arm_controller

Create a new file called joint_names.yaml with the following content:

`controller_joint_names: ['jarmLink0', 'jarmLink1', 'jarmLink2', 'jarmLink3', 'jarmLink4', 'jarmLink5' ]`

Now that we have stored our joints and controllers lists in yaml files we need to link them to moveit launch files. Navigate to robot_moveit/launch and edit the launch file called example_urdf_moveit_controller_manager.launch.xml:

`<launch>`
   `<rosparam file="$(find robot_moveit)/config/controllers.yaml"/>`
   `<param name="use_controller_manager" value="false"/>`
   `<param name="trajectory_execution/execution_duration_monitoring" value="false"/>`
   `<param name="moveit_controller_manager" value="moveit_simple_controller_manager/MoveItSimpleControllerManager"/>`
`</launch>`

Create a new launch file in the same directory and call it example_moveit.launch with the following content:

`<launch>`
 `<rosparam comman="load" file="$(find robot_moveit)/config/joint_names.yaml" />`
 `<include file="$(find robot_moveit)/launch/planning_context.launch">`
   `<param name="load_robot_description" value="true" />`
 `</include>`
 `<node name="joint_state_publisher_moveit" pkg="joint_state_publisher" type="joint_state_publisher">`
   `<param name="/use_gui" value="false" />`
   `<rosparam param="/source_list">[/example_urdf/arm_controller]</rosparam>`
 `</node>`
 `<include file="$(find robot_moveit)/launch/move_group.launch">`
   `<arg name="publish_monitored_planning_scene" value="true" />`
 `</include>`
 `<include file="$(find robot_moveit)/launch/moveit_rviz.launch">`
   `<param name="config" value="true" />`
 `</include>`
`</launch>`

Now we have linked the moveit package to gazebo we can test it as follows:

`$ roslaunch example_urdf gazebo.launch`
`$ roslaunch example_control control.launch`
`$ roslaunch robot_moveit example_moveit.launch`
In rviz add  motionPlanning.

Planning and executing a path in rviz now will control our simulated robot in gazebo.

All files can be found in github under tutorial_files
