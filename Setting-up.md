## Arduino IDE
  - [Download IDE](https://www.arduino.cc/en/donate/)

## LEDs
  - Calculation of resistance values ​​for LEDs
    + LED: 10pi / 2.1V, 20mA (Red, Green, Yellow)
  - [LED Calculator](http://led.linear1.org/1led.wiz)
```
# Vcc = Vf + Vr
  * Vr = ?v (Resistance voltage)
  * Vf = 2.1v (LED forward voltage)
  * Vcc = 5v (Source voltage. Arduino input voltage)
> 5v = 2.1v + Vr
> Vr = 2.9v
# resistance value = Vr / If
  * If = 20mv (LED forward current)
> 2.9 / 0.02 = 145 Ohm
```


# Referencise
  - [Arduino Tutorial(Official)(Eng)](https://www.arduino.cc/en/Tutorial/HomePage)