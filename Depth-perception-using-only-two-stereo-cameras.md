# Overview

Depth perception is what allows both humans and machines to understand how far away objects are. In robotics, drones, and autonomous vehicles, depth estimation is essential for navigation, mapping, and obstacle avoidance.

One of the most accessible ways to achieve 3D perception is through stereo vision, which mimics human eyesight. By using two cameras spaced apart at a fixed distance, we can calculate how far each object in a scene is based on the difference in how it appears in the left and right images, a property called disparity.

This article explains the principles, setup, and implementation of stereo vision for depth perception using two cameras