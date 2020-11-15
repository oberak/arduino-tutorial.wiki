## LED resistance calculation
  - LED: 10pi / 2.1V, 20mA (Red, Green, Yellow)
  - [LED Calculator](http://led.linear1.org/1led.wiz?VS=5;VF=2.1;ID=20)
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
![LED resistance](https://user-images.githubusercontent.com/12992884/99171497-e3eeae00-274c-11eb-9e1e-e87c8f965d11.png)