## Arduino IDE
  - [Download IDE](https://www.arduino.cc/en/donate/)

## LEDs
  - Calculation of resistance values ​​for LEDs
    + LED: 10pi / 2.1V, 20mA (Red, Green, Yellow)
```
# Vcc = Vf + Vr
  * Vr = ?v (Voltage of Resistance)
  * Vf = 2.1v (Voltage of LED)
  * Vcc = 5v (input voltage. Arduino input)
> 5v = 2.1v + Vr
> Vr = 2.9v
# resistance value = Vr / If
  * If = 20mv (Current value of LED)
> 2.9 / 0.02 = 145 Ohm
```


# Referencise
  - [Arduino Tutorial(Official)(Eng)](https://www.arduino.cc/en/Tutorial/HomePage)