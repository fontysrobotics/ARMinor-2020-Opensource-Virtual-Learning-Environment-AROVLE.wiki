ROS, or Robot Operating System, is a collection of tools and software libraries we will be using to simulate and control our robot.
Broadly, ROS works by running processes, called nodes. These nodes are each responsible for a separate task, like path planning or driving the robot motor. These nodes communicate by sending data to, and reading data  from, channels, called topics. Sending data to these topics is called publishing, and reading from them is referred to as subscribing. These topics, and which node is publishing and subscribing to which topic, are managed by the ROS master. ROS software is, usually, organized in packages. Throughout this tutorial, we will be using and installing several different ROS packages. These ROS packages contain the nodes they need to work, along with so-called launch files. These launch files tell ROS what nodes to launch in order to perform specific tasks. In the tutorials, we will build our own packages, nodes and launch files.

## Installing and configuring the ROS environment:

Please visit the ROS installation tutorial for installation instructions.

## ROS and the command line:

To be able to use ROS effectively, a basic knowledge of using the command line to navigate and interact with ROS is essential. Below, a rundown of the commands used in the tutorial is provided. As with Ubuntu, we encourage readers who want to learn more to check out the ROS tutorials for more information.


## Basic ROS commands:

roscore: Starts op the ROS master. 

rosrun: Runs an executable from a ROS package directly.

`$ rosrun <package_name> executable.py # runs executable.py from the specified package`

roslaunch: Launches a package from a specified launch file.    

`$ roslaunch <package_name> <launch_file>.launch # launches a package from the specified launch file`

roscd: Allows to change the directory by using a package name.

`$ roscd package # changes the working directory to the one the package is in`

rostopic: A command line tool to display information about topics.

`$ rostopic list  # lists all active topics`

`$ rostopic echo  # prints topic messages to screen`

`$ rostopic info  # prints information about the active topics`

rosnode: A command line tool to display information about nodes.

`$ rosnode info   # prints information about node`

`$ rosnode kill   # kills a running node`

`$ rosnode list   # lists all active nodes`

catkin: Catkin is the build environment for ROS. It is used to create and build ROS packages.

`$ catkin_create_pkg # make a new package`

`$ catkin_make # build the catkin workspace`



## ROSQt toolkit:

ROSQt, or  RQt, is a Qt-based toolkit that helps us visualise, and change, multiple aspects of our robot and ROS programming. Qt is a framework, used to create the graphical user interface (GUI) for this toolkit. It is beyond the scope of these tutorials.
Below, we will take a look at the three main RQt tools that might come in handy during these tutorials, rqt_graph, rqt_tf_tree, and rqt_reconfigure.

rqt_graph: The RQt graph plugin allows us to visualise all active ROS nodes and topics, and the flow of data between them, as can be seen in figure 1.

`$ rosrun rqt_graph rqt_graph # Runs the RQt graph plugin`


![](https://lh3.googleusercontent.com/bREf2nzyv-i9slo6UenBj_yUQZywB4YRpE2kpF7NdQnl_TdP_vNAsPr8D1oH56L3xw-pIUGrUxlgbskirC331Xx6U9trQ32binbua8CLotEUe0wm2LpupgtwZ5CGBfK5E0jsbSeG4nfAi2Vym_N4TfNrM4yEtmepx67qQRQ5z2hmLaiqHnC04PvCmbgfXwaabFBBDNmTlC8Z7mD4kcXu6IgWjIvs7xoZAQOj_j_W3lwkhyVeSJoZByTMLi2WO_5ak9ztlOtmDYedFdd3faB2qu36hEUQfsFSTnEgJ_h7e72K5qoiA4k7Uj4R9qE1x4rzwkndzhD9sWoMCMDCDTYBtQDOaSYVYvvjNq4vVdKi_OH_xPPBow1Qf4OPjknXhoIptKSF9JlUBIhn5CGQ_c2QyyU45kIzDAESHsFMzpdi5eHV2-9YWFM9e0W0o8QfohmekbDvZUfbzbC5FacGhTXJoZrMRegRGjT1_MPSDRFS55hC4tWCedstmqbexlcV_BNOFP_D43qMEcYTOlWMASFZiPaM8kpYaQUPewxLzexODSw-9xUi9AjjQRzKTNrnClGTh2GimuTxLHaNOrMHrdrF-g3XhiSDwfQCzYSJXDHXz3kC-xFd3p1fJJZ0MMZyKkJuLaxkjm22olJPjhvgjupR42AvtD426R7YNtCoW2YCiuVT49yaivql8mhYCgA=w1089-h447-no?authuser=0)


rqt_tf_tree: The RQt tf_tree plugin allows us to visualise the ROS TF frame tree. This is a representation of your robot where the relation coordinate frames of the robot links are shown. It also gives an overview of the general structure of the robot.

`$ rosrun rqt_tf_tree rqt_tf_tree # Runs the RQt tf_tree plugin`

![](https://lh3.googleusercontent.com/1vrnaBxWNpUgm-bDwNZygBAj42gMX7d88wV3OHd9iURx10cxrJgSISFi8TG5NWme3OwzTf8cvSlUGE5ySETktGU0NPJnblAFTQ4NV4m5pvtZZhw5NPjVODS_LsTmOd7Pw-5kTrte1bB_CQxXP6u7MlGaAkj5Ej7MFAoyvF-eebs27Qv6VLsNoBX5SzUDmABVbaFda20ROv4Ft5CfgO3X-DHrnIqLMPvpG4JoCTcxxaI_hn8SmblCtWxBAfBioyH4_8j86iNKQEdN9xXnj7qSRPfi2sJLQ95YuXoEicnp3YicX8bvSZQD3ejpMUZFpt0kSeb2PQeJH7mExKW8arRL2W-xm7enlkfeJ8tmGaJR7eULo4oE05gG7TVvcUL0NhKot1rEjeYtdA2TMbuBtHI2GySZIAZPWUzDBTNd41HSrAK35C7rzG2GJU1vGOenX4qzJSe35iriPLwhxM_8Rbv-tdbTthZMOuo757RTo7ZuoPn2dgpjEYPMSKGSNrXnmfd5kOXFyrHbMXo4mcytGiWtdPAk2kS1W2S5dOFZsFykR3Meu2CzaZF5pbCybSxqD1j3rbmuhM6DMQkrztKmTIo8ER_itMUh4nxEPXPtfzNKdp7_G5l1amXqChq78qHbwSskU28bzfAmtMZmXBs0MS37wnhJuotA2POFwy_uJYZloo7HFFVhwrg6BxWjsow=w1142-h876-no?authuser=0)


rqt_reconfigure: Usually, ROS nodes have certain parameters that are set from a configuration file when they are launched. These parameters change robot behaviour, either by changing certain values, or enabling or disabling certain behaviours entirely. The RQt reconfigure plugin allows us to change parameters of ROS nodes while they are running. This is incredibly useful when trying to tune the parameters on your navigation, for example, without having to relaunch it.

`$ rosrun rqt_reconfigure rqt_reconfigure # Runs the RQt reconfigure plugin`

![](https://lh3.googleusercontent.com/CBe1KRQ0rrV6IKCcViKqX2RBnGPWqnHGFzucubR38r9nYSA9fajoP0WlKrIUnmEHylZyOGkjEfVDanN2IeipkCk_cv38DEwsSEtLVKp_-n-8a17I2Tcvf1_m4Gp19GyAvNMxHgFNMYOcsLQMu7yjbJf3JjULM6QQJAYREYr-FPQhxWwt-l4g81fDJcPoc4pe16YzwJrp9GBGhQfX0yiHnnBGIeGnt8lX6KpsLuyEb91urrKF7unPsnQisezzXA322xBKOhH9esCjXgMWkBTMx_EPpGWf7om7XMdjtopLqY8OLsNth-mQXKk43Set64eNTFoNFIQToncexjdzD59zfbigSxb39U_UjAQR_V9qk0R0QAn3ADNHB6miA3qsfEjwoMRYMW6FNYcuWInEkD-IJWwcbiFAgrGsrs2kT-FxXoD2_GWUJ2YhW-gtux4PfbDUK2PTkn3q7xoyZL1noVhsAYKPqzniYvNkBvRsK0U5RZ-xJpwX_xNxexKPXhIy7Tnb7irm8KY0Kd3pG3t5d5uCPIVjtAGQeWqza_QC_SxBTHFyGOqS4ZBcDDk99LTEoCFKWgNIE_SrDjF2guYOdZlpOl2deuP_nUUZBkiVGzySBKQurmS1Svo7p_1gByIu3a0YQtpw2mvls7l42sDO2zMTL139lsAfnyVpZbWndP0pNfDQNp78F3biyt9KYsw=w1065-h736-no?authuser=0)