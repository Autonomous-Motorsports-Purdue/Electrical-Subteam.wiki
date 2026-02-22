Antispark for the vesc and battery.
## Why do we need an AntiSpark?
Why in rush current?
When you connect a battery to something like a motor controller (VESC), that controller has large input capacitors to stabilize the DC bus.
At the instant you connect it, those capacitors are uncharged (0 V), and the battery is 24 V — so from the battery’s point of view, it’s like shorting 24 V into a capacitor.

Capacitors look like short circuits at t = 0, so the initial current = V / very small resistance
When a cap is initial uncharged
	Vc(0) = 0
When you quickly apply a voltage Vs, Kirchhoff's Voltage Law
	Vs = Vr +Vc
At the instant of the connection
	Vc(0) = 0
	Vr = Vs
Ohms Law
	I(0) = Vs/R
	I = 12V/0.02Ohms = 600 A

Transient Current Equation (exponential decay)
	I(t) = VsRe-t/RC
Initially starts at 0 then asymptotically approaches Vs
	I(t) = Vs(1-e-t/RC)
	=RC
	=0.02*0.01
	=0.0002s = 0.2ms

Why a Short Circuit?
I=CdVdt
At time = 0, the voltage is changing very quickly (0-12 V "instantaneously") 
So dVdt is very very large

Why Do Sparks Happen?
E = 12CV2
Our capacitance is 10,000uF and our voltage is 12 Volts
	E = 12*(0.01)*(144)
E = 12*(0.01)*(144)
E =  0.72 Joules 




P = I2R
600 Amps and 0.02 resistance
	P = 6002*0.02
P =7200 Watts
Note
- An individual electric stove burner consumes between 1k and 3k watts and are 6-12 inches in diameter

-When two metal surfaces touch, they are not smooth. Under a microscope they are rough, and the tiny peaks called asperities touch or make the connections first. Instead of the full connector surface being around 10mm2 the asperities are on the magnitude of 10-8mm2 to 10-4mm2

Current density
	J = IArea
J = 60010-6=600000000 Amps per meters squared 

Why cant we leave it a high Ohm resistor
There are two stages in operation
When the capacitors are initially charging 
Vc(0) = 0
Vr = Vs
Ohms Law
I(0) = Vs/R

When the circuit is running and the capacitors are reasonably charged (99 percent)
	Vs = Vr +Vc
Vc  Vs
So Vr  0
Steady State
When the load is connected (the motors turn on and starts to run) and starts to draw current
The resistor now has current flowing across it
	Vr = IloadR
	Vs = IloadR
If Vs is 12 V and Iload is 2 Amps and resistance is 1000 Ohms
Vr = 2 * 2 = 4V
The battery only produces 12 Volts so with a high resistance the circuit will try to satisfy KVL so 
	Vr = (Very small Current)1000 = 12 Volts

Goal: High resistance at initial connection, reduce resistance at steadystate



Why do we use mosfets instead of mechanical switches?
When a switch closes:
* The contacts physically bounce
* The contacts physically bounce
* They do not close cleanly once
* They close then open then close and then open again
* Good amount of power loss and overall less efficient than mosfets 
## Antispark designs
https://github.com/msglazer/Anti-Spark_Switch?tab=readme-ov-file
