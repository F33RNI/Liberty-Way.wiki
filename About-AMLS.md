
![Logo](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/logo_book.png "Logo")

### AMLS Article
In this Article we will describe AMLS project, namely, AMLS Optical stabilization, GPS holding, GPS following, Grapling system and Weather protection system. Plus we will make clear how it works and how it's done!

-------

### How AMLS started
AMLS or Autonomous Multirotor Landing System is COEX initiative on creating a system of drone and landing platform implemented on a car with automized landing while in move.
So why we decided to take this task. A year before we assigned on this project we had a self made drone developed by Pavel Neshumov and as we were interested in developing a new system with lack of solutions and actually working systems we started our project.

![Screenshot](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/front.png "Screenshot")

![Screenshot](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/top.png "Screenshot")
                                               
Picture of Liberty_X

-------

### Optical stabilization 
Lets pass to systems of AMLS. First and may be the most important part of our project besides from landing is Optical stabilization.

As we mentioned earlier our drone and controller are self made in this regard we were able to implement new features and systems in short amount of time 

And as we couldn't predict the possibility of accomplishing of our task, first of all, we started to think about means for stabilization system 

Afterwards, we stopped on stabilazing using augmented reality tags. Firstly, it won't take much finances as GPS or RTK systems and will be accurate enough to accomplish it's purpose.

Our first idea was to attach Raspberry Pi with Liberty_X as it's made in COEX Clover  and give all the stabilization math to Raspberry Pi (click on picture to see the video).

[![Watch the video](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/2021-03-11%20(1).png)](https://youtu.be/TrrxXOHAqbQ)

But few tests shown that Raspberry Pi computing power is not enough for amount of data needed to stabilize the drone. Furthermore, the idea of installing a Raspberry Pi on each drone is irrational for its own.

Then we came up with idea of separating drone and stabilization system so the main math will be accomplished on landing platform with powerful machine.

To highlight the platform we took 4 ARUCO tags and as for recognition we've used as OpenCV algorithms. But in first version of stabilization we didn't have any defining algorithms for markers in space (click on picture to see the video).

[![Watch the video](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/2021-03-11%20(2).png)](https://youtu.be/A2oq6zCebVo)

But, due to the angle of view of the camera, and the difference in the actual position, this was not crowned with much success. Therefore, we had to study methods for assessing the position of a marker in advertising in order to implement the correct adjustment algorithm. In this case we used OpenCV pose estimation (click on picture to see the video).

[![Watch the video](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/2021-03-11%20(3).png)](https://www.youtube.com/watch?v=kE3UmJZ00so&ab_channel=AMLSMosPolytech)

After some work with adjustment and calibration of angle we managed to process holding disregarding the height of the drone

Unfortunately, due to developing the algorithm on python and it's low performance and high ping we decided to rewrite the whole code on Java. In fact it means that most of the code was rewritten from scratch but it paid off. And by that we mean higher performance, ease of configuration and debugging and way fancier user interface 

And for sure it helped to push forward the development of Landing and Stabilizing systems (click on picture to see the video).

[![Watch the video](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/2021-03-11%20(4).png)](https://youtu.be/8VAobWPFG8g)

[![Watch the video](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/2021-03-11%20(5).png)](https://youtu.be/15hUJ9WiCQU)

-------

### GPS holding
In AMLS it's important to maintain drone position while stand by or delivery. To accomplish GPS holding we studied the calculations and dependencie needed.

![Screenshot](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/GPS%20H%20PID.png "Screenshot")

[![Watch the video](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/2021-03-12%20(5).png)](https://www.youtube.com/watch?v=x364giIt6lc&ab_channel=AMLSMosPolytech)

-------

### GPS following
The main part of stabilization using GPS coordinates was the development of an algorithm for predicting the position of the drone. The simplest idea is to use a mathematical calculation of the next drone position. This is calculated for the most accurate positioning in relation to the landing platform.

At the beginning we developed a simple algorithm for calculating the coefficient of coordinate change. Development was done using Python. At the stage of testing this algorithm, the problem of simulating the generation of GPS coordinates arose. To solve this problem, many different resources were used: from open source homemade navigators to trying to use the Google Maps API, Yandex Maps or 2GIS. And only after a 3 month, we thought of a simple change of values for some delta with drawing in MatPlotLib or PyQtGraph. 
Prior to this, all testing of the algorithm was carried out using the PX4 firmware toolkit, the Gazebo drone motion simulator. As a result, many formalities were overcome in terms of communicating with the simulator and increasing productivity(click on picture to see the video).

[![Watch the video](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/2021-03-11%20(6).png)](https://youtu.be/Rg-Y_fl4BKQ)

[![Watch the video](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/2021-03-11%20(7).png)](https://youtu.be/4oNa8IbVMvI)

The end result is an error in the predicted boundaries of the range from 0 to 70 centimeters.

-------

### Grabbing system
As you may know it doesn't matter how good is our stabilization but without grabbing system drone will crush eventually. In this regard we developed a 3D model of a grabbing system with 4 grips with hook in the end of each one this will allow to slowly grab the drone while it lands and hold it in place after landing.

![Screenshot](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/2020-11-17_14-09-25.png "Screenshot")

![Screenshot](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/2020-11-17_14-11-52.png "Screenshot")

-------

### Weather protection system

As for the weather protection we developed a 3D model to create a roof that will protect the drone from weather conditions while it is on the platform.
The AMLS roof mechanism is a scissor mechanism covered with a tarpaulin, which are located on the edges of the platform and after a successful landing, the mechanisms on both sides of the platform will close and protect the drone from external influences. The roof structure itself makes it quite light and strong, and the scissor mechanism allows you to simply fold and unfold, moreover, the assembly of such a mechanism will be simple and reliable.

![Screenshot](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/Picture3.png "Screenshot")

![Screenshot](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/Picture1.png "Screenshot")

-------

### How the system operates

1) When drone is far from the platform and there is no visual contact with it. While this state is true drone stands by for new commands and uses GPS holding to maintain its position until new instructions. GPS Holding also will be used as back up plan if there is no connection between the drone and the platform.

2) When the drone gets a transmission to move towards the platform it will start moving using GPS following that means that while there is no visual contact drone will get transmission with platform current coordinates on high freqency to adjast and predict the new posible coordinates of the platform and will move towards it by the shortest way posible.

3) When drone is close enough to get a visual contact with platform camera the GPS following will be switched by Optical stabilization and the platform main computer will calculate needed values of drone's PID to adjast its position and hold it within the camera field of view while it lands.

4) When the drone is about to land the Grabbing system will initiate the grips and hold the drone before and after it's motors are off.

5) After successful landing the Weather protection system will initiate the scissors mechanisms to close the drone from external influence.

-------

### Extra Materials

You can find more interesting videos and info on our YouTube https://www.youtube.com/channel/UCqN12Jzy-1eJLkcA32R0jdg/featured subscribe! 

Short video about AMLS 

(click on picture to see the video).
[![Watch the video](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/2021-03-11%20(8).png)](https://www.youtube.com/watch?v=6qjS-iq6a3k&ab_channel=AMLSMosPolytech)

-------


## 0. How it works
The AMLS system consists of two parts:

- Drone.

![Liberty-X](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/liberty-x_side_cutout_2_small.png "Liberty-X")

- And the platform either mobile (implemented on a vehicle), either stable (pick-up-point).

![Platform](https://github.com/XxOinvizioNxX/Liberty-Way/blob/main/git_images/platform_side_transparent.png "Platform")

How the system operates:
- Firstly, drone with a delivery is far from the platform without visual contact with it. Drone recieves GPS coordinates of a platform by using cellular communication or any other radio channel (Drone has Liberty-Link implemented on it,this module is able to adjust its position, whatever the firmware of flight controller. Module is installed in line break from receiver to flight controller.
- Drone is moving to coordinates. Coordinateds might be  renewed in the process (but not frequently, to prevent channel from overload)
- When drone is close to the platform but there is still no visual contact, program runs GPS stabilization. In this regard data it beeing trunsmited by closest radio connetion on high freqency, so the drone can catch up with the platform.
- Meanwhile, Drone decends (barometers are installed on both drone and platform). Descending goes on till 1.5-2 meter height above the platform.
- While descending and when visual contact with platform camera is established program enables visual (precision) stabilization. And as soon as drone's tag is within camera's field of view algorithm will capture the drone.
- When optical stabilization is enabled, GPS works for back up plan (in case when something goes wrong GPS stabilization starts again).
- In order to use optical stabilization drone is implemented with ARUCO tag which can be captured by camera and by using closest radio communication, system transmits adjustment data to drone.
- Along with optical stabilization, program launches landing. The algorithm artificially smoothly reduces setpoint of hight (Z) to some kind of threshold.
- When drone is approaching on needed height, Program enables grabbing system implemented on platform,those grips are used to catch and hold the drone while and after landing.
- After landing is complite,platform starts maintenance work and in order to protect the drone frome external influence, program enables weather protection and closes the roof above landing area.
- Landing accomplished!  

