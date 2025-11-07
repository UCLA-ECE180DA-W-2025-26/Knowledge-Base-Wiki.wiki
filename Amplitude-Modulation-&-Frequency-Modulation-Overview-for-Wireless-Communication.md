# Introduction
AM (Amplitude Modulation) and FM (Frequency Modulation) are most commonly used and thought of today as settings on your car radio, and for the average citizen that is usually where their knowledge stops, but they are one of the most important innovations in the history of wireless communication. Transferring data through a wire is easy, with logic 1 represented by a voltage over a certain threshold, and low logic represented by a voltage of 0. Wireless communication requires a different approach, because the signal is travelling through free space over long areas; it can be easily affected by fading, interference, and noise. This problem led to the development of Amplitude modulation in the late 19th century and Frequency Modulation in the 1930’s, enabling reliable long distance wireless communication.

## Amplitude Modulation
AM was the first practical way to send information over radio waves and it employs a very simple strategy to do so. The original signal is in the form of a wave at a low frequency, with the peaks and valleys representing the information it's carrying. This signal is then encoded onto a much higher frequency wave called the carrier frequency. The information from the original signal is put onto the higher frequency by instantaneously varying the amplitude based on the lower frequency message signal, usually audio. This process is known as enveloping and can be seen below in figure 1. The main way AM deviates from the classical way of data transmission is that the information is being sent on a constant signal that never “turns off”, it just changes over time. More generally speaking AM transmits an analog signal vs the traditional digital signal data is usually sent through. At the receiving end there is a demodulator, which receives the carrier signal, and recovers the original signal by tracking the amplitude variations in it.

![alt](https://cmds-test.vedantu.com/prod/question-sets/94ded19b-dc90-4913-9eda-fa07cbce14fa6203236461296895656.png)

This method was very simple to implement, and also inexpensive as well as being effective at sending information across long distances but it also had some major disadvantages. The main disadvantage with AM is that the information that is encoded onto the wave is extremely susceptible to noise, static, and electrical/atmospheric interference, as these things directly affect the amplitude of the wave, which is what the data is encoded on. This leads to AM transmissions often suffering from static and a background hiss.

### Frequency Modulation
FM got developed after AM, with its main goal being to fix the pitfalls that AM faced. It shares a similar idea to amplitude modulation, but instead of changing the amplitude based on the original signal, it changes the frequency of the waveform. The encoded information instantaneously changes the frequency of the wave, with the highs of the original signal wave being represented by a high frequency, and the valleys being represented by lower frequency.

![alt](https://electronicscoach.com/wp-content/uploads/2018/10/Waveform-for-frequency-modulation.jpg)

FM fixed all the problems that AM has. This is because the majority of the disturbances, noise, or EM interference does not affect the frequency of the wave, only the amplitude. This allows the signal to be received much clearer at the receiver even if there are spikes or interruptions in the signal that affect the power. Changing the frequency is harder to implement than changing the amplitude, but this intricate system is capable of delivering significantly higher audio quality than AM. The receiver reconstructs the original signal by measuring the frequency deviations in the received waveforms.

#### AM vs. FM
FM now dominates broadcast radio because of its superior noise immunity and audio fidelity. However, AM remains relevant and is far from obsolete. It is much easier to implement AM communication systems compared to FM  communication systems, as the circuitry needed to change the amplitude of a wave based on another signal is much simpler than the circuitry needed in FM systems. It is also easier to detect a signal with simple equipment even if the signal is weak, compared to the elaborate setup you need to detect and decode FM signals. The other reason AM is still relevant in wireless communication is that it can reliably transmit information over much larger distances, this is because it transmits at lower frequencies than FM meaning the wave can propagate longer before being lost in free space. Even with these advantages, FM is by far the more popular of the two, with the main reason being the superior audio quality it can deliver, which is the most important parameter radio stations were looking at. FM dominates the commercial and broadcasting format, while AM is still widely used for long range broadcasting, aviation radio, and some forms of emergency communication.

![alt](https://upload.wikimedia.org/wikipedia/commons/thumb/4/4e/Telefunken_arc_radiotelephone.jpg/500px-Telefunken_arc_radiotelephone.jpg)

Recourses:
https://www.brighthubengineering.com/consumer-appliances-electronics/126317-the-engineering-history-of-am-radio/
https://www.geeksforgeeks.org/physics/frequency-modulation/
https://www.researchgate.net/publication/383181912_AM_MODULATION
https://link.springer.com/chapter/10.1007/978-3-030-49256-4_18
https://electronicscoach.com/wp-content/uploads/2018/10/Waveform-for-frequency-modulation.jpg
https://upload.wikimedia.org/wikipedia/commons/thumb/4/4e/Telefunken_arc_radiotelephone.jpg/500px-Telefunken_arc_radiotelephone.jpg
https://cmds-test.vedantu.com/prod/question-sets/94ded19b-dc90-4913-9eda-fa07cbce14fa6203236461296895656.png
