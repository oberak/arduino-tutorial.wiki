## LEDs
  - Specifications
    + Size: 10pi, 10mm
    + Voltage: 2.1v
    + Current: 20mA
    + Colors: Red, Green, Yellow
  - [Waterproof Metal LED](Waterproof-Metal-LED)

## Tutorial

### Hardware Required
  - Arduino Board
  - LED(2.1v, 20mA)
  - 150 ohm resistor

### Circuit
  ![Circuit diagram](https://www.arduino.cc/wiki/static/67ca7e6b6ba77d36ed20ff2b88178fa7/9bb7a/ExampleCircuit_bb.png)

### Code
  - Blink.ino
  - Arduino IDE > File > Examples > 01.Basics > Blink 
```c
// the setup function runs once when you press reset or power the board
void setup() {
  // initialize digital pin LED_BUILTIN as an output. Most boards have this LED connected to digital pin 13.
  pinMode(LED_BUILTIN, OUTPUT);
}

// the loop function runs over and over again forever
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for a second
}
```
  - Run

[![Video](https://i9.ytimg.com/vi/tl7hoUVor0o/mq2.jpg?sqp=CLSFw_0F&rs=AOn4CLDW5kV1F6Do4FpB37HN8cqu8uneWg)](https://youtu.be/tl7hoUVor0o)

## References
  - [LED resistance calculation](LED-resistance-calculation)
  - [Blink - Arduino tutorial](https://www.arduino.cc/en/Tutorial/BuiltInExamples/Blink)