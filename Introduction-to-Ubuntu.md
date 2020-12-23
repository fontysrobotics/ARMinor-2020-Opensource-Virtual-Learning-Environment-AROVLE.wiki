Ubuntu is a distribution (distro) of Linux, an open source Operating System (OS).  It is the OS that ROS runs on, and therefore the OS we will be using in these tutorials. Usually, software in Ubuntu is distributed in so-called packages. These packages are stored in repositories. These packages can be downloaded, installed and managed using the advanced package tool (apt).
Like using apt, many tasks in Ubuntu can or must be performed via the terminal interface. For a proper use of Ubuntu and ROS, it is essential to be familiar with the terminal interface, and know at least the basics of how to use it. Below are some terminal commands and keyboard shortcuts that will prove useful during the tutorials described. If you want to learn more about Ubuntu or the terminal interface, we suggest looking at the link below:

https://ubuntu.com/tutorials/command-line-for-beginners#1-overview

#Basic terminal commands:

`$ sudo <command> # runs the specified command with superuser privileges`

`$ sudo apt install <package_name>  # installs a package called <package_name>`

`$ sudo apt remove <package_name>  # removes a package called <package_name>`

`$ cd <path> # changes the working directory to the one specified`

`$ cd # changes the working directory to the home directory`

`$ cd .. # changes the working directory to the directory above the current one`

`$ mkdir one # makes a new directory in the current working directory named one`

`$ cp one.txt two.txt # copies one.txt into a file called two.txt`

`$ cp one.txt one/ # copies one.txt into a directory named one`

`$ cp -R one/ two/ # copies a directory named one into a directory named two`

`$ mv one.txt two.txt # moves one.txt into a file called two.txt`

`$ mv one.txt one # moves one.txt into a directory named one`

`$ mv  one two # moves a directory named one into a directory named two`

`$ rm one.txt # removes one.txt`

`$ rm -r one # recursively removes a directory named one`
