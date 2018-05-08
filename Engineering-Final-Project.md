**Frank Fiumara**
*  **Final Project Github Wiki**
    >  4 Parts: Introduction, Project Summary:Hardware,Project Summary:Software, Conclusion

***

**Website**
  >  http://Frankpop10.dx.am



***
**Parts**
* 3 LEDs
* 3 Buttons
* 3 10k ohm resistors
* 3 330 ohm resistors
* Bread board
* Arduino
* speaker

***

**Introduction**
* This final project consisted of both hardware and software. The task was to create a Simon Says game using 3 LEDs and 3 buttons with corresponding controls. Each time the game runs, it gets one light longer in the sequence. 
***
 **Project Summary: Hardware**
* The first thing that I did at the start of this project was completely layout the design of the hardware in tinkercad which made it easily accessible and changeable.

![finalcircuit](https://user-images.githubusercontent.com/33582916/39784115-55ab7594-52e5-11e8-951b-59a1ec72510a.jpg)


* The short explanation of the circuit consists of this: The 10k ohm resistors should be connected to the 5 volt power supply.
* in between each resistor and button should be wire going to a digital connection on the arduino.
* The other terminal of the button should be grounded 
* The LED cathode should be in line with the grounded side of the button.
* The anode of the LEDs should have the 330 ohm resistor in parallel
* The other end of the LED resistors should connect to 3 digital connections on the arduino
* One side of the speaker should be grounded and the other should be connected to a digital pin

![fritzing](https://user-images.githubusercontent.com/33582916/39787159-f1742230-52f1-11e8-97a4-71b1e538f61f.JPG)

***
 **Project Summary: Software**
* Next, I was able to begin structuring the software portion piece by piece with first declaring all the inputs and outputs, working on the game introduction and arrays.
* After that, I worked on matching the computer generated array stated previously to the user enter array which was measured after the computer array finished displaying.
* After these two portions were done, the only thing left to do was add the failure sequence, the winning sequence, and a correct sequence.
* Each of these work with the same general setup of a for loop which measures first the level and makes sure it is still in the required bounds to continue the game. If it isn't, you have won the game and it should automatically reset by the `level=0;` line put at the end of the `youwin();` method. 
* After the code checks to see that the level is less than the final, the code then compares the computer's array to the user array with a few circumstances. 
* Using mostly if statements, If the user array does not match the computer array exactly, the failure method runs. 
* If the user array matches the sequence the correct method runs, at the end of the correct sequence the level is increased with `level++;`. If the level then reaches the final which happens to be 4, (can be changed) then the game is over and the `youwin();` method runs. 
* Picture Example Below
![examp](https://user-images.githubusercontent.com/33582916/39787501-a13683ba-52f3-11e8-9a1c-89c690203770.JPG)


* The most time consuming part of the project for me was definitely comparing the arrays to one another. After this, the basic structure of the game was pretty easy to approach and a lot of the small details required were simply cosmetics that needed to be implemented.

***

**Conclusion**
* Overall, this project taught me a lot about how to use arrays and accomplish tasks through C/C++. C is most definitly my weakest language out of the few I know and I prefer to do things online in java/HTML. However, this project was able to pull me out of my comfort level and try something new which most of the time results in something good. The project was fun, a little tedious at times with LED timing and pitch correction in the speaker.