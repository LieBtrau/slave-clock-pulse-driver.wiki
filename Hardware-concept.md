## H-bridge
* The clock hand for hour/minute and the one for the seconds in the MCS-973C1 have separate mechanics and circuitry.  Two H-bridges are needed.  An IC has been chosen, because it's cheaper, can switch more current and is more compact than a discrete solution.

## MCU
The ATTiny-A family has been chosen.  These ICs have recently been optimized for low power.  The device used can be clocked by a quartz crystal and has enough IO for the control of two H-bridges.  A 6-pin programming interface has been added for ease of firmware development.

## Power supply
### Second hand
* The slave clock needs 24V according to the spec.  Some tests showed that 10V-pulses also work to control the seconds.  

### Hour / minute hand
* This one needs at least 20VDC.  Several options have been brought up and shot down:
 * Using 1:3 pulse transformers: to transfer a 100ms pulse, a transfo with huge (1Henry / 9Henry) coils would be needed.
 * Adding 20 alkaline batteries in series: too cumbersome.  The second hand would also work on 30V then, which is a waste of power.
 * A voltage multiplier circuit.  Simulation showed that the multiplier has a hard time supplying the 15mA coil current for 100ms.
* The most obvious choice remains: using a boost converter.  Turning it on for some 100ms every 30s to advance the hour/minute hand.

## Power consumption
* Second hand: 45ms/500ms * (10V)² / 2Kohm = 4.5mW
* Hour minute hand: 
 * Power for the hand: 100ms/30s * (20V)² / 2Kohm = 700uW
 * Efficiency of the boost converter at 20V/2Kohm = 10mA -> 75% -> 700uW / 0.75 = 900uW
* MCU+bridge for second hand: 0.1mA, at 18V : 1.8mW
* Total: 10mW -> 316KJ/year = 87.7Wh/year

## Power source
* [Power Source]

## MCU Voltage regulator
* The H-bridge are directly fed by the batteries.  This voltage is too high for the MCU.  It needs to be converted down to something in the range of 1.8 to 5.5V.  3.3V has been chosen as MCU power supply.  
* The MCU, which is the only 3.3V load, draws very little current.  An SMPS would consume too much quiescent current, so a linear regulator has been chosen.  Most ICs are only suited for lower input voltages. The ones that can handle the input voltage, have a high quiescent current.  That's the reason why a simple discrete regulator has been built.