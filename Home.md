# Lab 7 - Microcontrollers

# By: Amelia Bolin, James Nichols, and Thomas Ruggles
# Summary

# Materials

# Assembly Procedures

# Test Equipment

# Test Procedures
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

# Discussion
