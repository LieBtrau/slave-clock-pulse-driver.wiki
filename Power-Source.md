### Lithium Thionyl Chloride
* Get them for free, normally very expensive (€10 for A-size battery)
* 3.6V / 3.6Ah: doesn't need an LDO when powering 3V3 circuits.
* Not rechargeable

### Alkaline batteries
* 12x AA-alkaline: 2.0Ah -> 24Ah -> 4 months
* AA-alkaline batteries are the cheapest solution on the market when looking at the energy/cost ratio.  They're available in every retail store (for €0.5 to €1 per cell).  Be careful though, there can be a factor six(!) difference in energy content between the weakest and the strongest battery.  Putting 12 times 1.5V in series yields 18V, which drops down to 12V when the cells are nearly discharged. 
* These batteries should be disposed of in an environmental friendly way.  It feels like a waste having to throw away twelve batteries every few months.

### Lithium Polymer Battery Pack
* 3S 1C lipo battery pack (11.1V), 2600mAh -> 4months
* Price < $15
* LiPo's are not designed for low loads.  They must be discharged down to 3.85V in order to store them properly.
* Sources:
    * [Turnigy 2650mAh 3S 1C Lipoly Tx Pack (Futaba/JR)](https://www.hobbyking.com/en_us/turnigy-2650mah-3s-1c-lipoly-tx-pack-futaba-jr.html): 98x30x27mm
    * [Rhino 2620mAh 3S 11.1v Low-Discharge Transmitter Lipoly Pack](https://hobbyking.com/en_us/rhino-2620mah-3s-11-1v-low-discharge-transmitter-lipoly-pack.html): 102x30x26mm (size includes 1.5mm for clearance on all measurements)
    * [ZIPPY Flightmax 2500mAh Transmitter Pack (Futaba/JR)](https://hobbyking.com/en_us/zippy-flightmax-2500mah-transmitter-pack-futaba-jr.html): 99x31x26mm
* LiPo-Protection
    * [8254AA mountable on PCB, 50x16.5mm](https://www.aliexpress.com/item/3-series-11-1V-12V-12-6V-18650-lithium-battery-protection-board-anti-overcharge-and-over/32712150848.html?spm=2114.01020208.3.2.CxFZqM&ws_ab_test=searchweb0_0,searchweb201602_2_10091_10090_10088_10089,searchweb201603_1&btsid=6d257d9b-cde8-4c83-ab51-0a1b5300d62e)
    * [8254AA module (cheaper), 50x16mm](https://www.aliexpress.com/item/Brand-new-3-series-12V-18650-Lithium-battery-protection-board-11-1V-12-6V-prevent-overcharge/32680940447.html?spm=2114.01020208.3.27.dHNCal&ws_ab_test=searchweb0_0,searchweb201602_2_10091_10090_10088_10089,searchweb201603_1&btsid=4e21838b-285e-42ee-9570-17e16caec3d6)
* Charger:
    * [B3AC charger](https://www.aliexpress.com/item/1pcs-RC-IMAX-B3AC-LIPO-Battery-Charger-B3-7-4v-11-1v-Li-polymer-Lipo-Battery/32688542622.html?spm=2114.01010208.3.56.2DlAVk&ws_ab_test=searchweb0_0,searchweb201602_2,searchweb201603_1&btsid=26244aa4-4811-4be7-825f-effea6e39130)

### USB Power bank
* Not suited because of the low load currents.  The power bank will go in shutdown mode.  A solution would be to draw pulses of 200mA current at regular intervals.  That's really a waste of power.
* Includes protection circuitry.
* No specific charger needed.

