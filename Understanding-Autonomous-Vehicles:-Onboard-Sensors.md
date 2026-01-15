# Introduction
Autonomous vehicles have gained significant prominence in recent years in the form of Tesla and Waymo as popular consumer-grade vehicles. They have increased convenience and safety for the user as they take control away from the user and use AI to make the best choice in any given situation. Using a combination of different sensors to be able to properly assess the environment the vehicle is in and machine learning models to identify and make correct choices in paths to take, autonomous vehicles may take over in the future.

# Sensors
Now, sensors are an important component for autonomous vehicles. For autonomous vehicles to gather data to perceive their surroundings, they use different onboard sensors, including LiDAR, RADAR, cameras, which are supplemented by ultrasonic sensors, IMUs, and GNSS, in tandem to get a complete picture.
## LiDAR
LiDAR works with a small laser pointing at a surface and measuring the time it takes for that laser to return. It can then calculate the distance from the source to a point by multiplying the time elapsed by the speed of the light and dividing by 2 for the distance to and from. This is then repeated by millions of different lasers to get an accurate view from around the source. The image below shows how LiDAR is used in an autonomous vehicle to create a map of objects around the car.

![alt](https://www.yellowscan.com/wp-content/uploads/2025/06/1_vrB0Jrbt4Sjhkw2g_ZOqhA.webp)
## Camera
Cameras provide detailed visual information, allowing for quick object recognition. In autonomous vehicles, multiple cameras are used together to create a 360-degree view of the environment. While cameras are the best sensors for accurate visuals of the space around a car, they have limitations in low-visibility environments where they have a hard time sensing objects. The image below shows how Cameras can be used for quick object recognition when compared to LiDAR.

![alt](https://blogs.nvidia.com/wp-content/uploads/2019/04/ADAS-IMG_0052.jpg)
## RADAR
RADAR works by sending out brief pulses of radio waves and calculating the amount of time it takes for that pulse to hit an object and return to determine the distance to a point. While it sounds similar to LiDAR, one important aspect of RADAR is that it can determine velocity of an object as the pulse it sends shifts once it hits an object, which can be used to determine the velocity. This is incredibly useful for autonomous vehicles that need to keep track of other vehicles on the road, with constant shifting velocities. The image below shows a comparison of LiDAR, RADAR, and camera and their strengths and weaknesses.

![alt](https://www.hesaitech.com/wp-content/uploads/2023/05/image-21-1024x492-1.png)
## Other Complimentary Sensors
Ultrasonic sensors, similar to RADAR and LiDAR, send out a wave, this time a sound wave, at a high frequency that humans can't hear, and calculate the distance to a point by seeing the time it takes for that wave to hit the point and return. Overall, best in low-speed environments like parking lots and are much more-cost effective than LiDAR. IMUs are typically used in autonomous vehicles to measure their linear acceleration and angular rate with an accelerometer and gyroscope. This helps as IMUs give constant real-time data on a vehicle's motion and orientation and are helpful when GNSS data is unreliable like in tunnels. GNSS helps self-driving cars in locating exactly where they are in a global position.
# Working in Tandem
All these sensors work in tandem to provide data for autonomous vehicles to work with. LiDAR, RADAR, camera, and ultrasonic sensors provide perception of the vehicle while GNSS and IMU provide localization of the vehicle. While using all these sensors together may seem redundant, it increases safety by making up for each other's weaknesses and ensures that data is always correct through multiple sources.

The weakness of camera sensors, with its weak depth perception, is made up for in LiDAR sensors, providing precise and unobscured depth perception. Vice versa, LiDAR's weakness of having no form of visibility is made up by the camera’s detailed visual information. Similarly, RADAR and LiDAR work together with RADAR giving longer range detection of objects and information on their movement while LiDAR provides a precise image of the area and actually can confirm the data RADAR reads. There’s also ultrasonic sensors, which may be slower and less precise than LiDAR sensors, but still have their uses in being better at sensing reflective services and overall being much more cost-effective than LiDAR. They often serve as parking sensors.

# Sensor Fusion and Systems

Sensors are vital to the future of autonomous vehicles and as they become more mainstream in the future, it’s important to understand how exactly these systems that use these sensors work. Sensor fusion is essentially the process of combining sensor data so that the combined data can have the least amount of uncertainty in its results. For example, we’ve already talked about how the sensors work in tandem to make up for each other's weaknesses. Sensor fusion is the culmination of that as it combines the strengths of each sensor together to create the most accurate view of the world around. It is the basis for any system an autonomous vehicle uses to perceive its surroundings.

To perceive the world around them, autonomous vehicles first use sensors to obtain information on the environment. Then, they segment that information into similar data points such as road lanes, pedestrians, and sidewalks. Afterwards, they classify each of those segmented categories into relevant and irrelevant data. For example, a man sitting on his chair 100 meters behind the direction of travel for a self-driving vehicle would be considered irrelevant data while an open space in the road to avoid an accident would be relevant. Finally, sensors will continue to constantly monitor the relevant objects and send all this information so that the AI can make the best decisions possible. All in all, the quality of the sensors of an autonomous vehicle directly correspond to the quality of the data received and the ability for the AI to make the best decisions possible.

# References
[https://www.yellowscan.com/knowledge/how-does-lidar-work/](https://www.yellowscan.com/knowledge/how-does-lidar-work/)

[https://www.synopsys.com/blogs/chip-design/autonomous-driving-levels.html](https://www.synopsys.com/blogs/chip-design/autonomous-driving-levels.html)

[https://www.noaa.gov/jetstream/doppler/how-radar-works](https://www.noaa.gov/jetstream/doppler/how-radar-works)

[https://caradas.com/understanding-ultrasonic-sensors-in-cars/](https://caradas.com/understanding-ultrasonic-sensors-in-cars/)

[https://www.septentrio.com/en/learn-more/insights/role-gnss-localization-safe-assisted-driving](https://www.septentrio.com/en/learn-more/insights/role-gnss-localization-safe-assisted-driving)

[https://chaklader.medium.com/sensor-fusion-techniques-in-autonomous-vehicle-navigation-delving-into-various-methodologies-and-c95acc67e3af](https://chaklader.medium.com/sensor-fusion-techniques-in-autonomous-vehicle-navigation-delving-into-various-methodologies-and-c95acc67e3af)

[https://blog.rgbsi.com/sensor-fusion-autonomous-driving-systems-part-1](https://blog.rgbsi.com/sensor-fusion-autonomous-driving-systems-part-1)