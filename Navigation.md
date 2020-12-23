## 7.1 Intro
For the navigation of our robot, we will be making use of the ROS navigation stack.
The Navigation Stack is fairly simple on a conceptual level. It takes in information from odometry and sensor streams and outputs velocity commands to send to the mobile base. The navigation stack consists of two planners, a global and a local one. Both of these have their own costmap. A costmap is a method of planning paths around obstacles. Areas close to obstacles, and paths through these areas, are assigned a higher ‘cost’ than those free from obstacles. In this tutorial, we will look at what these planners do, and tune how exactly this costmap is made and evaluated, along with other parameters of the navigation stack. 
Below is a graph that describes the architecture of the ROS navigation stack.

![](https://lh3.googleusercontent.com/AMc9wE33nDJtMUSV0trVIhw3W4aNr-bG8amLW5rUTFuj1iFQPHVgmfwdRH5daaLCmIoigUJf2w-sktAVq6HwBGIuuEykj1YvYTGgInhn0THA-TS00pVTptLp52d09ViNWFd2DJJ0S4YX1yeqK9CUWg34vqMGDEmuveEonXmyRwBk6Aj1zYI3ZmBBoLTTNSfEvOuPIim_qGAnnSDo-PuqbGaFPr3rjVFQVRv0cufhexE76gWIu92Qz2NJ2mpAUzAbsmc7qjWqYGFLFXq-99z-SeojhG5UBJK43X6TZB4sqPKw5hdzSLg68pyy4l02WZMP7l5w1hBk_VN8-qt0QHOUl_nbYNR6XkfNBy7l8TF6PJmC2T2UN3pkJzfzpbkJsCEsovpESwXC0Tyn4sYUELe1lPcSjWOA25zN60ikPYdp0OpkDerbrBrChgymulIfNPRy9JwZNxUjpXGxneTrJiCiNB_xPGOQnNGbs6ePPomyku6SvMm8dZ6kba62BZaCmgntSc0aJ6OEpvP9GtvkWRY3aGLkw2AWJ2pLLZpKr2kWFpg-UY7NXTDr5WKWBfZ0G2kU8bQYDOg9CK0zYPBo3RJHvD1-r6N09JBJH74j0EB2sROBeo7QDof6QoWtu7D3YGTtp19zz-LjrIL24LDTZB4JdygYYzNDglpbkwvMFNnHIhO7f6_4kwEp5YIZ31w=w850-h348-no?authuser=0)


Looking at the graph we find that we already have the following;
Odom topic where gazebo is publishing odometry messages.
Scan topic that we created in the previous tutorial using ira laser tools.
A map that was created using ros map server.
To finish our navigation setup we still need to do the following:
Setting up a Local planner.
Setting up a Global planner. 
Creating configuration files of the planners.
Creating launch files.

## 7.2 Global planner:
The global planner is responsible for looking at the map, and finding a path to reach the set navigation goal. In finding this path, the global planner only uses the map that was generated before, and not any additional sensor data. Adjusting to obstacles found by sensors that were not previously known is where the local planner comes in. In these tutorials, we will be using NavfnROS as a global planner, which is installed in the ROS workspace by default.
## 7.3 Local planner:
The local planner takes the path made by the global planner, and is responsible for actually executing it. This means that the local planner tries to find ways to move the robot that are close to the global path, while avoiding obstacles. The local planner we will be using in this tutorial is called Teb_local_planner. For more information about this package, please refer to the ROS wiki
Launch a terminal and install teb planner using the command:
`    $ sudo apt install ros-melodic-teb-local-planner`

## 7.4 configuration files:
When using the navigation stack, move base has to be started with some parameters that will describe the behaviour of both global and local planners. These parameters are usually stored in .yaml configuration files.
These files have to be created in the navigation package, and called in the navigation launch file. you can download the files in github and copy them to the cfg folder in the example urdf package.
You can find a full description of the used parameters here.
## 7.5 launch files:
In this section we will make some minor adjustments to our gazebo.launch file, and create a teb.launch file.

Navigate to the launch folder in the example urdf package, and open gazebo.launch in an editor to apply the needed changes:
the file can be found under tutorial_files/navigation/launch.

When launched, this file is going to start 4 nodes:
    A move_base node with parameters stored in yaml configuration files.
    A map_server nodes with the created map in the previous tutorial.
    An amcl node to help localize the robot.
    An Rviz node to visualise navigation paths and cost maps.
Now let’s launch our navigation package:
`$ roslaunch example_urdf gazebo.launch `
`$ roslaunch example_urdf teb.launch`

Now we can send navigation goals through rviz using the ‘2D Nav Goal’ button in the toolbar. Go ahead and test yours by doing so!
Depending on the goal you have selected the robot might collide with an obstacle or act in a different way than expected. In the next section we will tune the planner parameters to achieve the behaviour we want,using the RQt reconfigure plugin.

## 7.6 Tuning the navigation stack parameters:
### 7.6.1 Footprint:
When you start the package for the first time, you’ll notice that the robot is represented as a circle in rviz. This is because the robot’s size is defined by the robot radius parameter in costmap_common_params.yaml. Let’s override that parameter by adding the following line in the file:
footprint: [[-0.36,-0.2],[0.4,-0.2],[0.4,0.2],[-0.36,0.2]]
This will create a rectangle that will represent the robot footprint and will be used in the path planning.
### 7.6.2 Local cost map:
Notice the inflation, the area around an obstacle in the cost map, is quite large. For example the inflation around the table legs is .
![](https://lh3.googleusercontent.com/YxJ4MumVE0CRyxJSq8ARnDfi07GVCTx5B6LPFm3P-CjwceuBqUFNolXXlcWrbhIMhN4uFuPajfsq3VRutbX63o67C6zhgJp5rocWwoZgpOjyrlpl7It4ydpXcMH6AYcA7gVMqRG7guy1Zzfet4IV0u3OkUk1AmRuwOWoRo5blK2hSP53KF38QtvLSon73cJ8SNKsqTjFh1EELtUWVryIsv0Zu2_er7DZvpUlM0M5umFt_LciimyMIxc-tdaqQYL6aHEWOPLp2QUgtKoD71hOZAzQui2hVfzBZLpqOffaMVt6iA3QL5Y3_C4xjguNswUKEWQklCTS951E7mEzDandPhZqzPE1diJGQu-sqinPBC4Hp4-HoQKlrAvc9dBWwkFjVlUvCMHbjrgb9soC7fHkJ5OjGO7E8U9rEa1Px7WDEi_TFxA1BiJHVKlca4-gBt56fs6ZwdC2UHcZHFQEnnGMbfRHQ7_GhP5fB2BCCWHyPR7LTB3s34WZacTOsTG42VxvnqG8aFHqnyo1671c3GybahXwivIVmM9Xz4-O0iUL-5jvgHOVht0skyRt7yEHscfVwBJ8BUhCHvTuMhnA5SNHfse8Ph9kYMqCK4o5rqPG_9GXo2evFa4PZgrUvQkBwRg_p4EJ7F2J-7XplSEZMbrrQpHZ2b3luuixLUhUXeZ1n9YyhXAnVPXIaNDivwE=w473-h498-no?authuser=0)

This can be changed in the same file under the inflation layer section. 
With every change that we are making in the configuration files we will have to restart the package again, that is when rqt_reconfigure becomes crucial in the tuning process.

start a new terminal and run the following command:
`    $ rosrun rqt_reconfigure rqt_reconfigure`
In the left panel select move_base -> global_costmap -> inflation_layer and change inflation radius value to 0.2 which will change the distance of inflation to 20 cm. Notice the costmap visualization in rviz becomes smaller.

Before copying our parameters please go ahead and try tuning the parameters yourself, read the effect of each parameter and experiment with changing it.

Below are the tuned parameters using rqt_reconfigure notice that you will have to write the changes to the yaml files for permanent change.
For more information about tuning teb planner please refer to ros-wiki

![](https://lh3.googleusercontent.com/y5TtPo6rUcPB-JTF5Bf3YhUjvAhkfJCyFsrIBP7zVVm4iVKCZb7eXXVI4f35bTX1r54SzQ5kAMr7cMW0bTKYIMCq5tKgR9h_51eNd06s3ulnigXLrtYLSXwjbZ66_bfPktpSr0zpw7Hh22WL_Z9ufptfgNkjq3Rsb2hMtMg4dUPnQEY5zobUkoGzpaLnJx6tUnW-jqYUvm6wF1mGXckP7jk0SoDt0GuMGiEa0ZWdBC3WauNFEP7tFhcK-YgQLxkEAMwrnG1h4ecOIAidEdE7lzI4UyIRceGJksrL5M6i6QboMkz_zFYUXqvb8sWCkQh1oQtfppsaXCOIHRXXUzKedC9vRtSanku9kY12Gvc7_bZuAgIyUaEtMmNnyzSWxTu_sgjbOWl41D87A1u2sWnrdnw2i2NFCmxzrSnEhpKj6H2wnySDyuTeuNdz6aAx5HdYrPOGAnwprCOXHt_XvkGjxQw4_FiTBx_H36SO1ELLdoJ5RSsTZrYlNkLu1VNbE3fi7UBBnHCStId91JgswWBPQJLzIJev09akV3iuVAlMTOblLr19tKozJQlWtmgW6BhT_-j5HO1Slcg2OIi5228d_3i2Sgo-ZqT_LlGkXveLM_kcs43ZGYsvTMl5XLYxeU2ZSUieePqTMeRL4xdzVriQimV7xS0angnrow8Lcpm0L6nCSJoykm3CkkzELGE=w940-h563-no?authuser=0)

![](https://lh3.googleusercontent.com/Mh94Kov3apriNHCvYtXb9gC8XuafZj_MBt93YLxrJ6YgdX0fmHQzzjqtchk2de4ARhCmnPF4P8M7T3Yzt_2gmqQlhXXEPM6HmD_HiZOH9Re7-oX5SpGJTIDsunx3MAZeGV_WLdnsthe66zaaOi1fpOvQPFnmA8d7er_tTsAQtS-6GjpKVmRlviA9CUpDhm1F8V0X5Xoq-303lBiUajHPQW3RCtxpokIoQLLym2VPQHTPV0Bx0nkFXzrrziI8R80tKARyNlUYi6RFDYQvQMZv4zBilQUc1a_bQKXab6z8DWO2h4VyQ6ZdmPZ2Fe1OIkQlGVbhD4mSD8-V6kwZZcq62V-UHrR8CbOVEFU9k2LmSrhewe6GfTGvx92w3W00JTJNyaEsW2WKJktyVvz9_gefIWjhSEaL_ec3tEwjBa9J7YMOQKOIXZR0Hf-h7_4VWQT-SM3mbDROfRdjwjTC-IjORzlHPayRSszPyuQH6jX46hhZXmRBN6em495xv7tvZp_c7U3F_yvWx1dT_sb2OyPOgKvNHMHiaZi0KImJEUiVLMRwDU8fPH-h4Z2bKfBcqrv06Qs3fsZpM10UHP5Ru8_HJhy2ZZdvPWYVD8y1UZsrxBZFienC4ihfm6W5oowDj4JjAp_rkmyyFwsNpB89Ak-nEuVH5rpxr01XK_zRMnkvlb0sX5H-dmqvnA2as_g=w926-h569-no?authuser=0)

![](https://lh3.googleusercontent.com/qQYGQGABEFjKhsXHZ3tlA_VgNiGqYEyubanpdU5Mql7XfFHA70NwmkBI6YUq2DEz4lLYJe9TxR434UJKwCE24Z_z63LvsZZoQqR9OEvc_z8OTTUEb87QMKkx8kCkjB0nXrgYgq0F-_5MRO9BeF-1PbVSi4DghPstVCMQk_fv7mjTb2E9ilvBfvJz6nNFmBVtUh6GWgPP1tZQWoU__272vSgRvUr0Dw1T-csn7TuraeGeB24E8ATb9BvVzbA2JChM4aM37Jx4N__EWCnl7WJZmoOg67c73UAq_j2E-VOrQUYF514vZphZwUw8mxiXkcMJCbgNRbBTvg96yYjZFmy5DwTyHBX6Ek0w8A4sN5e4Qi_z-BQH5AyehOzkulQC9sT2d8dNaDhzUcDgG2bwU7Pi8ZkZg9U-9PrY9Eotg3cwfFc9EGuGZHaYHNZ6GZQpxxi_k4MS2qMsCU4s4U1RjItD4fcMM_6MLQc_dQP_W5b9HZfDEqE29mM4o0gbJQAVVJM9emqz0Jogp-lo-xji5ZU_OEAYOw66mvgkvbG4ekT7KZZOmjwNte9UinyeVJmqRPj7HFoRauGT8KXcQUjvISAc1YLNU6YBDBflZKdUoT1qc8z6zywFGqU_coRqd9rMujMIZWNwBj2LWio-izrv3Ybc02KOCH9jUFD5xe7pWN5S90ULVskYT1D-vlkMjT4=w931-h569-no?authuser=0)