# Introduction
The use of Artificial Intelligence has revolutionized modern health care. Its ability to detect skin cancer is one of its most promising aspects. AI models can detect early signs of skin cancer, as they are trained on a large dataset of skin images. This allows it to identify subtle patterns, textures, and colors which may indicate abnormal growth. AI cuts down the length of diagnosis by cutting down on previous conventional methods, ultimately guiding doctors towards more confident and knowledgeable decisions.

This article will investigate the development of AI in skin cancer detection, how these systems are trained, and applied in medical settings, along with the ethical and practical challenges associated with it.

# Background and Advancements in Skin Cancer Detection
Skin cancer is one of the most dangerous and common types of cancer. Within the US, there are roughly 100,000 new cases each year, with a majority being melanoma. Melanoma is the most dangerous types of skin cancer, as it can quickly spread to other parts of the body. Even though it is the most deadly, it has a 99.6% survival rate when diagnosed at an early stage, but quickly drops to ~20% when undiagnosed (1). Conventional methods of diagnosis involve visual examinations and when needed, a small sample of tissue is taken called a biopsy. While these methods have saved numerous lives, they are ultimately prone to human errors.In order to address these limitations, researchers have turned towards AI, specifically Machine Learning and Deep Learning. Through these methods, they are able to analyze thousands of images, classifying skin cancer wherever it occurs. 

# How AI for Skin Cancer Detection works
The most prominent method for skin cancer detection has been through the use of Convolutional Neural Networks (CNN). They excel in visual information, automatically identifying features, such as colors, shapes and textures. Through a pre-trained CNN based automated framework, a research group was able to obtain a classification accuracy score of 98.33%. (2). Figure 1 represents the structure of the CNN used by the research group. It uses the architecture DenseNet as a feature extractor and MLP as a classifier.DenseNet was introduced in 2017 in a paper titled "Densely Connected Convolutional Networks" (3). The paper revolutionized the architecture of a network by connecting each layer to every other through a feed-forward model, allowing networks to be more efficient and accurate. Multilayer Perceptron (MLP) is a small feed-forward neural network, which is used to produce a final result. With the combination of these two, the research group was able to achieve the most accurate model for detecting skin cancer. 


<figure>
  <img width="742" height="335" alt="image" src="https://github.com/user-attachments/assets/c05693df-d771-4e84-b7b7-72e9ec6e2e0d" />
  <figcaption>Figure 1: High Level Diagram of CNN </figcaption>
</figure>


## Data Collection and Training
The foundation of a Model is the data which it is trained on. Researchers begin by collecting large datasets of images which contain forms of skin cancer. Each image is then labeled appropriately as a specific type, such as melanoma. Once a dataset is complete, the CNN can then use the dataset to learn minor differences between the images, in order to determine why it was labeled that way. This ultimately allows it to make its own inferences on future datapoints to determine when  there is skin cancer present. 

## Model Architecture and Classification
As shown in Figure 2, the models architecture follows a structured pipeline system. We begin in a Pre-processing stage, where each image is refined to only include the the interested area. Then, the newly formed image is passed into a Deep Feature Extraction stage, where the learning is done. The CNN will identify specific characteristics pertaining to each image, texture, color, edges and asymmetry. These features are then passed into the Classification stage, where a final decision is made, identifying whether there is cancer or not. 

<figure>
  <img width="678" height="592" alt="image" src="https://github.com/user-attachments/assets/a83d31eb-c3d8-4b73-bd0e-492354419114" />
  <figcaption>Figure 2: CNN Network Flow</figcaption>
</figure>

# Ethical and Practical Issues
The use of AI for skin cancer detection introduces several ethical and practical challenges. Data security and accuracy is one of the biggest challenges. The CNN's are trained on large datasets, images can be classified incorrectly ultimately leading the model to incorrect predictions. Another concern is Algorithmic Bias. When a model is trained only with certain skin tones, its precision will be less accurate when the tone changes. "A recent analysis of several dermatology textbooks utilized to educate dermatologists showed that dark skin images represent merely 4% to 18% of the total number of images" (4). The lack of differentiation hinders the accurate detection of cancer. Another issue is model transparency. CNN's are like a black box, we can observe the input and the output only, but the precise reasoning behind its result is unknown. Ultimately all of these aspects create a practical issue within the medical field, where each and every diagnosis can be the difference between life and death. 

# Challenges 
One last challenge arises in relations to governmental approval. Within the US, any software or device which is intended to be used in the medical field is subject to FDA regulation. This means that whenever the intended purpose is to diagnose, cure, mitigate, treat, or prevent disease, it must get governmental approval. (5). This can be a challenge, as regulations are strict, leading to products being delayed for large periods of time. 

# Conclusion
Overall, further research into this field is necessary in order to cement AI's role in the medical field. An expansion and diversification into the datasets which a model is trained on is necessary. This will ultimately result in a reduction of bias within the models, ensuring consistent performance across all demographic groups. Additionally, there should be an emphasis on AI being used as a second opinion, rather than a reliance on its prediction.

# Sources
1) https://pmc.ncbi.nlm.nih.gov/articles/PMC10252190/#B24-diagnostics-13-01911

2) https://www.sciencedirect.com/science/article/pii/S1746809422006401?casa_token=c7c_IQ6WNmUAAAAA:UrFfp2RO5fDXYRPpygwog3QjVQ-UCI15TPMrrl4duy1TGPYMsw0-UpHTBD-2vMVL8drpd4zO

3) https://www.geeksforgeeks.org/computer-vision/densenet-explained/

4) https://pmc.ncbi.nlm.nih.gov/articles/PMC10334920/

5) https://www.dermatologytimes.com/view/ai-enabled-devices-equip-pcps-to-provide-specialty-care#:~:text=Researchers%20found%20the%20FDA's%202021,DermaSensor%20Authorization