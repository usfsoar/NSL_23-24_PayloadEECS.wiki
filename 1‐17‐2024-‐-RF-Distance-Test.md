# Testing Objective
- [x] To test the signal strength of our [lora](https://reyax.com/products/rylr998/) module at long distances and it's triggering logic for `manual triggering`.

# Methodology
We put a prototype of the `deployment module` (the same connections just on a breadboard), hooked it up to the stepper motor driver, hooked up the stepper motor and put all of that in a box that some of the leads drove around in a truck. Meanwhile back in the shop another lead sent `PING` commands from the ground station module.
```mermaid
flowchart LR
a[LORA] === E[ESP32S3]
E === D[TB6600 Stepper Driver]
B[14v Battery] === D
B[14v Battery] === C[Buck converter]
C === E
D === s[Stepper Motor]
```

# Results
We were able to get a response for the `PING` commands up to `950 ft`:

![image](https://github.com/usfsoar/NSL_23-24_PayloadEECS/assets/89555610/eb2f4099-dd1a-442c-b8f6-9c3cbe41cd92)

When the module was on it's way back it received and replied to the `DEPLOY` command at around `689 ft`

![image](https://github.com/usfsoar/NSL_23-24_PayloadEECS/assets/89555610/f5f5b7c6-7463-42ee-9340-c829d0153167)

As it was reported apparently the triggering logic did execute correctly when it got in range.