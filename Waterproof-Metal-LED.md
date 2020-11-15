## Buy
  - Price: [0.99$ / 1 PCS](https://www.aliexpress.com/item/4000222456611.html?spm=a2g0s.9042311.0.0.36d04c4dS08ZTA)

![Waterproof Metal LED](https://user-images.githubusercontent.com/12992884/99178820-7fd2e680-275a-11eb-9f35-cc89e3922e1a.png)

## Specification
  - Voltage: 5v
  - Current: 20mA
  - Size: 16Pi, 16mm
  - Color: Blue, Green Yellow

## Circuit
![Circuit](https://user-images.githubusercontent.com/12992884/99178887-2919dc80-275b-11eb-9d64-e43a33aff281.png)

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

[![Video](https://i9.ytimg.com/vi/QQ-b5cKumDA/mq2.jpg?sqp=CMyvw_0F&rs=AOn4CLBV-GjbnGLxo1xpK8_HMmefXalJ0A)](https://youtu.be/QQ-b5cKumDA)
