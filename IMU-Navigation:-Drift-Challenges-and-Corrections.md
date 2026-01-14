## 1. Introduction
An Inertial Measurement Unit (IMU) is an electronic device that measures angular velocity, specific forces, and sometimes the magnetic field to measure a body’s orientation and motion. A standard IMU combines data from accelerometers and gyroscopes to track movement in real time. Although highly useful for navigation and motion tracking, small sensor errors accumulate over time and cause drift that reduces position and orientation accuracy. This article examines the causes of drift and explores techniques that minimize and correct error propagation in IMUs.

<img src="https://github.com/user-attachments/assets/7e7da9d9-f655-4145-bd1d-275a823d8a24" alt="IMU_Setup_Layout1" width="500">


## 2. Physics & Math of IMU Navigation
**Accelerometers:** Accelerometers measure a body’s linear acceleration and the effect of gravity. Position data can be obtained by taking the double integral of acceleration with respect to time. After double integration, even a small bias can lead to quadratic growth in error. For example, following the derivative equation below, a steady bias of 0.01 m/s^2 equates to an error of 18m over just a minute and 64,800m over an hour. This compounding error, known as drift, will be examined further in Section 3.

![unnamed](https://github.com/user-attachments/assets/b0b35470-1770-414e-85d1-2908fc10c3dc)

**Gyroscopes:** Gyroscopes measure angular velocity (ω) to determine a body’s rate of change of orientation. A body’s orientation can be determined by integrating over angular velocity with respect to time. The angular velocity vector is converted to a skew-symmetric matrix to describe how this rotation acts on all three coordinate axes simultaneously.

<img width="488" height="202" alt="Screenshot 2025-11-07 at 11 31 26 AM" src="https://github.com/user-attachments/assets/535c802c-ecda-4e5e-b73a-dac0ce48a6be" />

Matrix form allows the IMU to update orientation in all directions at once using standard matrix operations. Small time steps continuously update the rotation estimate, typically represented as either a rotation matrix or quaternion. As with accelerometers, small errors in gyroscopes accumulate over time and cause orientation drift. The relationship between integration and error growth forms the foundation for understanding how drift develops and how it can be corrected.

## 3. How Drift Accumulates
Drift in IMU navigation accumulates from 3 main error sources: noise, bias, and random walk. Noise is a random, zero-mean variation in sensor values, changing from sample to sample. Although it averages to zero over short periods of time, integration converts it to drift and gradually spreads out position and orientation estimates. Bias is a constant offset in sensor measurements. Unlike random noise, bias is consistent and directional, making it easier to model or compensate. When integrated, it causes error that grows linearly in velocity and quadratically in position. Random walk, also known as bias instability, occurs when the bias itself varies over time. This is often due to temperature changes, vibrations, or sensor aging. Unlike fixed bias, bias instability is a random process where the standard deviation of error grows proportionally to the square root of time.

The Allan Variance method is used to measure and characterize error in IMUs. It involves calculating the variance over time and plotting the results on a log-log scale. The slope of the Allan deviation curve indicates the dominant error type: –½ for white noise, 0 for bias instability, and +½ for random walk. Identifying which error sources dominate at specific time intervals is essential for understanding and correcting drift in IMU-based systems.

<img width="782" height="472" alt="Screenshot 2025-11-07 at 11 35 07 AM" src="https://github.com/user-attachments/assets/a5110c76-6cff-4e82-a306-be2389ae9b07" />

## 4. Why This Matters in Real Systems
Drift directly affects performance in applications where IMUs are used for gesture tracking or camera pose estimation. A small orientation error causes a drone to tilt unintentionally or a gesture-controlled system to misinterpret a hand movement. In vision-based tracking, even minor drift leads to alignment errors over time. While IMUs perform well for short-term motion tracking, they are unreliable for long-term use without correction. In interactive systems, this degradation disrupts user experience, reduces control precision, and causes instability in real-time feedback loops. As we work toward using IMUs for extended periods, correction methods are essential for consistent accuracy and performance.
## 5. Correction Methods
**Calibration:** Each sensor has inherent offsets from manufacturing and environmental factors. Calibration removes fixed measurement errors from the IMU before motion tracking starts. This ensures that acceleration and angular velocity readings align with real-world values, preventing small sensor biases from the start.

**Zero-Velocity Updates (ZUPT):** ZUPT corrects drift by resetting velocity estimates when the system is stationary. When velocity is zero, integration error is forced to zero. This is an effective technique in applications with predictable stops, such as automotive systems or wearable motion tracking.

**Visual-Intertial Odometry (VIO):** VIO combines IMU data with camera measurements to estimate motion. The IMU provides fast, short-term motion updates, while visual tracking corrects long-term drift. By combining the two, VIO helps produce stable motion estimates.

**Complementary Filter:** Gyroscopes provide accurate short-term angular changes but drift over time. Accelerometers give noisy but stable long-term orientation. A complementary filter applies a high-pass filter to gyroscope data and a low-pass filter to accelerometer data. As a result, the gyroscope provides reliable short-term motion while maintaining long-term stability from the accelerometer. 

<img src="https://github.com/user-attachments/assets/a04c8cb5-e4a4-4a21-8ce7-da84c0e5c2d6" alt="efb_rfl" width="450">


**Sensor Fusion:** Sensor fusion combines data from multiple sensors such as an IMU, magnetometer, GPS, and camera to produce a single motion estimate. Sensor fusion uses probabilistic estimation methods like the Extended Kalman Filter (EKF) or Madgwick filter to continuously update the system’s position, velocity, and orientation. Each sensor contributes according to its reliability: IMUs capture fast, short-term motion, while GPS provides slower but absolute reference points. By comparing and correcting these data streams in real time, sensor fusion limits drift and maintains accurate tracking even during long-term or complex movements.
## 6. Conclusion
Drift is unavoidable in IMU sensors. Even with precise calibration and high-quality hardware, small errors accumulate through integration, reducing accuracy. However, techniques such as sensor fusion, periodic resets, and external landmarks can mitigate drift, keeping motion estimates stable and reliable over time. Ultimately, understanding both the challenges and correction methods of IMU drift is key to transforming raw sensor data into reliable navigation, allowing IMUs to serve as powerful tools for precise, stable motion tracking in real-world systems.
 


**Word Count:** 973


### Resources:
https://www.telecom-sync.com/files/pdfs/itsf/2015/day3/1130_Weiss_Shenoi_TDEV-Then_and_Now_ITSF-2015_v.20151022.pdf

https://inertiallabs.com/products/imu-inertial-measurement-units/

https://www.dexterindustries.com/manual/imu-sensor/

https://www.vectornav.com/resources/inertial-navigation-primer/math-fundamentals/math-filtering

https://arpg.github.io/papers/07989771.pdf

https://www.diva-portal.org/smash/get/diva2:1366127/FULLTEXT01.pdf

https://www.scitepress.org/papers/2017/64229/64229.pdf

https://liquidinstruments.com/application-notes/understanding-and-performing-allan-variance-measurements/

https://home.engineering.iastate.edu/~shermanp/AERE432/lectures/Rate%20Gyros/Allan%20variance.pdf

https://docs.optitrack.com/motive/imu-sensor-fusion


