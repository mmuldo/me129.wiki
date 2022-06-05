The Ultrasonic class is used to measure the distance to objects in front of the robot. Some of the important attributes include.
- 'pigpio' instance
- state
- distance
- start time

## 'rising_x'
There are three rising functions for the three ultrasonic sensors. This function is automatically called when a pulse is created by the 
trigger function. This creates a timestamp of when the ultrasonic was triggered.


## 'falling_x'
There are three falling functions for the three ultrasonic sensors. This sensor is automatically called when the sensor detects a reflected ultrasonic sound wave. Then the distance is measured to the object that the sound wave reflected off of by using distance = (speed of sound)/(2*time to response). This value is then stored as the distance to the object for a specific direction relating to which ultrasonic sensor it was that was pinged.

## 'trigger'
This function pulses the ultrasonic sensors and is what starts the rising and falling of the ultrasonic sensors. All that is needed to start 
and ultrasonic pulse is to call trigger()
