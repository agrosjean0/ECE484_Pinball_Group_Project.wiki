## Members: Alecea Grosjean, Ethan Barnes, Yuxuan Deng, Jimmy Roach
### The Goal
The goal of our team is to use our knowledge of embedded and electromechanical systems to modify a cardboard Pinbox 3000. Each member will build an element of the whole system which will result in a complete working game that is enjoyable to the user. The main goal we hope to accomplish with the creation of our machine is to reach a balance of difficulty for the user with success so that the game is enjoyable. 
<!--[[https://live.staticflickr.com/4750/39972471591_6b8fd2e09c_b.jpg|alt=Pinbox 3000]]-->
### Background
Pinball machines have been a source of enjoyment since the 1930s. The gameplay of launching a ball into the playfield and using flippers to aim the trajectory of the ball into a hole entertains the competitive nature of users. Additionally, artistic elements like themes, colored lights, and sound visually appeal to users to create the overall game of pinball. As technology advanced, new complexities to the game began to be introduced as parts became more interactive. Our goal is to use embedded systems to create an entertaining and interactive pinball game for any user. 
### Scope / Deliverables of each Member
Display (Alecea) - The purpose of the display for this project is in its ability to clearly communicate real-time events in the playfield to the user. Our main OLED display will start with directions for how the game is played. When the game starts, the 7-segment display will indicate the score of the user based on data collected by other sensors in the playfield that record events such as when a ball has been scored or the user loses. Communication with the other sensors on the playfield will be a major objective of this portion of the project. At the moment we plan to utilize a 7-Segment display controlled by an Arduino Uno which additionally communicates via wires to a separate Uno which will track the state of the playfield including events such as scoring and losing the ball in the drain and send binary values to indicate these states.  Additionally, the display is necessary for the success of the project since it provides details for the user so they can find success in playing the game. <br>
<br>Flippers & Plunger (Jimmy) - Our group plans to automate the flippers and plunger. The user will be able to trigger both the plunger and the flippers with buttons. The mechanical system of both the plunger and flippers will be modified to run off of uxcell solenoids. We may 3d print additional parts to assist with this transition depending on the travel of the solenoids. If it is decided that the flippers will require a less complex system then they will be controlled by servos with a modified control arm to adjust the turn rate of the flipper similar to the function of an RC plane's aileron.

<br>Playfield (Ethan) - The playfield is where the game happens, so it is the main factor in determining the fun of the game. The features planned are additional holes, bumpers, paths, IR sensors, and a servo at the exit of the plunger. The holes will have servos to block them depending on the game state. The paths will be made of cardboard, and are there to serve as ways to change the game state by using IR sensors. The servo at the end of the plunger path is meant to add some skill to timing the plunger shot, which is important since we intend to make “losing” at specific times a part of the game. <br>
<br>Ball return (Yuxuan Deng) - The design of the recovery device aims to achieve quick retrieval of the pinball after it falls and transport it to the plunge. When the pinball falls, sensors will detect it and trigger the control system. We plan to use an electric motor as the driving mechanism for the transport device. When the pinball is detected to have fallen into the recovery device, the electric motor will be activated to transport the pinball from the recovery device to the plunge. Additionally, we will add a switch for users to restart the game. The entire recovery system will also communicate with other sensors to reset the user's score each time the switch is pressed.
### Components 
###### Score Display
* (1) 4 digit 7-Segment-Display Score Display

<img src="https://m.media-amazon.com/images/I/51jLsNIAo0L._SX522_.jpg" alt="OLED" width="175px" height="100px">

* (1) 74HC595N - 8-Bit Shift Registers with 3-State Output

<img src="https://m.media-amazon.com/images/I/61g3ZlNzYmL._SX522_.jpg" alt="OLED" width="200px" height="200px">

* (4) 1kOhm resistors
###### Instruction Display
128x64 Pixel OLED Display Module

  <img src="https://m.media-amazon.com/images/I/61xyeCat0pL._SL1010_.jpg" alt="OLED" width="200px" height="200px">

###### Plunger
5V 10N Electromagnet Solenoid 

  <img src="https://m.media-amazon.com/images/I/41gUKh5GDJL._AC_.jpg" alt="" width="200px" height="200px">

###### Flippers
25g Servo Max Speed 0.10 sec / 60 °

  <img src="https://m.media-amazon.com/images/I/510IFkpEzmS._AC_SX679_.jpg" alt="" width="200px" height="200px">

###### Playfield
9g Servo

  <img src="https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fstatic.cytron.io%2Fimage%2Fcache%2Fcatalog%2Fproducts%2FSG90%2FSG90_2-797x800.jpg" alt="" width="200px" height="200px">

IR Sensor

  <img src="https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fwww.easyelectronics.in%2Fimage%2Fcache%2Fcatalog%2Fir-sensor_2048x2048-1000x1000.jpg" alt="" width="200px" height="200px">

### Timeline
This project will be presented Thursday, May 9th. This gives us approximately two months to accomplish the aforementioned deliverables. Should we have additional time we plan to incorporate more artistic elements to the game such as colored lights and sounds to enhance the enjoyment of the game for the user. 

The following Gantt chart highlights the plans of the members and what they will accomplish in the next few months: 
![image](https://github.com/agrosjean0/ECE484_Pinball_Group_Project/assets/92696445/0c07fb0f-1208-43ae-adea-84a0a2f2f0de)
