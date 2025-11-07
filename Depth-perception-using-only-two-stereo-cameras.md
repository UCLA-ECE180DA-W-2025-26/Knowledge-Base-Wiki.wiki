# Overview

Depth perception is what allows both humans and machines to understand how far away objects are. In robotics, drones, and autonomous vehicles, depth estimation is important for navigation, mapping, and obstacle avoidance.

One of the easiest ways to achieve 3D perception is through stereo vision, which mimics real human eyesight. By using two cameras spaced apart at a fixed distance, we can calculate how far each object in a scene is based on the difference in how it appears in the left and right images, something called disparity.

This article explains the principles, setup, and implementation of stereo vision for depth perception using two cameras!

# The Principle of Stereo Vision

Stereo vision relies on a simple geometric idea known as triangulation. When two cameras are placed at a known distance apart, called the baseline, each camera captures the same scene from a slightly different angle.
For a single point, its projection onto each camera’s image plane will appear at different horizontal positions. The amount of this shift between the left and right images is called disparity.

The relationship between disparity and depth can be derived from similar triangles formed by the camera placement. If we denote 𝑓 as the focal length of the cameras, 𝐵 as the baseline distance between the two cameras, and 𝑑 as the measured disparity, the depth 𝑍 of an object can be expressed as:

<img width="103" height="58" alt="Screenshot 2025-11-05 at 11 19 02 PM" src="https://github.com/user-attachments/assets/49137545-0c93-464a-846f-23ebf15a7b6f" />


This equation shows that depth is inversely proportional to disparity; as objects move farther away, the difference between their positions in the two images becomes smaller. On the other hand, objects close to the cameras have large disparities.

In other words, when a 3D point P(X,Y,Z) is observed by both cameras, it projects to two points on the image planes, 𝑝𝐿(𝑥𝐿,𝑦) and 𝑝𝑅(𝑥𝑅,𝑦). The difference between the x-coordinates, 𝑑=𝑥𝐿−𝑥𝑅 is the disparity.

This simple mathematical relationship is what makes stereo depth perception possible. Actually, the process involves finding matching features in the left and right images, calculating their disparity, and then using the formula to determine how far away they are.

<img width="1000" height="304" alt="image" src="https://github.com/user-attachments/assets/87467d3a-ff39-432b-a480-8fa72143b724" />

# From Disparity to Depth

Once the images are calibrated and rectified, we then have to find the corresponding features between them. Each pixel in the left image is compared with pixels along the same row in the right image to locate the one that looks the most similar, for example, by comparing brightness patterns or texture blocks. The difference in the x-coordinate positions of these matching pixels is the disparity.

After we have calculated the disparity values for every pixel, they can be matched to actual distances using the triangulation equation. The result is a depth map, an image in which pixel intensity depicts the distance to each point in the scene. Brighter pixels mean closer objects, and darker pixels indicate farther ones.

The accuracy of the depth map depends on image quality, lighting, and surface texture. Plain white walls, which are surfaces that lack visual features, can make it difficult to find reliable matches. Also, strong lighting differences between the two cameras can lead to inconsistent disparities. In controlled environments, these issues can be solved using good lighting and careful camera alignment.

<img width="600" height="330" alt="image" src="https://github.com/user-attachments/assets/cc26206a-a810-4050-bd1c-3b5748440dee" />

# Matching Pixels to objects

Stereo vision creates a 3D model of a scene from many images. The essential step is the correspondence problem, which is the process of determining which pixel in the left image matches which pixel in the right image. Each pair of matching pixels "corresponds" to the same physical 3D point.

The simplest methods for patch similarity or correspondence are:

Sum of Squared Differences (SSD):
This measure computes the squared difference of pixel values between two patches and sums them. Minimizing SSD identifies the best match but can be sensitive to noise and lighting changes.

Sum of Absolute Differences (SAD):
This alternative sums the absolute difference between patches. It is better with outliers since large deviations have less influence.

<img width="900" height="700" alt="image" src="https://github.com/user-attachments/assets/9325401b-5364-46d4-9f62-4908c9c20a8f" />


# Real-World Applications

Stereo depth perception has become an important component in many modern technologies. In autonomous drones, stereo cameras allow for real-time 3D mapping and obstacle avoidance, especially indoors where GPS signals are unreliable and almost useless. In self-driving vehicles, stereo vision is used with the help of LiDAR and radar to spot lane boundaries, pedestrians, and nearby vehicles.

In industrial robotics, stereo systems enable robotic arms to recognize and grasp objects within millimeter precision. Augmented and virtual reality headsets use stereo cameras to reconstruct the user’s surroundings and place digital content to real-world surfaces. Even in medical imaging, stereo endoscopes can reconstruct detailed 3D models of internal organs, allowing surgeons to navigate more precisely.


# Sources
1) https://docs.luxonis.com/hardware/platform/depth/configuring-stereo-depth
2) https://johnwlambert.github.io/stereo/
3) https://dev.realsenseai.com/docs/stereo-depth-cameras-for-phones
4) https://wiki.dfrobot.com/brief_analysis_of_camera_principles
5) https://developer.arm.com/community/arm-community-blogs/b/mobile-graphics-and-gaming-blog/posts/the-rise-of-depth-on-mobile

Word count: 788