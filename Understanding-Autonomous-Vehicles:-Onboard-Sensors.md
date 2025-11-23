# Introduction
Autonomous vehicles have gained significant prominence in recent years in the form of Tesla and Waymo as popular consumer-grade vehicles. They have increased convenience and safety for the user as they take control away from the user and use AI to make the best choice in any given situation. Using a combination of different sensors to be able to properly assess the environment the vehicle is in and machine learning models to identify and make correct choices in paths to take, autonomous vehicles may take over in the future.
# Levels of Autonomy
Before learning how autonomous vehicles use sensors and AI, the level of autonomy is important to understand when it comes to these vehicles.

For autonomous vehicles, level 0 means no automation, level 1 means a single automated system such as steering or cruise control, and level 2 means the vehicle can control both steering and accelerating but a human sits in the driver seat and can take control of the vehicle at any time. Tesla Autopilot currently sits at Level 2 autonomy. Level 3 autonomy is a subtle change but an important one, as it allows the vehicles to make some informed decisions by itself. For example, a vehicle can decide to move past a slow-moving vehicle. They still, like level 2, require human override. Level 4 autonomy is when no human override is required and vehicles can operate by themselves in their domains. Waymo and other self-driving taxi services fall in this domain. The final level for autonomous vehicles is 5, and the main difference from level 4 is that they can be driven in any environment without designated zones. Currently, no autonomous vehicle created has achieved level 5 autonomy.
# Sensors
Now, sensors are an important component for autonomous vehicles. For autonomous vehicles gather data to perceive their surroundings, they use different onboard sensors, including LiDAR, RADAR, cameras, which are supplemented by ultrasonic sensors, IMUs, and GNSS, in tandem to get a complete picture.

LiDAR works with a small laser pointing at a surface and measuring the time it takes for that laser to return. It can then calculate the distance from the source to a point by multiplying the time elapsed by the speed of the light and dividing by 2 for the distance to and from. This is then repeated by millions of different lasers to get an accurate view from around the source. The image below shows how LiDAR is used in an autonomous vehicle to create a map of objects around the car.

![alt](https://www.yellowscan.com/wp-content/uploads/2025/06/1_vrB0Jrbt4Sjhkw2g_ZOqhA.webp)

Cameras provide detailed visual information, allowing for quick object recognition. In autonomous vehicles, multiple cameras are used together to create a 360-degree view of the environment. While cameras are the best sensors for accurate visuals of the space around a car, they have limitations in low-visibility environments where they have a hard time sensing objects. The image below shows how Cameras can be used for quick object recognition when compared to LiDAR.

![alt](https://blogs.nvidia.com/wp-content/uploads/2019/04/ADAS-IMG_0052.jpg)

RADAR works by sending out brief pulses of radio waves and calculating the the amount of time it takes for that pulse to hit an object and return to determine the distance to a point. While it sounds similar to LiDAR, one important aspect of RADAR is that it can determine velocity of an object as the pulse it sends shifts once it hits an object, which can be used to determine the velocity. This is incredibly useful for autonomous vehicles that need to keep track of other vehicles on the road, with constant shifting velocities. The image below shows a comparison of LiDAR, RADAR, and camera and their strengths and weaknesses.

![alt](https://www.hesaitech.com/wp-content/uploads/2023/05/image-21-1024x492-1.png)

Ultrasonic sensors, similar to RADAR and LiDAR, send out a wave, this time a sound wave, at a high frequency that humans can't hear, and calculate the distance to a point by seeing the time it takes for that wave to hit the point and return. Overall, best in low-speed environments like parking lots and are much more-cost effective than LiDAR. IMUs are typically used in autonomous vehicles to measure their linear acceleration and angular rate with an accelerometer and gyroscope. This helps as IMUs give constant real-time data on a vehicle's motion and orientation and are helpful when GNSS data is unreliable like in tunnels. GNSS helps self-driving cars in locating exactly where they are in a global position.

Overall, all these sensors work in tandem to provide data for autonomous vehicles to work with. LiDAR, RADAR, and camera provide perception of the vehicle while GNSS and IMU provide localization of the vehicle. The weaknesses of camera, such as weak depth perception, is made up by LiDAR, providing precise and unobscured depth perception. Vice versa, LiDAR's weakness of having no form of visibility is made up by camera's detailed visual information. Similarly, RADAR and LiDAR work together with RADAR giving longer range detection of objects and information on their movement while LiDAR provides a precisely sensing the area and actualy can confirm the data RADAR reads.

With the data received from these sensors, the autonomous vehicles need to make sense of it and make a choice using AI.

# Understanding how AI chooses to make decisions
Using the data from the sensors in self-driving cars, machine learning models are used to identify the objects within the view of a car in real-time. To classify objects accurately, models rely on large datasets collected from real-world environments.

# Challenges
Although autonomous vehicles are incredibly useful to humans in both convenience and safety, there are a few caveats to consider. First of all, they aren't built to operate in heavy snow yet. While this may change in the future, as Waymo's ability to operate in thunderstorms and dust storms has changed, it currently is an issue to look before autonomous vehicles can be viable in every location.

The other giant challenge revolving autonomous vehicles is the ethical aspect. For example, in the instance that damage is not preventable, what choice would the autonomous vehicle make. 
# References
[https://www.yellowscan.com/knowledge/how-does-lidar-work/](https://www.yellowscan.com/knowledge/how-does-lidar-work/)

[https://www.synopsys.com/blogs/chip-design/autonomous-driving-levels.html](https://www.synopsys.com/blogs/chip-design/autonomous-driving-levels.html)

[https://www.noaa.gov/jetstream/doppler/how-radar-works](https://www.noaa.gov/jetstream/doppler/how-radar-works)

[https://caradas.com/understanding-ultrasonic-sensors-in-cars/](https://caradas.com/understanding-ultrasonic-sensors-in-cars/)

[https://www.septentrio.com/en/learn-more/insights/role-gnss-localization-safe-assisted-driving](https://www.septentrio.com/en/learn-more/insights/role-gnss-localization-safe-assisted-driving)