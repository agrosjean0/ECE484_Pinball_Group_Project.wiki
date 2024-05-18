# Report

# How to Build Our Pinball Machine

## Display / Scoreboard
The display and scoreboard design consists of two Arduinos utilized for separate purposes, displaying the directions and indicating the results of the gameplay. 

### The Directions Display
The directions display consists of a 16x2 LCD Screen that consistently scrolls to display a given message. It displays 6 steps for the user so they understand how the game works before gameplay. The wiring can be seen below with its physical look on the machine. 
|    TinkerCad Wiring Diagram     |         Physical Wiring         |
| ------------------------------- | ------------------------------- |
|![tinker1](https://github.com/agrosjean0/ECE484_Individual_Project_Pinball_Display/assets/92696445/23e6c0c0-ac64-4396-9a8a-211a7f780575)| ![directions](https://github.com/agrosjean0/ECE484_Individual_Project_Pinball_Display/assets/92696445/ee13a502-5a01-4c9c-9aaf-281a6e9dfe67) |

The code called LCD.ino can be uploaded to the Arduino controlling the LCD. The code uses the LCD Crystal library to take a string variable and loop through the string and print the characters so that it appears to be scrolling. It's very basic code, but it functions perfectly. I reduced the delay in the loop to increase the speed of printing the results. 

### The Score Board 
The score board consists of a piezo and 4 digit 7-segment display to indicate results from the playfield to the user.  
|    TinkerCad Wiring Diagram     |         Physical Wiring         |
| ------------------------------- | ------------------------------- |
|![tinker2](https://github.com/agrosjean0/ECE484_Individual_Project_Pinball_Display/assets/92696445/fa013d2c-d9d0-4fad-9ea6-de05aadda30b)|![score](https://github.com/agrosjean0/ECE484_Individual_Project_Pinball_Display/assets/92696445/caa1cef7-ef82-4647-85c4-9f04538ed0da)|

4 IR sensors in the playfield can identify motion. These sensors communicate with my controller through I2C communication.
Three of the controllers are "good". These can be found in each of the holes and one is in the ramp on the playfield. When the ball goes in either of these holes or passes the ramp a "good" sound effect is played on the piezo and the score is updated by one. 

![IMG_6391](https://github.com/agrosjean0/ECE484_Individual_Project_Pinball_Display/assets/92696445/8d491e4b-6c76-4262-ab09-534e981568c1)

The 4th sensor can be found underneath the cover for the drain. When a ball is lost down the drain this sensor sends an update to my scoreboard that the player lost a ball. A "bad" sound effect is played, and the player gets one point. When this sensor is passed three times, the score is reset and the game can begin again. 
![bummer](https://github.com/agrosjean0/ECE484_Individual_Project_Pinball_Display/assets/92696445/63f540b6-21f5-4acf-81d6-e2da8f268ad3)

The code called scoreboard.ino can be uploaded to the Arduino controlling the scoreboard and piezo. This code receives alternating pieces of information from the playfield controller. It receives the score calculated within the controller based on the results of the IR sensors. Additionally, it sends one of these numerical values: 3, 23, 4, 24, 5, 25, 6, or 26. These help to indicate which sensor identified motion. For example, both 3 and 23 indicate motion on the sensor by the drain, however we had to toggle between these values each time that the sensor was passed so we could identify when the same sensor is passed twice since the communication continually sends the same data until another sensor is triggered and the score is updated. 

Additionally, I used the tones library to play sounds based on which sensor is passed. I am not musically inclined so I found the tone for the good sound and changed a few tones for my liking, for the bad sound effect I came up with that myself. 

Finally, I had to create separate functions for each digit 0-9 I wanted displayed on the 7-segment display. I created each of these and made a case statement so that based on the score retrieved from the playfield controller each digit is collected and printed based off of the logic of the case statement. 

## Playfield Elements
TinkerCad Wiring Diagram

![image](https://github.com/agrosjean0/ECE484_Pinball_Group_Project/assets/85028735/c42f5140-3778-4dea-9c10-9c1c073af630)

There are four IR sensors, each for detecting the ball's position on the playfield. The A5 and A4 wires are connected to the scoreboard Arduino to communicate the score and type of sensors that have been triggered. The code loaded on the left Arduino is called IR_playfield.ino, and the right Arduino is the relevant snippet of the scoreboard Arduino.

Physical Playfield (Top)

![image](https://github.com/agrosjean0/ECE484_Pinball_Group_Project/assets/85028735/5e0981d2-9e36-42b3-a49b-3928dcd4b508)

The sensor near the flippers detects when the ball goes down the center, meaning the player loses 1 of their 3 lives until they run out and the game is over. There is also a sensor inside of the obstacle that can detect when the player hits the ball through the path. This one awards 1 point each time it is triggered. Each sensor uses its pin as a unique identifier, so that the game knows how to differentiate between every case.

Physical Playfield (Bottom)

![image](https://github.com/agrosjean0/ECE484_Pinball_Group_Project/assets/85028735/bd705565-bbad-44ff-9603-66283715ac5b)

The two sensors near the holes detect when the user successfully hit the ball into the hole. The sensor at the top awards 1 point when triggered, but since the one at the bottom is more blocked by the obstacles, it awards 2 points. 

## Flippers
Car door actuators drive the flippers. These actuators require 12 volts and 10 amps. 

![IMG_5007-transformed](https://github.com/agrosjean0/ECE484_Pinball_Group_Project/assets/92701723/55ec3e17-3f7e-47d9-9c0a-313fcc50b701)

In the diagram above each element of the Flipper system is labeled by color and letter. The first element is four relays (Label A) which change the polarity of each actuator. These relays are controlled by an Arduino Uno (Label B). The system organizes 5V and 12V sources via terminal blocks (Label D). Relays (Label C) control the 12V source going to both actuators. These relays ensure that both actuators are never kept powered. They also help ensure that only one actuator is powered at a time. The final element (Label E) is a 12-volt and 5v power source that powers all the previous elements. To ensure enough current is supplied to each of these elements a mix of 12 awg, 18awg, and 22awg wire is used.

![IMG_5010_copy-transformed](https://github.com/agrosjean0/ECE484_Pinball_Group_Project/assets/92701723/71c376ee-5afe-4a5f-9054-0f10cc39157c)

Pictured above (Label A) are the actuators which are mounted to the pinball machine using brass rods and healthy amounts of hot glue. The Arduino Uno controls the switching of all of the previously described relays. The program is a loop that first checks if the right button is being pressed if it is then between a series of delays the relays are arranged to pull the actuator back, fire it forward, and then pull it back again the loop then checks the condition of the left side. The program is named flippers.ino.

## Recycle System
## Design description of recycle system.
## Introduction.
The pinball recovery device is an automated device based on Arduino. When the light sensor detects the whereabouts of the object, it will start the motor for transmission.
## Equipment list.
Motor: N20 Gear Motor DC 3V-6V Slow Speed Full Metal Gearbox.
Motor driver: BOJACK L298N Motor DC Dual H-Bridge Motor Driver Controller Board Module Stepper.
Light sensor: TCRT5000 Infrared Reflective Sensor.
## Hardware connection.
Connect the N20 motor to the Motor 1 and Motor 2 ports of the L298N motor drive.
Connect the output pin of the TCRT5000 light sensor to the digital pin of the Arduino.

# References
* [Implementing I2C Protocol for Arduino](https://docs.arduino.cc/learn/communication/wire/)
* [7-Segment Display Wiring & Starting Code](https://projecthub.arduino.cc/SAnwandter1/programming-4-digit-7-segment-led-display-5c4617)
* [LCD Wiring & Starting Code](https://docs.arduino.cc/learn/electronics/lcd-displays/)
* [Tones.h Constants](https://www.tutorialspoint.com/arduino/arduino_tone_library.htm)
* [Tone Arduino Library](https://www.arduino.cc/reference/en/language/functions/advanced-io/tone/)