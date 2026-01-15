# Overview
Autonomous drones are common unmanned aerial vehicles (UAVs) that operate without direction human control. These types of drones are more sophisticated compared to regular drones, requiring artificial intelligence (AI), machine learning, and sensor integration to operate independently. This is a revolutionary technology which transforms various industries by enhancing safety, efficiency and operational capabilities. 

Autonomous drones have a variety of applications, including emergency responses, surveying and mapping, film-making, and agriculture. These drones are reshaping the approach on how these tasks are performed, by eliminating human error and the extra costs of operating manually operated piloted drone systems. 

# System Architecture 

Autonomous drones combine hardware, software, and algorithms to perform tasks. The actual autonomy occurs in different layers:

**Perception Layer:** This layer captures data from the sensors to collect data from the environment. This layer processes raw sensor data to detect various obstacles, recognize landmarks, and understand flight zones for landing. 

**Localization/Mapping Layer:** This layer uses various algorithms and sensor fusion techniques to determine where the drone is located in the environment. The precise location of the drone is constantly updated, which ensures a safe and efficient navigation. 

**Planning/Decision-Making Layer:** This layer generates various trajectories and makes path-planning decisions. Once the drone knows its precise location, the environmental inputs and the final destination, it helps find a safe and efficient path to the final target.

**Control Layer**: This layer converts the trajectories of the drone into motor commands. It helps ensure a stable and accurate flight, even while the drone encounters harsh weather conditions or other unforeseen circumstances. 


# Levels of Autonomy
Similar to autonomous vehicles, there are different levels of autonomy that autonomous drones progress through. They are classified based on the amount of human intervention required.

**Level 0:** The drone is fully manual, with no automation. Every movement is handled by a human pilot.

**Level 1:** Pilot is still charge of the drone, but there are basic assistive features like altitude hold or auto-hover. 

**Level 2:** Drones can follow pre-programmed routes, but still require human oversight in case their trajectories change. 

**Level 3:** Drones can adapt to environmental changes and other unexpected obstacles, but a human pilot observes the mission and can intervene when necessary. 

**Level 4:** Drones can launch, execute and return from missions with minimal human intervention. Human operators are only needed for regulatory compliance

**Level 5:** Fully autonomous drone, they can manage every aspect of flight, decision making, and mission execution with no intervention from humans. 

Most autonomous drones today are between Levels 3 and 4, meaning they have advanced autonomous features, but still require some human intervention. 

# Sensors & Perception:
Autonomous drones rely on a diverse set of advanced sensors to enable its automation. These sensors capture valuable information which helps detect obstacles, maintain a stable flight, and estimate the motion. 

These sensors include:
* LiDAR and Radar: Help the drone see the surroundings. They help detect obstacles, and thereby avoid collisions by adjusting the route accordingly.

* Real-Time Kinematic GPS and IMU: Provides high-precision location accuracy, and provides velocity and positioning data to ensure a safe flight even in a GPS-denied environment.

* On-board Computers: These help process the data from the drones, and also run the autonomy software.

These sensors altogether collect data from the surrounding environment, and in turn, uses sensor fusion to create a unified representation of the environment, which helps enhance accuracy and reliability.

# Mapping and Localization 
Accurate mapping can be a tedious task for a drone, due to the limitations of GPS, and slow photogrammetry. To overcome these challenges, a new mapping technology called SLAM (Simultaneous Localization and Mapping) is becoming increasingly common with these drones. 

SLAM technology helps drones map unknown areas while tracking the position in real time, all without requiring the use of GPS. This is a game changer for industries that rely on using 3D maps. In traditional photogrammetry, hundreds of images are captured, and stitched together using software. In SLAM, mapping happens instantly as drone flies, resulting in faster decision making and more efficient workflows. 

There are different types of SLAM technologies that are used depending on the environment and mapping needs:

### LiDAR SLAM
![alt](https://www.thedroneu.com/wp-content/uploads/2024/03/What-is-LiDAR-Surveying.png)
This uses light detection and ranging sensors to scan the environment by sending out laser pulses using the LiDAR sensor and how long they take to return. This works even in low-light and poor visibility situations, and is highly accurate and precise, even in complex environments. 

### RGB-D SLAM 
![alt](https://www.thedroneu.com/wp-content/uploads/2025/04/slam2.png)
This uses a sophisticated RGB-D camera, which captures color images and depth information. This results in a high depth perception, improving navigation and accuracy. This creates a very high resolution 3D model, due to combining visual and depth data. 

### Visual SLAM
![alt](https://www.abiresearch.com/hubfs/Imported_Blog_Media/image-20240719073925-2-1-1.jpeg)
This uses cameras to perform localization and mapping, identifying environmental factors like edges and vertices and making references in the environment. It relies on visual information, and therefore it's good for well-lit settings. 

# Path Planning Algorithms
In order to ensure a safe and efficient flight to the drone's destination, path planning algorithms are used. These algorithms enable the drone to perceive its surrounding environment and compute an original path using onboard computational mapping systems and sensors. 

For global path planning, where the autonomous drone computes an optimal collision free route to the destination, common algorithms used include Dijkstra's Algoithm and A*. 

* **Dijkstra's Algorithm**: 
This algorithm is a common one used for finding the shortest and most optimized distances between two points. It uses a graph, and finds the shortest paths from the starting point to all vertices by iteratively traversing through nodes and updating distances to adjacent nodes. It can be optimized to perform quickly, however it might not be the most efficient when a lot of vertices exist on the map. 

![alt](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*rX7jt8J61Pyeu6Qb98mXUg.jpeg)

* **A\* Algorithm**
This algorithm focuses on searching the shortest path towards the destination point, as opposed to the shortest path to every vertex. It uses a heuristic h(u) to calculate the cost of a particular vertex in the graph. As long as the value is lower than/equal to actual distance, the heuristic is admissible and can compute an optimal path. The value of heuristic can have an impact on time complexity of algorithm. Variations of this algorithm have also been proposed for online path planning, such as D\* and Theta*, but are generally not preferred over A\* because of their slower time complexity. 
![alt](https://cdn.educba.com/academy/wp-content/uploads/2024/05/A-star-Algorithm.jpg)

# Conclusion
Autonomous Drone Navigation incorporates a combination of sensors, localization, and path planning algorithms to operate without human intervention. Through different levels of autonomy and layered architecture, these drones can perform complex tasks that aren't possible with regular drones. They can revolutionize different technologies, including emergency responses, film-making, agriculture, and other important areas. 


# Resources
1. [https://www.grepow.com/blog/what-are-autonomous-drones.html](https://www.grepow.com/blog/what-are-autonomous-drones.html)
2. [https://blog.aonic.com/my/blogs-drone-technology/5-benefits-of-autonomous-drones](https://blog.aonic.com/my/blogs-drone-technology/5-benefits-of-autonomous-drones)
3. [https://arxiv.org/html/2506.11400v1](https://arxiv.org/html/2506.11400v1)
4. [https://bonvaero.com/autonomous-drones/](https://bonvaero.com/autonomous-drones/)
5. [https://www.meegle.com/en_us/topics/autonomous-drones/autonomous-drone-perception-systems](https://www.meegle.com/en_us/topics/autonomous-drones/autonomous-drone-perception-systems)
6. [https://www.thedroneu.com/blog/slam-technology/](https://www.thedroneu.com/blog/slam-technology/)
7. [https://www.mdpi.com/2504-446X/7/3/169](https://www.mdpi.com/2504-446X/7/3/169)
8. [https://miro.medium.com/v2/resize:fit:1400/format:webp/1*rX7jt8J61Pyeu6Qb98mXUg.jpeg](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*rX7jt8J61Pyeu6Qb98mXUg.jpeg)
9. [(https://www.abiresearch.com/blog/simultaneous-localization-and-mapping)](https://www.abiresearch.com/blog/simultaneous-localization-and-mapping)