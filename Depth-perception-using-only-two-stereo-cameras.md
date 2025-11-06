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

# From Disparity to Depth

Once the images are calibrated and rectified, the next step is to find the corresponding features between them. Each pixel in the left image is compared with pixels along the same row in the right image to locate the one that looks most similar — for example, by comparing brightness patterns or texture blocks. The difference in the x-coordinate positions of these matching pixels is the disparity.

After disparity values are computed for every pixel, they can be translated into actual distances using the triangulation equation. The result is a depth map, an image in which pixel intensity represents the distance to each point in the scene. Brighter pixels correspond to closer objects, and darker pixels indicate farther ones.

The accuracy of the depth map depends heavily on image quality, lighting, and surface texture. Surfaces that lack visual features, such as plain white walls, can make it difficult to find reliable matches. Similarly, strong lighting differences between the two cameras can lead to inconsistent disparities. In controlled environments, these issues can be mitigated through good lighting and careful camera alignment.

<img width="2432" height="1640" alt="image" src="https://github.com/user-attachments/assets/cc26206a-a810-4050-bd1c-3b5748440dee" />


# Sources
1) https://docs.luxonis.com/hardware/platform/depth/configuring-stereo-depth
2) https://johnwlambert.github.io/stereo/