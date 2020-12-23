## 11.1 intro:
This tutorial will show how to integrate a matlab generated code for a motor pid controller with ros , we will use a simple two link robot to visualize the results in rviz, the robot package can be downloaded at github.

## 11.2 JSP node:
As mentioned before the code is generated from a simulink model which is included below

![](https://lh3.googleusercontent.com/cNh3pU-hie9nBLAGbZxo-ci7L7D71owLfFjGBMy2jYujiwyMdyuk3NWQwjnPL1i9zTgxDuwlRobTBLL-jYBMNNwBNY_laIeucaits2QiFRmbc9hh0Vbmc_bxmclafshX3uYwJHPKckriJq6VhWiqwzv9Ne2pmnK4qIk8W8IOEJzqjl4wAclFAq7lSRsEeFSR_xMKhFJPdUUvTGWTOxeHwjWbJbIjvpRyRpFiPSHzJNhrNs3UtQMMU-m3c4aNLZcIfJyezHrD8_m68lJaUozCNbDpMXYtoY59LahlHSFvkek3_vG5BRetanHrBCVOf46pfK9sAg-YwKiC2rzq1AxZE8br-5vtHPkX20KsQ12mRjwpF-6tgPRkKlcwXew6h8dwMXifgEob7C0L0XzHFDj5vMZSiIHImG6iX-8Ht5FttsRktx62L5th1O2t32GD0CNKth6TyGeLN5UuJOb0AX3fGH1m9ytLutsZ4qNdGFR5NGWn4nq02ubYmrlvz0b-0lEZERB11S0VyO76NWUaaZgVy9L5zQ3W97DHx9UA2B0hSuFCZWwRZxebpXC_wKXVbO3-5eefqTphwk5JZknPIHEGrIn9zsNE_9bWr6PTpnJMFDxEybdfwtuqWwEpk-lC42Mb5pk-rtrIBz3WyltNN3VJg5L9iPDAoPMkvkEc96ZdHgQCA80fiv6NO_h8wI8=w1208-h467-no?authuser=0)

This model takes a setpoint as input and with each simulation step sends the position of the motor back.
The main generated function we will be using is called step. 

After generating code from matlab take some time to read the code and get familiar with the objects and functions used in this code.
We have created a new c++ file and included an instance of the simulink model class called driver.
In the main function we are using the return value of the step function to edit a variable called msg of type sensor_msgs::JointState. Then we are publishing the values on a ros topic that is visualized in rviz.
The code:

`int main(int argc, char **argv)`
`{`
 `ros::init(argc, argv, "jsp");`
 
 `ros::NodeHandle nh;`
 `ros::Publisher pub = nh.advertise<sensor_msgs::JointState>("joint_states", 1000);`
 `ros::Rate loop_rate(10000);`
 
 `sensor_msgs::JointState msg;`
 `msg.name.resize(1);`
 `msg.name[0] = "joint1";`
 `msg.position.resize(1);`
 
 `/**************************************************************/`
 `finaldriverModelClass driver;`
 `driver.initialize();`
 `//driver.finaldriver_U.INPUT = 100; // a command`
 
 `for (size_t i = 0; i < 10; i++)`
 `{`
   `std::cin >> driver.finaldriver_U.INPUT;`
   `while (true)`
   `{`
     `driver.step();`
     `printf("%f \n", driver.finaldriver_Y.MotorOutput);`
     `msg.position[0] = driver.finaldriver_Y.MotorOutput;`
     `msg.header.stamp = ros::Time::now();`
 
     `pub.publish(msg);`
     `ros::spinOnce();`
     `loop_rate.sleep();`
     `if(sqrt((driver.finaldriver_Y.MotorOutput - driver.finaldriver_U.INPUT)*(driver.finaldriver_Y.MotorOutput - driver.finaldriver_U.INPUT)) < 0.001)`
     `{`
       `break;`
     `}`
   `}`
   `/**************************************************************/`
 `}`
 `return 0;`
`}`

Launch the my_robot_description package.
Launch the jsp node

Notice that the node takes terminal input from the user, with each value the two links robot will move to the setpoint that is used as user input in the jsp node.

And that will conclude integrating matlab generated code with ros.
