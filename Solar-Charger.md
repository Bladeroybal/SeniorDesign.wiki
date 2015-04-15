Specifications/ Constraints of Small Scale Solar Charger:

Deliverables for Week of April 6
1. Working demo of small scale solar charger

Potential Deliverables for Week of April 13
1. Perform tests on small scale demo to determine:
*  Charge time for AA battery using charger
* Average charge available from solar charger to power AA battery
2. Begin component part calculations for larger scale charger

|              | Charging Current (mA) | Solar Panel Voltage (V) |
|--------------|-----------------------|-------------------------|
|              | 2                     | 0.72                    |
| Sat 11, 10am | 1.2                   | 0.6                     |
| Sat 11, 12pm | 1                     | 7.25                    |
| Sat 11, 1pm  | 2.35                  | 9.1                     |
| Mon 13, 11am | 15                    | 9                       |
| Mon 13, 1pm  | 80                    | 8.3                     |

Battery Ratings:
---

NiMH 2.4V (2 1.2V AA batteries in series), 2300mAh current rating

*Most NiMH batteries have an efficiency rating between (80%-90%)

After doing some research, found the safest way to charge battery was by a method known as trickle 

charging.

Trickle Charging charges the battery with a charge current between 2.5% and 10% of the current rating

10% * 2300mAh = 230mAh

2.5% * 2300mAh = 57.5mAh

Charging current should be between 57.5mAh and 230mAh.

Solar Cell Ratings:
---

6V, 1.8W, with a 300mA current at peak power

The specific solar cell was chosen because of the current’s rating which is around the required charging 

current requirements. Assuming the solar panel is not always operating at ideal outdoor conditions, the 

current is going to be lower than the rated 300mA most of the time.

Calculations to determine charge time:
---

Pre-Measurement Calculation

Assuming charging current is 230mAh 

Charge Time = (Battery Current Rating)/(Solar Current)/(Battery efficiency) 

= 2300mAh/230mA/0.8 = 12.5 hours, assuming battery is completely dead

Post-Measurement Calculations

Charging current from the solar cell was much lower than expected. Expected values ranging from 

(50mA to 250mA), but as tabulated values show this was not the case.

Charge Time = (Battery Current Rating)/(Solar Current)/(Battery efficiency) 

= 2300mAh/80mA/0.8 = 35.94 hours, assuming battery is completely dead

It is important to note however that most of these measurements were taken in cloudy weather, where 

there was little to no sunlight detectable.