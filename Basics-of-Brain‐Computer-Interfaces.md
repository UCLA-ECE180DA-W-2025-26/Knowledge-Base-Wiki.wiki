# Introduction

Brain-Computer Interface (BCI) provides limitless possibilities for diminishing the gap between the human mind and external world. This essentially bypasses the need to coordinate your muscles to perform desired actions. BCI operates by interpreting functional intent from the brain—patterns of neuron activations which reflect thought and intention. Extracting and processing these brain signals allows BCI to function as a utility which enhances accessibility and expands human capability, similar to how a plane enables quick and efficient travel to foreign countries. From allowing people to operate prosthetic limbs to monitoring fatigue in workers of high-intensity jobs, BCI technology has the potential to transform life in the future.

This article will investigate the underlying technology behind Brain-Computer Interfaces, the different types through which they operate, and the different applications that they can be utilized for.

# Background

One of the first experiments in controlling brain signals began in 1968 at UCLA, when Sterman and Wyrwicka measured sensorimotor rhythms (brain wave activity within 12-15 Hz range) in cats. By converting the cats’ sensorimotor rhythms into sensory feedback, the scientists developed a feedback system that rewarded the cats for generating these rhythms.

Through further experimentation, Sterman and his colleagues found that training of sensorimotor rhythms for cats increased seizure thresholds. This inspired their subsequent single-case studies on humans, which suggested that similar feedback tests on humans with epilepsy reduced the frequency of grand-mal seizures. After Sterman’s findings, many clinical trials studied the potential of neurofeedback training; however, the premature findings for single patients failed to validate in larger, controlled trials.

Despite setbacks in experiment progress, findings in BCI continued to be discovered. Studies of Event-Related Potentials (ERP), brain-electrical activities recorded in response to external or internal stimuli, paved the way towards more advanced BCI systems. L.A. Farwell and Emanuel Donchin, through their research on ERP, proposed a famous mode of stimulus representation that enabled users to select letters solely through their brain responses. Furthermore, experiments involving single-neuron recordings (measurements of the electrical activity of an individual neuron) demonstrated that animals and humans could control a cursor on a computer screen using only their brains.

Together, these studies demonstrated how conditioning of brain activity could meaningfully alter neuronal functions. This laid the groundwork for much of the research today in the field of BCIs.

# Types of Brain-Computer Interfaces

Brain-Computer Interfaces are divided into two main categories based on the way neural activities are recorded: non-invasive and invasive.

## Non-invasive

Non-invasive BCIs collect brain activity without requiring surgery. The most popular form of non-invasive systems utilize electroencephalography (EEG), which measures electrical activity by placing electrodes onto the scalp. They are mainly used to assist people with physical disabilities, such as for controlling a wheelchair or communicating letters. The general public more often uses non-invasive BCIs, as they are more accessible and inexpensive. However, they don’t offer fine-grained signal isolation like invasive systems do.

## Invasive

Invasive systems involve surgically implanted electrodes near target neurons on the cortex or deep brain structures. Some popular examples include electrocorticography (ECoG), which utilizes electrodes placed directly on the surface of the brain, and microelectrode arrays (MEA), which are implanted into neural tissue to record activity at the cellular level. Invasive BCIs offer a much higher signal-to-noise ratio than non-invasive BCIs. They also provide accurate targeting of certain cortical and subcortical areas. However, there is more risk involved, as invasive BCIs require a surgical operation and make it difficult to repair hardware for implanted systems.

There are two classes of invasive BCI systems: those that use the brain to control external signals, and those that use external signals to modulate the brain. The first class involving “control by the brain” is beneficial for patients with brain injury or strokes, as they can move robotic arms or communicate letters for functional compensation. The other class involving “modulation of the brain” helps those with neurological disorders such as Parkinson’s; these techniques combat progressively worsening brain diseases and potentially reconstruct sensory functioning.

<p align="center">
  <img src="https://cdn.ncbi.nlm.nih.gov/pmc/blobs/5b2f/7824107/ba85d4ccd8b7/brainsci-11-00043-g004.jpg?as=webp" alt="BCI diagram">
</p>

# Technology

Brain-Computer Interface (BCI) begins with signal acquisition and processing. For signal acquisition, electrical or hemodynamic (flowing of blood) activity is recorded from the brain using techniques like ECoG for invasive systems and EEG for non-invasive systems. The signals then undergo pre-processing, where band-pass filtering (typically a low-pass filter) and independent component analysis (ICA) isolates certain signal frequencies.

The next stage involves translating the processed signals into a control signal. For invasive systems, a potential algorithm used is the Kalman Filter. The Kalman Filter factors in the neuronal activity measurement to produce output control signals. It uses a Kalman Gain factor to weigh the influence of the measurement—giving more weight to the measurement when it is reliable (low noise) and relying more on the prediction (based on previous measurements) when the signal is noisy. This process allows continuous estimation of control signals, such as cursor movement, based on a trained observation model. For non-invasive systems, feature extraction and machine learning classification is utilized to predict the control signal from the measurements.

Finally, the systems translate these signals into physical or digital actions. This is achieved via a control interface which utilizes algorithms to make this specific task translation possible. For discrete BCIs (classification-based BCIs), state machines are often used to map possible sequences of actions after interpreting the decoded signals as events. For continuous control BCIs (decoded neural features represent continuous values), algorithms such as Kalman Filter decoders estimate a vector that embodies actions involving desired position, velocity, etcetera.

<p align="center">
  <img src="https://media.springernature.com/full/springer-static/image/art%3A10.1038%2Fnrneurol.2016.113/MediaObjects/41582_2016_Article_BFnrneurol2016113_Fig1_HTML.jpg?as=webp" alt="BCI diagram">
</p>

# Conclusion

Technology for Brain–Computer Interfaces (BCIs) has advanced rapidly from experimental neurophysiological studies to powerful tools. What once began as basic attempts to measure and translate brain activity has evolved into systems capable of restoring many functions to individuals with disabilities or neurological diseases. BCIs now enable users to navigate digital environments and interact directly with technology through thought alone. As research continues to refine signal decoding and improve real-time responsiveness, BCIs stand poised to transform not only rehabilitation but also the very nature of how humans connect with the digital world.

# References
- https://pmc.ncbi.nlm.nih.gov/articles/PMC7824107/
- https://cumming.ucalgary.ca/research/pediatric-bci/bci-program/what-bci
- https://www.nature.com/articles/nrneurol.2016.113
- https://www.sciencedirect.com/topics/mathematics/kalman-filtering
- https://pmc.ncbi.nlm.nih.gov/articles/PMC3304110/?utm_source=chatgpt.com