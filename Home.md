# Lab 7 - Sensors and Feedback Control

# By: Amelia Bolin, James Nichols, and Thomas Ruggles
# Summary
The goal of this lab is to demonstrate repeatability within coding of microelectronics. As more and more products use microelectronics, the ability for them to be repeatable an infinite amount of times is required. In this lab, repeatability was demonstrated by creating a code in Arduino that makes the robot used in previous labs continuously follow a U shape while turning around to keep the robot on track. This is achieved using a series of if statements based on sensor readings.
# Materials
* Arduino
* Robot (Same as previous labs)
* Black Electrical Tape
* Light Sensors
# Assembly Procedures
The assembly for this lab was simple. A U-pattern was laid out on the floor using black electrical tape, with thick lines at the tops of the U to signal the robot to turn around. The robot remained the same as it has been in previous labs. 
# Test Equipment
Same as Materials
# Test Procedures
The following code was created to have the robot follow a line of electrical tape placed in a U shape on the white tile. The tape was narrow enough so that each sensor could read the white tile on either side of the tape. If one sensor voltage increased above the threshold voltage for the electrical tape, 4.5V, indicating that the sensor was over the tape the corresponding motor would stop allowing the robot to turn. Once that sensor began reading the tile again that motor would resume moving forward allowing the robot to travel straight again. For example, if the driver light sensor indicated it was over the electrical tape the driver motor would stop and the passenger motor would continue moving forward. Once the driver sensor read tile again the driver motor would resume moving forward. The end of each side of the U had a block of electrical tape such that both sensors would read the electrical tape at the same time, rather than one reading the tape while the other read tile. Once both sensors read the tape the robot would turn to the right 180 degrees. This was accomplished by having the passenger motor move forward and the driver motor move backwards for 1.3 seconds. The code created is shown below.
```
void setup() {
  // set pins 2, 3, 5, 6, 7, and 8 as outputs
  pinMode(2, OUTPUT);
  pinMode(3, OUTPUT);
  pinMode(5, OUTPUT);
  pinMode(6, OUTPUT);
  pinMode(7, OUTPUT);
  pinMode(8, OUTPUT);
}

void loop() {
  // turn on standby of H-bridge allowing it to function:
  digitalWrite(3, HIGH);
  // adjusts PWM to set speed of motors (5 is driver 6 is passenger):
  analogWrite(5, 150);
  analogWrite(6, 150);
  // read voltage across both light sensors
  float LeftsensorValue = analogRead(A4);
  float RightsensorValue = analogRead(A5);

  // if the left sensor is over the electrical tape and the right sensor is over the tile
  if (LeftsensorValue * 5 / 1024.0 >= 4.5 and RightsensorValue * 5 / 1024.0 <= 4.5)
  { digitalWrite(7, HIGH);  // set driver motor forward
    digitalWrite(2, LOW);   // stop passenger motor from moving forward
    digitalWrite(8, LOW);   // stop driver motor from moving backward
  }
  // if the right sensor is over the electrical tape and the left sensor is over the tile
  else if (RightsensorValue * 5 / 1024.0 >= 4.5 and LeftsensorValue * 5 / 1024.0 <= 4.5)
  { digitalWrite(2, HIGH);  // set passenger motor forward
    digitalWrite(7, LOW);   // stop driver motor from moving forward
    digitalWrite(8, LOW);   // stop driver motor from moving backward
  }
  // if both the right and left sensors are over the tile
  else if (RightsensorValue * 5 / 1024.0 <= 4.5 and LeftsensorValue * 5 / 1024.0 <= 4.5)
  { digitalWrite(8, LOW);   // stop driver motor from moving backward
    digitalWrite(2, HIGH);  // set passenger motor forward
    digitalWrite(7, HIGH);  // set driver motor forward
  }
  // if both the right and left sensors are over the electrical tape
  else if (RightsensorValue * 5 / 1024.0 >= 4.5 and LeftsensorValue * 5 / 1024.0 >= 4.5)
  { digitalWrite(2, HIGH);  // set passenger motor forward
    digitalWrite(7, LOW);   // stop driver motor from moving forward
    digitalWrite(8, HIGH);  // set driver motor backward
    delay(1300); // delay for 1.3 seconds to allow for 180 degree turn
  }
}
```
# Test Results
Our robot successfully completely a U-shaped path twice, doing 180 degree turns at the ends. This was accomplished using light sensors to detect a path of black tape on a white tile floor, and programming its motors to respond to the sensors.

# Discussion
The most difficult part of this lab was determining the correct logic for the Ardiuno code. Our biggest issue was coordinating the motor drivers to work together. At one point, our code was looping and causing one driver to be set to "forward" and "reverse" simultaneously. We fixed this by simplifying our code to take advantage of the built in Arduino loop. This also allowed our robot to move in a smooth motion, as opposed to moving in jumps for each pass of the loop. Another obstacle was the 180 degree turn. We attempted to program the robot to turn until one sensor had crossed the tape completely and was back on white tile, and the other remained on the tile. This is where we ran into the issue with our loop. To accomplish the task within the lab period, we opted to use a delayed turn, which only required calibrating the time required for the robot to turn until the line was back between its sensors. As long as our robot was relatively close to the correct position, the loop function allowed it to automatically correct itself back onto the path.