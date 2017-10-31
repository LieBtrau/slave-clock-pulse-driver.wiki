# Initial calibration
The pulse driver is equipped with a 10ppm crystal.  If left uncalibrated, the average daily rate is better than +/- 1 second.  For many applications that's more than accurate enough.  
However, with a little effort, we can do much better.  
The clock frequency, divided by eight, is brought out on pin 5 of the ATTINY.  With a frequency counter, we can verify if the output frequency is close to the theoretical 4096Hz.  
The frequency correction will be done in firmware.  If the clock frequency is too high, then pulses will have to be skipped.  If the clock frequency is too high, then artificial pulses will have to be inserted.  
The source code of the ATTINY firmware describes the adjustments to be made according to the measured frequency.

# Ageing
After course of time, the clock frequency will start drift.  That's the nature of quartz crystals.  For the crystal used in this applicaton, the drift rate is about one second every four days.  Yearly calibration is advised for optimum results.