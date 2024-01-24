Here is an initial demo of the Unity Drone Digital Twin. For now it's very basic, just using bare forces to move the drone, might need to incorporate setting some minimum or maximums for allowed thrust, although at that point it's already acting like a flight controller on it's own. Maybe look into getting an already built drone asset?

https://github.com/usfsoar/NSL_23-24_PayloadEECS/assets/89555610/bd7ede7b-47ec-499b-b8b3-b65e945f30a4

**NOTE** Forces aren't being applied to the Drone object itself but instead the forces are being applied individually to the spheres that act like propeller stand-ins, and they are attached to the drone via Fixed Joint