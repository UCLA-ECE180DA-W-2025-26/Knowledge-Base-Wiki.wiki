# Overview

Depth perception is what allows both humans and machines to understand how far away objects are. In robotics, drones, and autonomous vehicles, depth estimation is important for navigation, mapping, and obstacle avoidance.

One of the most accessible ways to achieve 3D perception is through stereo vision, which mimics human eyesight. By using two cameras spaced apart at a fixed distance, we can calculate how far each object in a scene is based on the difference in how it appears in the left and right images, something called disparity.

This article explains the principles, setup, and implementation of stereo vision for depth perception using two cameras

# The Principle of Stereo Vision

Stereo vision relies on a simple geometric idea known as triangulation. When two cameras are placed at a known distance apart, called the baseline, each camera captures the same scene from a slightly different angle.
For a single point in space, its projection onto each camera’s image plane will appear at slightly different horizontal positions. The amount of this shift between the left and right images is called disparity.

The relationship between disparity and depth can be derived from similar triangles formed by the camera geometry. If we denote 𝑓 as the focal length of the cameras, 𝐵 as the baseline distance between the two cameras, and 𝑑 as the measured disparity, the depth 𝑍 of an object can be expressed as:

<img width="103" height="58" alt="Screenshot 2025-11-05 at 11 19 02 PM" src="https://github.com/user-attachments/assets/49137545-0c93-464a-846f-23ebf15a7b6f" />


This equation shows that depth is inversely proportional to disparity: as objects move farther away, the difference between their positions in the two images becomes smaller. Objects close to the cameras, on the other hand, have large disparities.

This simple mathematical relationship is what makes stereo depth perception work. In practice, the process involves finding matching features in the left and right images, calculating their disparity, and then using the above formula to determine how far away they are.

<img width="1200" height="484" alt="image" src="https://github.com/user-attachments/assets/87467d3a-ff39-432b-a480-8fa72143b724" />


# Sources
1) https://docs.luxonis.com/hardware/platform/depth/configuring-stereo-depth
2) https://johnwlambert.github.io/stereo/