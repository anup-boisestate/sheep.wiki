Semester and Year : 2013 SPRING  
Course Number	  : CS-492  
Course Title      : ST: Kinect Programming  
Work Number	  : PR-06  
Work Name	  : Project Report  
Work Version	  : Version 1  
Long Date	  : Sunday, 12 May 2013  
Author(s) Name(s) : Anup Shrestha and Nevena Dragovic  

##Final Project: Obstacle Avoiding Robot Car (SHEEP)
The objective of this project is to implement a robot car that can drive and avoid obstacles in its path of travel. This robot car is controlled using an Arduino (a digital microcontroller) and an ultrasonic sensor and it has the ability to change directions depending on the environment in order to avoid obstacles.
###Initial Plan
Our initial plan was to implement an obstacle avoiding robot car by integrating Arduino and Kinect. This was a challenge in its self, because using Kinect meant that our car would have to carry around a laptop which was not practical. However carrying the laptop around was not enough, we also had to power the Kinect through a battery source. For this Ryan helped us with his broken Kinect cable that we were able to fix, by taking it apart and soldering the cables into place. Then we attached a DC female connector to the end of the power source and then powered it using 9V battery pack. It became obvious to us that carrying a laptop on top of our car was not going to be practical. Then we decided to control the Kinect using the raspberry pi. We got the raspberry pi working by installing the Debian distribution of Linux especially designed for raspberry pi called Raspbian (BerryBoot, 2013). After that the issue was installing the Kinect libraries. We tried installing different Kinect libraries, like the libfreenect (OpenKinect, 2013), OpenNI (OpenNI, 2013) for processing but to no avail we were unsuccessful. There is very less resource on how to achieve this and just may be one person has been successful to get the Kinect working without the depth image data. Then finally we decided to use the ultrasonic sensor for our project, which you can see in the final product.

### Materials Required:  
1. Arduino (www.adafruit.com)  
2. Motor Shield (www.adafruit.com)  
3. Turtle-2WD Mobile Platform (www.canakit.com)  
4. Servo  
5. Ultrasonic sensor  
6. Battery pack  
7. Wires  
8. Soldering gun, Solder 
 
## Procedure:

### Steps:
1. The first thing that we did after ordering all the parts was assembling the robot car together. The car didn’t come with a manual but we were able to find the assembly manual online through some diligence. We followed the instruction manual and screwed everything in place. The instruction manual can be found at the site below and also has been attached along with this report.
http://www.dfrobot.com/image/data/ROB0005/3PA%20InstructionManual%20V1.1.pdf  
2. Then the next thing that we did was put the motor shield together. Every component of the motor shield came as a different part. All the components had to be soldered in to the main circuit board of the motor shield. We found a great tutorial online that showed where the parts went and how to solder. We followed the instructions line by line found on the site below.
http://learn.adafruit.com/adafruit-motor-shield/solder-it  
3. Then we attached the shield to the Arduino and powered the shield using batteries by connecting the ground and power to the blue port (the one with just two ports). The power through the batteries was attached to the switch of the car so that we could control the power to the Arduino motor shield. After switching the power on the LED on the motor shield should turn on.  
4. Then we connected the cables to the left and right motors and then connected the other end to the M1 and M4 ports on the shield.  
5. We also connected a Servo to Servo 2 on the shield and mounted the Servo on top of the robot car.  
6. We were able to screw the Arduino and the motor shield on top of the car and provide an external power through 9V battery pack to the Arduino.  
7. After this we took the ultrasonic sensor and bent the four pins so they were parallel to the ground. Then we solder wires to each of the pins and taped the sensor on top of the Servo. (All of this setup is done to be able to move the sensor around so the viewing angle is increased)  
8. Then we attached a breadboard on the bottom of the car. After that we connected other end of the wires from the sensor to the breadboard. Then we connected four more wires of the same color to the breadboard with the same connection as the four wires from the sensor and connected them to the Arduino by inserting the wires directly into the Arduino ports and then overlapping the motor shield on top of it.  
9. The four wires from the sensor are 5Volts, Ground, trig and echo. 5 Volts and Ground are connected to the 5 volts and ground port of the Arduino. The trig pin is connected to the digital pin number 3 and echo pin is connected to the digital pin number 2.  
This is all the setup we need to start creating our robot car. Here is the final picture of the robot car after all its setup completed.  

##Algorithm:
    Step 1: Scan the area in front for any obstacles.  
    Step 2: If any obstacle less than 25 cm from the car then stop the car.  
            If obstacle too close that is less than 5 cm then move backward  
              Turn left and scan for obstacles  
              Turn right and scan for obstacles  
              Turn to the direction with obstacles at farther distance  
              If both directions are equally obstructed then turn 180 degrees and move forward.  
              Else keep moving forward.  
    Step 3: Go to Step 1  

##References
1. Adafruit Learning System, Adafrui Motor Shield, Solder It, http://learn.adafruit.com/adafruit-motor-shield/solder-it  
2. LadyAda, Adafruit-Motor-Shield-Library, GitHub <https://github.com/adafruit/Adafruit-Motor-Shield-library>  
3. DFRobot Instruction Manual, http://www.robotshop.com/content/PDF/assembly-manual-rob0005.pdf  
4. How To Make an Obstacle Avoiding Robot, http://www.instructables.com/id/How-To-Make-an-Obstacle-Avoiding-Arduino-Robot/  
5. Open Kinect, 2013, http://openkinect.org/wiki/Main_Page  
6. OpenNI, 2013, http://www.openni.org/  
7. BerryBoot, 2013 http://www.berryterminal.com/doku.php/berryboot (Installing Raspbian using BerryBoot v2.0 –bootloader system installer)  

##Links to where you can buy all the materials:
1. Arduino (http://www.adafruit.com/products/50)  
2. Motor Shield (http://www.adafruit.com/products/81)  
3. Turtle-2WD Mobile Platform (http://www.amazon.com/DFRobot-ROB0005-Turtle-Mobile-Platform/dp/B009664JG0/ref=pd_sxp_f_i)  
4. Servo (http://www.adafruit.com/products/154)  
5. Ultrasonic sensor (http://www.amazon.com/Ultrasonic-Module-HC-SR04-Distance-Arduino/dp/B004U8TOE6)  
6. Battery pack (Radioshack)  
7. Wires (comes with Arduino)  

##Special Thanks to:
1. Prof. David McCullough (ISATI- Department) for providing us with the Soldering Gun and other materials.  
2. Gustavo Ramirez for showing us how to solder.  
3. Dr. Daniel Conte De Leon for the support and guidance through the project.  
4. Ryan and Katie for helping us with the cable for the Kinect.  

##Copyright
Copyright (C) 2013, Anup Shrestha and Nevena Dragovic.  
Redistribution and use in source and binary forms, with or without modification, are permitted provided that the following conditions are met:  
Redistributions of source code must retain the above copyright notice, this list of conditions and the following disclaimer.  
Redistributions in binary form must reproduce the above copyright notice, this list of conditions and the following disclaimer in the documentation and/or other materials provided with the distribution.  
Neither the name of the author nor the names of its contributors may be used to endorse or promote products derived from this software without specific prior written permission.  
THIS SOFTWARE IS PROVIDED BY THE COPYRIGHT HOLDERS AND CONTRIBUTORS "AS IS" AND ANY EXPRESS OR IMPLIED WARRANTIES, INCLUDING, BUT NOT LIMITED TO, THE IMPLIED WARRANTIES OF MERCHANTABILITY AND FITNESS FOR A PARTICULAR PURPOSE ARE DISCLAIMED. IN NO EVENT SHALL THE COPYRIGHT OWNER OR CONTRIBUTORS BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, EXEMPLARY, OR CONSEQUENTIAL DAMAGES (INCLUDING, BUT NOT LIMITED TO, PROCUREMENT OF SUBSTITUTE GOODS OR SERVICES; LOSS OF USE, DATA, OR PROFITS; OR BUSINESS INTERRUPTION) HOWEVER CAUSED AND ON ANY THEORY OF LIABILITY, WHETHER IN CONTRACT, STRICT LIABILITY, OR TORT (INCLUDING NEGLIGENCE OR OTHERWISE) ARISING IN ANY WAY OUT OF THE USE OF THIS SOFTWARE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.