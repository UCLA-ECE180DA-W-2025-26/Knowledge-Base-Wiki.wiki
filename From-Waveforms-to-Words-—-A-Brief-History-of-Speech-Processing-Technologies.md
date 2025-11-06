# Introduction
Speech processing is a broad, interdisciplinary field bringing together electrical engineers, computer scientists, and linguists to build technologies such as speech recognition, text-to-speech, and multimodal systems. Early 20th-century prototypes were largely experimental, but modern systems now power commercial assistants and translation tools. Still, the central goal remains the same: enabling machines to perceive, produce, and understand human speech.

# From Sound Waves to Spectrograms
Before speech technologies could be built, researchers first needed numerical representations of sound. The natural tool of choice was the spectrogram, revealing how speech frequencies change over time. Yet linguists and biologists argued that human perception is logarithmic—equal frequency intervals are not perceived to be equally spaced—and hearing is most sensitive between roughly 20 Hz and 20 kHz.

Motivated by the need for perception, engineers began designing filter banks for speech. Filterbanks allowed the frequency content of spectrograms to be weighted multiplicatively, by a “bank” of filters, and grouped additively into bins, thereby rescaling and redistributing frequency information to better suit a specific task. In the speech domain, the mel-scale filter bank was created to model how humans perceived pitch differences. 

<img width="653" height="339" alt="filterbank" src="https://github.com/user-attachments/assets/0f7c25d4-0ac3-43e6-8924-c68f033dc27c" />

Along with filterbank analysis, the cepstrum, sometimes described as the “Fourier transform of the Fourier transform,” was introduced as an additional mode of analysis. The source-filter model explains its motivation: the essence of the model states that the vocal cords (source) produce a signal that has periodic components in frequency and is passed through a vocal tract (filter) that gives the spectrum its overall shape. Thus, cepstral analysis separates these two effects, isolating the slow-varying envelope from rapid harmonic fluctuations. In combination with the mel filter bank, engineers used cepstral analysis to develop Mel-Frequency Cepstral Coefficients (MFCCs), which provided a compressed, perceptually motivated feature representation that became the backbone of speech recognition and synthesis for decades.

<img width="850" height="345" alt="Source-filter-model-of-speech-production" src="https://github.com/user-attachments/assets/1cd2640a-b154-46ce-9675-f6b0093cc883" />

# The Beginnings of Speech Recognition
Early attempts at speech recognition tried to match time-domain waveforms of known words to those of unknown speech. Since the same word could be spoken over varying lengths of time, researchers developed dynamic time warping (DTW), allowing feature vectors to be “stretched” or “compressed” and mapped to each other through an optimization problem. By keeping a database of feature vectors, researchers could perform template matching on unknown words.

<img width="312" height="159" alt="Dynamic_time_warping" src="https://github.com/user-attachments/assets/a411d114-6a0c-4473-a4e2-ddb1f89a5dc3" />

A more flexible statistical approach soon followed: the Hidden Markov Model (HMM). HMMs treated speech as a sequence of hidden states (such as phonemes), naturally modeling temporal uncertainty. To represent the distribution of these acoustic features (there may be variation in how same phonemes are pronounced between different people), each state used a Gaussian Mixture Model (GMM), forming the classic GMM-HMM architecture that dominated automatic speech recognition (ASR) from the 1980s through the 2010s.

<img width="732" height="347" alt="GMM-HMM-mixture-model" src="https://github.com/user-attachments/assets/2a51e0a1-90e0-4e3f-b0b9-79921e55de5a" />

Despite their success, HMM-based systems had limitations. They relied heavily on hand-engineered features like MFCCs and assumed that each frame of speech was independent of neighboring frames. In short, HMM-based systems failed to account for context.

# Early Text-to-Speech Synthesis
While speech recognition aimed to recognize words from speech, text-to-speech (TTS) sought to produce speech from words. Early systems attempted to model the speech production system directly. In the 1970s, Dennis Klatt from MIT invented a formant synthesizer—named Klatt Formant Synthesis—which utilized DSP techniques, and the aforementioned source-filter model to generate intelligible speech. This approach was termed “rule-based” because speech was synthesized from a set of parameters (formant frequencies, bandwidths, amplitudes, voicing, etc.) that were derived from linguistic and phonetic rules. Klatt Formant Synthesis offered fine-grained control over pitch, timing, and articulation, forming the foundation of early computer voices such as DECtalk. 

<img width="868" height="502" alt="parallel_formant_synthesizer" src="https://github.com/user-attachments/assets/fb28b1fb-89b4-44be-9f66-04b0aea40cc6" />

By the 1990s, concatenative synthesis replaced formant models. These systems stitched together, or concatenated, phonemes or syllables as building blocks selected from large databases, producing smoother and more natural results. However, they lacked flexibility—each new voice required an entirely new dataset. It seemed that adaptability was a tradeoff for realism.

# Voice as a Biometric
Beyond understanding what is said, speech systems also aim to recognize who is speaking. Speaker recognition encompasses two tasks: identification (determining a speaker’s identity from a set) and verification (confirming a claimed identity).
Early systems modeled each speaker’s voice with Gaussian Mixture Models (GMMs) trained on acoustic features such as MFCCs. Since these models were often huge—hundreds of dimensions when compressed into a supervector—-systems that strictly used GMMs could not be scaled. Researchers thus developed the i-vector (identity vector) framework, in which a “universal” GMM was trained on a large number of speakers. A low dimensional i-vector could then be obtained through factor analysis, allowing for the capture of speaker- and channel-dependent variability in a compressed format called an “embedding”. The i-vector framework enabled scalable comparison between the embeddings of different speakers and efficient training in early machine learning pipelines.

<img width="850" height="483" alt="Block-diagram-of-i-vector-based-speaker-recognition-system-implementation" src="https://github.com/user-attachments/assets/d5b8e8ed-f89e-4759-a7d6-2176cced9e19" />

# Deep Learning and the End-to-End Revolution
In the 2010s, a major shift occurred in speech recognition as computing power exploded: hybrid systems combining deep neural networks (DNNs) with HMMs began to outperform the older GMM-HMM frameworks for ASR. These DNN-HMM hybrids delivered significant improvements in word-error rates by better modeling the nonlinear structure of acoustic features.

From there, the field moved toward fully end-to-end architectures. Models based on Connectionist Temporal Classification (CTC), sequence-to-sequence, and attention frameworks enabled systems to map audio directly to text without requiring frame-level alignments. The popularization of transformer-based encoders, such as Whisper from OpenAI, and convolution-attention hybrids, such as Conformer, set the new standard for ASR. Neural embedding models such as x-vector and ECAPA-TDNN replaced the need for GMMs and i-vectors in the context of speaker recognition. On the synthesis side, neural vocoders, diffusion models, and flow matching models have achieved near-human realism in TTS, marking the current state of the art.

<img width="967" height="732" alt="openai_whisper" src="https://github.com/user-attachments/assets/c57bb763-d753-4d6f-8ba0-0c054a62ea34" />

Aside from the main tasks in speech processing, self-supervised learning frameworks—such as wav2vec 2.0 and HuBERT—made it possible to learn robust representations from unlabeled audio data, reducing dependence on large annotated datasets. The increased interest in self-supervised learning transformed the landscape for training speech processing pipelines and deep learning research in general.

<img width="779" height="393" alt="wav2vec2" src="https://github.com/user-attachments/assets/43964e80-c7cf-4afd-83e1-1686df4661ac" />

Looking ahead, Speech-LLMs and multimodal systems that integrate text, speech, and vision are pushing toward holistic, context-aware speech understanding and generation, where machines not only listen and speak but also interpret and interact seamlessly across modalities.

# Conclusion
The history of speech processing follows a complex story of many different disciplines and approaches. What began as separate efforts in recognition and synthesis has converged into the unified, end-to-end neural networks of today. Modern models not only perceive and produce speech but also understand context across modalities. Speech technologies are evolving beyond tools of communication toward collaborative, multimodal partners that engage with humans naturally, intelligently, and creatively.

# Sources
Filterbank Analysis: https://labrosa.ee.columbia.edu/doc/HTKBook21/node54.html  
Source-filter model diagram: https://www.researchgate.net/figure/Source-filter-model-of-speech-production_fig1_265566668  
Source-filter Model: https://en.wikipedia.org/wiki/Source%E2%80%93filter_model  
Cepstral Analysis: https://en.wikipedia.org/wiki/Cepstrum  
Dynamic Time Warping: https://en.wikipedia.org/wiki/Dynamic_time_warping  
HMMs: https://web.stanford.edu/~jurafsky/slp3/A.pdf  
GMM-HMM: https://www.researchgate.net/figure/GMM-HMM-mixture-model_fig1_349936433  
Klatt Formant Synthesis and Concatenative Synthesis: http://research.spa.aalto.fi/publications/theses/lemmetty_mst/chap5.html  
i-vector:https://www.sciencedirect.com/science/article/pii/S1877050918314042/pdf?md5=dab706b855cbd1125a2bba358ac1232a&pid=1-s2.0-S1877050918314042-main.pdf  
DNN-HMM: https://ieeexplore.ieee.org/document/5740583  
CTC: https://en.wikipedia.org/wiki/Connectionist_temporal_classification  
Attention is All You Need: https://arxiv.org/abs/1706.03762  
OpenAI Whisper: https://cdn.openai.com/papers/whisper.pdf  
Conformer: https://arxiv.org/abs/2005.08100  
x-vector: https://ieeexplore.ieee.org/document/8461375  
ECAPA-TDNN: https://arxiv.org/abs/2005.07143  
Meta wav2vec 2.0: https://arxiv.org/abs/2006.11477  
Meta HuBERT: https://arxiv.org/abs/2106.07447  
Microsoft Phi-4 Multimodal: https://arxiv.org/abs/2503.01743  