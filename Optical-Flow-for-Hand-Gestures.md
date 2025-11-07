# Optical Flow for Hand Gestures
## Introduction
When a camera records a video, each new frame can be thought of as a grid of pixels. If
something in the camera shot moves, some of the pixels get darker or lighter or shift around. The
idea of optical flow is a way for a computer to turn these tiny pixel changes into a motion vector,
which is basically your computer saying “how much and which way did the pixels move?” Once
we have these vectors, we can recognize patterns in the pixel changes to map things like a swipe
left or a push towards the camera, and make these actions perform a function on a given device.
## The Core Idea
The core idea behind optical flow is the brightness-constancy assumption, which states
that over a tiny time step, a pixel’s intensity stays roughly the same while its position changes.
Writing spatial gradients- the rate at which a pixel’s brightness changes as you move across the
image- as $I_x + I_y$ and the temporal gradient as $I_t$  we get the optical flow constraint: $I_x u + I_y v + I_t = 0$ where (u,v) is the two dimensional image velocity. This single equation has two unknowns, so we need another assumption to solve it.
## Common Ways to Estimate Flow
There are a few ways to estimate optical flow. Sparse flow (Lucas–Kanade) follows only
a handful of easy-to-see points, usually corners, because they’re stable from frame to frame. For
each point, it looks at a small patch of pixels and finds the motion that best explains how that
patch changed; using a pyramid lets it handle big movements. Dense flow tries to get a motion
vector at every pixel. Horn–Schunck does this by adding a “neighboring pixels should move
similarly” rule and solving one big optimization; Farnebäck fits tiny quadratic shapes to the
image and aligns them between frames. In practice, sparse is fast/light but can lose points on
smooth or blurry areas, while dense is more robust but costs more compute.

![alt](url)
<img width="884" height="236" alt="Screenshot 2025-11-07 025956" src="https://github.com/user-attachments/assets/5652bc96-baf2-443f-b971-4b870dceab7d" />

## From Flows to Command
Raw optical flow is noisy and low level, so it must be summarized within a small region of interest containing the hand. The common approach is to take the average flow vector in the region of interest. This makes it so that a strongly negative x component indicates a swipe to the left, and a strongly positive x component indicates a swipe to the right. Detecting towards or away motion is done by projecting vectors along rays from the region of interest’s center. Outward vectors indicate a push while inwards vectors indicate a pull.

![mywork1_sub](https://github.com/user-attachments/assets/1af28291-1d54-46f6-8482-e7b49e214985)

## Decision Logic and Reliability
Turning motions into commands needs rules to keep it from firing accidently. A common method is to debounce the signal. This means that you require the gesture condition to hold for around 150-300 ms before triggering. After the command is completed, add a short cooldown around 300 ms. This makes it so one big motion cannot trigger the command twice.
## Application and Use Cases
Optical flow gestures show up anywhere where quick and touch free control is useful. On the consumer side, they can be used for TV or laptop controls for tasks such as raising the volume or to navigate the menu. They can also be used in public kiosks where touching the screen would not be ideal.
	In robotics or drones, optical flow supports follow commands or simple land/stop gestures. Automotive interfaces explore in-air gestures for quick tasks such as skipping the song or raising the volume while allowing the driver to keep their hands near the wheel.
	For accessibility issues, optical flow can help those with speech impairments, allowing them to use gestures as an alternative to things that would otherwise be used by voice commands. Optical flow can also help those who cannot rely on fine motor controls. Slower swipes can substitute button pressing for those with limited dexterity.

<img width="850" height="392" alt="Comparison-of-Optical-Flow-and-Scene-Flow-For-four-stereo-images-of-a-traffic-scene-top" src="https://github.com/user-attachments/assets/df1f5970-3d08-4966-bedf-bc54fdcc061a" />

## Ethics, Privacy, and Safety
Camera based gesture systems need to be transparent and respectful by design. Processing should run on the device by default so videos or images are not uploaded. A clear camera active indicator should also be visible whenever the camera is in use. Storing images or sharing data in order to help with development should require explicit op in consent. It is also important to avoid skin color bias, so testing for this type of technology should be done across diverse skin tones, lighting, and backgrounds to avoid biases.
Safety includes both misuse and security. The camera should be used for gesture controls only, not for any kind of surveillance. The consumer should be aware of what is being captured, where it is being stored, and how to delete anything they don't want kept. If data is stored, it must be protected with encryption.

## Sources
https://www.nist.gov/itl/ai-risk-management-framework

https://www.ijcai.org/Proceedings/81-2/Papers/017.pdf

https://www.cs.toronto.edu/~fleet/research/Papers/flowChapter05.pdf

https://docs.opencv.org/4.x/d4/dee/tutorial_optical_flow.html





