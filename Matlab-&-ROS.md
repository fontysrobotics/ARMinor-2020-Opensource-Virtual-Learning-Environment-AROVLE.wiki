## 11.1 intro:
This tutorial will show how to integrate a matlab generated code for a motor pid controller with ros , we will use a simple two link robot to visualize the results in rviz, the robot package can be downloaded at github.

## 11.2 JSP node:
As mentioned before the code is generated from a simulink model which is included below

![](https://lh3.googleusercontent.com/x_FqI1F8aVX_xOnLKXtjtnGj8Pp3SeNmyoa3fZNtqR-ilgy6hxC2HtHHQ3KHqzVoZUyDGn7C700Jbc80TzGKdAgiUpaMeS9uA0WDzn9PRmpAvEAGR9PdLsV2bvfe_vZxYRF78o9INZX3izQudna-LmWuo5FqikNFWNWWTomCj0GkGxbyBGWfLHs7F8NYs9oH5KGUXYH0bU9goARjCA-lM3jQ6AEU3bOh_RNXyWYyenogK81GRM2791mx2LR1rXBbpd-5eY1--Yuy2G8U7IGuh9HuLb5fKiX2msCyyrG-64iU2CYg2V8r1S0nI4U_06P7ZDeKEPy5jJtldcLJm_U3y_kkNSqGaLo5c6QX5MoIHAfa9d2g1ZKYDj1FqHGkrx776uNG9A4HvQcSj5gqdmkRc5phuvw0IvCNtuK3GemC0eA8EK4N45aQ4-YA26khYk1DrsFd1W0hSrGHqiztXpnirU5T3SReh12MsvKVzj49gjY5wPGIFRj2I7a1ugyukX6eWpgHBLdWYSm7ZqAJTf4KSbbGb4i2984SC3X6ewwlnWMITS7gvLgdcEwOOavqZ-qMoHAyJh-VSH3W9zWjFY4E0vSmXsQM0l9XFapSpIquBGH5X9GjJFNKSB0Pw5NegCYfP85n7o6gMPz4ZpM4ZL4CMNCS5pHsFgfcUaF6JC1Oo2pENyR95IQnMzvhj8I=w1215-h476-no?authuser=0)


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
