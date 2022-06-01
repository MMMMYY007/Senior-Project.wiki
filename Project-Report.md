Smart disposal machines that automatically enable waste disposal.


1. Brief Description


Arduino-based smart processing technology that automatically maintains cleanliness away from the environment of emptying and disposing of trash cans by hand.

2. Detail Description with starUML
We came up with the most effective circuit configuration with the first two sonic sensors and three thermometers. First, install an ultrasonic sensor in front of the trash can to determine the existence of the user. After that, when it comes out true, it opens the trash can lid. You can think of this as a similar principle to the current RFID food waste bin.
We didn't stop here, but I proceeded with the aim of automatically discharging garbage bags so that they could be cleaned up. The circuit is activated when another ultrasonic sensor is filled inside the trash can. First of all, there is an outlet that can be discharged into a garbage bag. As this outlet opens, the plate that goes to the outlet pushes the garbage bag. Naturally, garbage bags are discharged through the outlet, and as they are repeated, garbage bags are piled up in a single line. If the amount of trash in the trash can does not exist as much as a certain value of the ultrasonic sensor, the circuit circuit will not work.

3. Testing Ultrasonic Sensor with Servo Motors
