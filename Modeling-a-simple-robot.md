## Intro:

In this tutorial we will take a look at how robot description packages are made. We will do this by building our own 2 link manipulator package, and launching it.
First of all we will start by writing a URDF file that contains the description of the robot links and joints, and later we will create a package to visualize the robot in rviz.
Before we start writing the package we should take a look at some concepts used in this tutorial:

### 4.1.1 URDF  files

As mentioned before, URDF is an XML file format used in ROS to describe all elements of a robot. To use a URDF file in Gazebo, the URDF file must be converted to a Simulation Description Format (SDF), by adding some additional simulation-specific tags. This tutorial explains the necessary steps to successfully import your URDF-based robot in Gazebo, saving you from having to create a separate SDF file from scratch and duplicating description formats. Under the hood, Gazebo will then convert the URDF to SDF automatically.

### 4.1.2 Xacros:

XML-macros (Xacros) are used to simplify large URDF files. They can be used to split large URDF XML files into parts, define repeated variables in a central location, and more. This allows for easy changing of variables, and makes the URDF file more readable.

### 4.1.3 URDF and Solidworks: 

Making a URDF manually, as shown in tutorial 4.2, can be a complicated and lengthy process form large or complicated robots. Luckily, there is a Solidworks plugin to export a Solidworks model as a URDF file. This plugin can be found on the ROS wiki. While designing the Solidworks model to be exported, some minor design considerations need to be taken into account. If you are interested in the process of exporting a URDF file from Solidworks, please follow this tutorial. "http://wiki.ros.org/sw_urdf_exporter/Tutorials/Export%20an%20Assembly"


## 4.2- Creating the robot package and simple robot control:

Now that you know the principles that will be applied in this tutorial,  it’s time to actually create the package. We will use catkin to create a package, write the URDF file for our robot, visualize it in rviz and control it through the joint state publisher.

4.2.1 Creating the package:
## 4.2.1 Creating the package:

First we will use catkin to create a package for our robot called robot_description, and make two directories, one for the launch file and one for the URDF file.

Navigate to the source (src) directory in the catkin workspace (catkin_ws):
`$ cd ~/catkin_ws/src`

Create a package called robot_description with the following command:
`$ catkin_create_pkg robot_description`

Navigate to the directory that contains the robot_description package:
`$ cd robot_description`

This is the directory that will contain all necessary files for our package. In this directory, create two new directories named launch and urdf with the following command: 
`$ mkdir launch urdf`

After creating these directories, navigate to the urdf directory:
`$ cd urdf`

In this directory we want to create the robot_description_urdf.urdf,  using a text editor or an IDE. In this tutorial, we will be using Visual Studio Code (VSC) as an IDE. You can download and install VSC for free  here.
Create the URDF file with the following command:
`$ code robot_description_urdf.urdf`



### 4.2.2 URDF file:

Now we made the package, and directories to contain our URDF and launch files, we will start writing the URDF file.
Our simple 2 link robot will consist of two links, connected by a joint. This will be described by four XML tags in our URDF file; a main robot tag, which contains the robot name, two link tags, one for each link, and a joint tag.
 
First, let’s make the robot tag. We define the version of XML we’re using, and make a robot tag for a robot named “my_robot”:

`<?xml version="1.0" ?>`
`<robot name="my_robot" xmlns:xacro="http://www.ros.org/wiki/xacro">`

First we will make a base link, named “base_footprint”, which the other link will connect to. It will be a cylinder with length 1 and radius 0.1. The link has a pose, collision, and visual attribute. For now, we will set the pose to be 0, and the visual and collision to both be our cylinder:

`<!-- First Link -->`
   `<link name="base_footprint">`
       `<pose>0 0 0 0 0 0</pose>`
       `<collision name="collision">`
           `<geometry>`
               `<cylinder length="1" radius="0.1" />`
           `</geometry>`
       `</collision>`
       `<visual>`
           `<origin rpy="0 0 0" xyz="0 0 0" />`
           `<geometry>`
               `<cylinder length="1" radius="0.1" />`
           `</geometry>`
       `</visual>`
   `</link>`


Now we make the second link named “second_link”.  This one also has a pose of 0, and a visual and collision mesh of our cylinder. The origin of this one, however, is offset by half the cylinder length.

`<!-- Second Link -->`
   `<link name="second_link">`
 
       `<pose>0 0 0 0 0 0</pose>`
       `<collision name="collision">`
           `<geometry>`
               `<cylinder length="1" radius="0.1" />`
           `</geometry>`
       `</collision>`
       `<visual>`
           `<origin rpy="0 0 0" xyz="0 0 0.5" />`
           `<geometry>`
               `<cylinder length="1" radius="0.1" />`
           `</geometry>`
       `</visual>`
   `</link>`

Thirdly, we will add our joint. We will set it to be of type “continuous”, which means it can rotate indefinitely. It will connect our two links.

  ` <!-- Joint -->`
   `<joint name="joint1" type="continuous">`
       `<origin xyz="0 0 0.5" rpy="0 0 0" />`
       `<parent link="base_footprint" />`
       `<child link="second_link" />`
   `</joint>`

Don’t forget to close the robot tag at the end of your URDF!

`</robot>`



### 4.2.3 launch file:

Now that we made the URDF file, we want to be able to parse it into rviz or Gazebo, to actually see it. In order to do this, we’ll need to write a launch file.

Navigate to the launch directory in the robot_description package:
`$ cd ~/catkin_ws/src/robot_description/launch`

Using VSC, create a launch file:
`$ code robot.launch`


This launch file will include some parameters, and  all the ROS nodes we will need for now:
robot_state_publisher
joint_state_publisher
spawn_model
rviz
First, we will give the launch file some parameters, to be able to find our URDF file.

`<launch>`
 `<param name="robot_description" command="$(find xacro)/xacro '$(find robot_description)/urdf/robot_description_urdf.urdf'" />`

Next, we’ll give the launch file a list of the nodes we want it to start for us; both state publishers, the URDF model spawner, and rviz:

`<node name="robot_state_publisher" pkg="robot_state_publisher" type="robot_state_publisher" />`
 `<node name="joint_state_publisher" pkg="joint_state_publisher" type="joint_state_publisher">`
   `<param name="use_gui" value="true" />`
 `</node>`
 `<node name="urdf_spawner" pkg="gazebo_ros" type="spawn_model" respawn="false" output="screen" args="-urdf -x 0 -y 0 -z 0  -model robotcleaner -param robot_description" />`
 `<node name="rviz" pkg="rviz" type="rviz" />`
`</launch>`

After saving this file, we will need to build our catkin workspace. To do this, navigate to the catkin workspace, and use the catkin_make command:
`$ cd ~/catkin_ws`
`$ catkin_make`

Now let’s  launch the package :

`$ roslaunch robot_description robot.launch`

All the nodes specified in the launch file will be started. Most nodes run in the background, but rviz and the joint state publisher will show a GUI.The nodes specified in the launch file will start in the background, rviz and joint_state_publisher will start in gui.

In rviz, we want to change the Fixed Frame in our displays panel to the base_footprint. Now click add in the bottom left, and add the robot model. We can now see our robot model, and change the joint state by using the joint state publisher GUI.

![](https://lh3.googleusercontent.com/61FxB-x4IO3_AeYG2PHYAuKwuygJqQTnY67k5GdRIgtbKtDHdQZ-NTskBMDFMBYkCU4_ivXJIFLQeYdiMgdpBS52o8nOJBAm7wqKuqnUxYmGg4npm2WUmJ7yqJ2DtSJqZ1OGBQqMm8NDgN0GnE4z81W7JVc_HCl8SAScgICENb_BHUbzdTiVTbxnFNFaM9uddcPVD2ulaOAG9LvOZ-TCPA1AldI4YY35maXMo4qccbpuLf15ehpsNGF9td6UTaNi0UwO6vMfoQTWdhApSw2sFM5w7vwDIpAr7m1UBMzvUQ_uLrxuF1KeczV6XJSeI6dJiKIpeWfyz74bhAmcMoyxNpA-h4QrTVGL1uJHhiID6dbML32ZmBS1M0o858yUIanYQ66PYE3O9xfwJlo_a4MRzXy_mbJHdBfHyV1hYrH8_D-AcxvYGPkQLqpRbOsA969Gmw0Rq7kd32ihwNBEW1jwVnLKxp379AHgXzOUFDbDwyImvaRKVOb3hlugHUYszGFRk6Ng92-kweqtJli9Ewu5ghYi-SEeD5jZ0RUdd4SPwcTpEMReZqpLz88BKHxYloSwVAD_lXnEgeApKkD_k8sqq23uQe1awjDGWKyNQyDSagdBHDp1afC-RkhSaguqVLRWflhwoLdiIX_pP19ickMgyK1oIfZoSLbSquFWR-aemHYD2LDRgXMGNeMEBmA=w1609-h934-no?authuser=0)

Congratulations, you have built your first robot description  package!


