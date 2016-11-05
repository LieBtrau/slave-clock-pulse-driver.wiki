# Issues
* The maximum voltage of 18V is not enough to drive the hour/minute hand in all conditions.  At least 20V is needed, which is out of range for the TC4427A.
* Because of the 20V requirement and higher than expected current consumption, the whole power supply must be revised.  Alkaline cells are no longer an option because too much of them would be needed in series.  They would last a year either.  NiMH is not an option either: low cell voltage, so a lot of them would be needed.  Circuitry needed to monitor individual cell voltages, to avoid deep discharge of cells.  Too many cells in series makes it costly to monitor all cells.

# Design data
## Altium CircuitMaker
The design has first been done using CircuitMaker.  The output has been used to create the PCB.
CircuitMaker doesn't work well with Linux. Sigh...
* [Source](http://workspace.circuitmaker.com/Projects/Details/christoph-tack-2/slave-clock-pulse-driver)
* [Schematic](https://drive.google.com/open?id=0B5_mAlpV8IjvYlV4cXJxeVFJTjA)
* [Assembly Drawing](https://drive.google.com/open?id=0B5_mAlpV8IjvdDkxQ2o4Ui1RU00)
* [Artwork (top+bottom)](https://drive.google.com/open?id=0B5_mAlpV8IjvQ2ZOMHNUalFBZUk)
* [Composite Drill Drawing](https://drive.google.com/open?id=0B5_mAlpV8IjvZzFoUnFnN1lVMmc)

## Cadsoft Eagle
Eagle has replaced CircuitMaker as PCB-design tool.  To get some experiences with it, after not having used Eagle for some years.  The CircuitMaker design has been redone using Eagle.  The PCB is a few millimeter larger on either side.  That's mainly because CircuitMaker offers a better rooting tool.  To make the rooting as clean in Eagle as in CircuitMaker would take a lot more time. 
* [Schematic](https://drive.google.com/open?id=0B5_mAlpV8IjveDVlTkxTdXo0UnM)
* [Assembly Drawing](https://drive.google.com/open?id=0B5_mAlpV8IjvZDBnVzdXODJWY3c)
* [Drill Drawing](https://drive.google.com/open?id=0B5_mAlpV8IjvRWVYZmUyM1Z2T3c)
* [BoM](https://drive.google.com/open?id=0B5_mAlpV8IjvZDcycURHQnUzTzA)