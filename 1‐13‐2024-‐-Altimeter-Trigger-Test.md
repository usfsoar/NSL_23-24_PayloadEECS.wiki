# Testing Objective
- [x] To test the logic in the microcontroller to see how well it responded to the Altimeter module at real world increased height.
- [x] To test the deployment logic and stepper motor correct functionality.

# Methodology
We hooked up the BMP390 module to the ESP32S3 on a breadboard, using the exact same pins the final version will use. We hooked that up to the [stepper motor driver](https://www.amazon.com/Stepper-DC9-42V-Subdivision-Controller-MicroStepping/dp/B08SG7L54W/ref=sr_1_6?keywords=tb6600+stepper+motor+driver&sr=8-6) and hooked the stepper motor to that driver
```mermaid
flowchart LR
a[BMP390] === E[ESP32S3]
E === D[TB6600 Stepper Driver]
B[14v Battery] === D
B[14v Battery] === C[Buck converter]
C === E
D === s[Stepper Motor]
```
We then proceeded to go to the [laurel parking garage](https://maps.app.goo.gl/kje8jKBgJGmYyfL68) and climb up the stairs to get altimeter data and test the triggering procedure.
## Testing the triggering procedure
To test the triggering procedure we basically made sure to get a maximum value (by going to the top floor of the parking garage) to simulate getting to `apogee` and then we walked down the stairs to simulate the rocket starting to descend. Our desire is for our code to trigger right after apogee and starting descent.

# Results
The following altimeter values were recorded at each floor of the parking garage:
floor | height |
--- | ---
1st | -13.7
2nd | -9.8
3rd | -6.5
4th | -2.8
5th | 0.3

> Based on this values we executed our testing making `0` as a threshold (so that it would only activate past the 5th floor).

Triggering logic results are in the following video:

https://github.com/usfsoar/NSL_23-24_PayloadEECS/assets/89555610/fdfd69be-df8a-44db-a349-adfd432b6527


