# Facial Recognition Technology and Algorithmic Bias

## Introduction
Facial Recognition technology is a versatile technology used mainly for authentication and security purposes. It's appropriate name describes it's purpose very well: it verifies or identifies a persons face from a digital image or video. Facial recognition has grown ubiquitous through FaceID and Face Unlock, and alongside this growth have come challenges with algorithmic bias. This article will explore the background and underlying mechanisms of facial recognition, as well as the biases that encroach.

## Background and Advancements
The initial creation of facial recognition was first imagined by American researcher Woodrow Wilson Bledsoe(1), who considered the possibility of creating a facial recognition machine. Beldsoe concluded that the invention of such a machine, given the available technology, was impossible due to large data pool sizes and too many variables to consider in the image(lighting, shading, image clarity, etc. ). However, Beldsoe provided a stepping stone for future advances in technology by proposing plausible solutions to the problem. One of these proposals was to extract biometric **features** from an image to translate into a unique numerical fingerprint that can correctly describe someones unique face. This suggestion was taken literally as more markers/features were added with the progression of technology. However, computer scientists had yet to demonstrate a successful real-time model of facial recognition that was performant with Bledsoe's offered solution. This was until 1991, when MIT researcher published **Eigenfaces for Recognition** (2), which used took a new approach. The researchers used principal component analysis (i.e simplifying a data set into possibly unrelated features that minimized the variance of the data) to identify someone's face from a group of people. 

<figure>
  <img src="https://github.com/user-attachments/assets/7f926801-0ff1-48e8-a2e5-91ffb4b16e5a">
  <figcaption>Visualization of Principle Component Analysis, src: https://numxl.com/blogs/principal-component-analysis-pca-102/?srsltid=AfmBOopprUvnav5-x_TRFr43t9NmTh0OnPvhIiG1sBVwJlkdCouajhb1</figcaption>
</figure>

---

Following 1991, progress began slowing with a lack of helpful advancements in the facial recognition problem. This dulled progress was not a result of lack of incentive. In fact, there were several attempts of encouragement, such as the FERET program, which provided large public data sets, and The Face Recognition Grand Challenge proposed in 2005(3). From 2011 onwards, the modern era of facial recognition begins with the introduction of deep learning and convolutional neural networks used amongst evergrowing facial datasets. Positive pressure from industry began prioritizing facial recognition, with commercial giants like Facebook, Google, and Apple creating Deepface, Facenet, and eventually FaceID. Today, systems are trained on millions of images to learn complex facial representation via these neural networks, which has enabled higher levels of accuracy, speed, and reliability.

<figure>
  <img src="https://github.com/user-attachments/assets/98c40eac-90d6-4e2f-9822-bc38df66dc30">
  <figcaption>Visualization of Convolutional Neural Networks, src: https://medium.com/@prathammodi001/convolutional-neural-networks-for-dummies-a-step-by-step-cnn-tutorial-e68f464d608f</figcaption>
</figure>

---


## How Modern Facial Recognition Tech Works
Modern facial recognition systems use deep learning, a form of artificial intelligence that allows computers to learn patterns from large amounts of data. These systems are built mainly on convolutional neural networks (CNNs), which are specialized models for processing images. CNNs learn to detect patterns like edges, textures, and facial structures by passing the image through many layers, each capturing more complex details. The process of recognizing a face usually happens in four main steps: detection, alignment, feature extraction, and matching.

### Detection
In the detection step, the system first identifies where a face appears in an image or video. It does this by scanning small parts of the image and looking for pixel patterns that statistically resemble human faces. Once found, the system draws a box around the face and sends that region forward for analysis. After detection, the alignment step adjusts the face so it faces forward in a consistent position. For example, it might rotate the image slightly or scale it so the eyes and mouth align to fixed reference points. This standardization helps the computer compare different faces more accurately by reducing variation caused by pose or camera angle (4).

### Feature Extraction
The feature extraction stage is where the real power of deep learning comes into play. A CNN processes the aligned face through many layers of mathematical filters that extract increasingly complex features. Early layers may identify simple patterns such as edges or curves, while deeper layers recognize higher-level structures like eyes or cheekbones. The result is a numerical representation called an embedding, which captures the most important features of a person’s face in a compact vector (for example, a 128- or 512-dimensional array of numbers).

Systems such as FaceNet (Google) and ArcFace (Microsoft Research Asia) train these embeddings so that faces of the same person are represented by vectors that are close together, while faces of different people are far apart. Mathematically, this is often done by minimizing a distance function, for example, the Euclidean distance between two face embeddings. If two embeddings are represented by vectors A and B, their similarity can be measured as: 

$$d(A, B) = \sqrt{\sum_i (A_i - B_i)^2}$$

The model learns to minimize this distance for the same person and maximize it for different people. In systems like ArcFace, this is improved by applying an angular margin, which makes the model more sensitive to subtle differences in facial structure (4).


### Matching
Finally, in the matching step, the system compares embeddings to determine whether two faces belong to the same person. If the numerical distance between two embeddings is below a certain threshold, the faces are considered a match. Different models may focus on specific goals, such as improving accuracy under poor lighting or making the computation faster for real-time use. These design choices depend on the balance between speed, power, and precision that each application requires.

<figure>
  <img src="https://github.com/user-attachments/assets/dc5d89a3-8dac-4c33-91d3-7cc01d6b018d">
  <figcaption>Visualization of Convolutional Neural Networks, src: https://arxiv.org/pdf/1804.06655 </figcaption>
</figure>

---

## Ethical Issues
Modern facial recognition technology raises significant ethical concerns, primarily around algorithmic bias and security risks.

### Algorithmic Bias
Facial recognition systems often perform unevenly across demographic groups. Studies show that these systems typically yield lower accuracy when identifying women, people of color, and nonbinary individuals (5). For example, one influential report found error rates of up to 34.7 % for darker-skinned women compared with 0.8 % for lighter-skinned men (6). Another detailed analysis revealed that as image difficulties increased (e.g., pose, lighting), racial bias also grew, and achieving equal false accept rates required different thresholds for East Asian faces versus Caucasian faces (7). These biases stem from factors such as unbalanced training datasets, poorer image quality for under-represented groups, and thresholds optimized for majority populations (8). Because facial recognition is often used in law enforcement and security, misidentifications can have serious consequences, including wrongful arrests or increased surveillance of marginalized communities (9). Algorithmic bias, then, is a massive issue strung from poor quality data that needs to be considered extensively, specifically given it's unanimously helpful use case in criminal justice.

### Security and Privacy Issues
Beyond bias, facial recognition brings important security and privacy risks. When authorities deploy this technology in public spaces without adequate oversight, the potential for indiscriminate surveillance grows (10). These systems easily undermine user consent by bypassing individual agreements for surveillance. Furthermore, many systems can be exploited: adversarial attacks, spoofing (e.g., using masks or deepfakes), or leveraged thresholds may create vulnerabilities that let bad actors evade detection or trigger false matches intentionally (11). As such, security poses another pillar for which facial recognition must be build with in mind.

## Summary
In short, while modern facial recognition offers impressive capabilities and show-casings of advancements in modern technology, it also brings ethical and security challenges that cannot be ignored. These include demographic bias that disproportionately affects under-represented groups and surveillance concerns that jeopardize civil liberties. Addressing these issues requires not just technical fixes (like more diverse training data) but also strong oversight, transparency, and governance frameworks that protect individuals and communities.


## Resources
(1) https://eholgersson.wordpress.com/wp-content/uploads/2019/08/secondreport-bledsoe.pdf 

(2) https://direct.mit.edu/jocn/article/3/1/71/3025/Eigenfaces-for-Recognition

(3) https://www.mdpi.com/2079-9292/9/8/1188

(4) https://arxiv.org/pdf/1804.06655

(5) https://mitsloan.mit.edu/ideas-made-to-matter/unmasking-bias-facial-recognition-algorithms

(6) https://www.aclu-mn.org/en/news/biased-technology-automated-discrimination-facial-recognition

(7) https://arxiv.org/abs/1912.07398

(8) https://link.springer.com/article/10.1007/s00146-023-01634-z

(9) https://link.springer.com/article/10.1007/s00146-023-01634-z

(10) https://www.brookings.edu/articles/police-surveillance-and-facial-recognition-why-data-privacy-is-an-imperative-for-communities-of-color/

(11) https://arxiv.org/abs/2011.08809