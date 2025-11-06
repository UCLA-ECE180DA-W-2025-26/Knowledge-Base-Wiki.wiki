# The Use of Instrumentation Amplifiers in Medical Devices

## Introduction
Instrumentation amplifiers, also called INAs, are amplifiers used to boost very small voltage differences, while ignoring unwanted noise that appears on both inputs. Compared to standard operational amplifiers (op-amps), they provide much higher input impedance, precise gain control, and strong common mode noise rejection, which makes them especially useful for measuring tiny signals in electrically noisy settings. In medical devices, INAs are essential for capturing physiological signals such as electrocardiograms (ECGs), electroencephalograms (EEGs), and electromyograms (EMGs). These signals are usually in the range of microvolts, therefore accurate and stable amplification is very important for reliable readings. For that reason, INAs have become an important part of many modern medical devices and diagnostic systems.

## Principles of Operation
An INA uses three op-amps and works by amplifying the small voltage differences between the two input signals while canceling out any voltage that both signals share. The first two op-amps act as input buffers, giving the INA a high input impedance so it doesn’t load the signal. The third op-amp produces the differential output. The overall gain is set with a single external resistor, making it simple to adjust the level of amplification with high accuracy. One of the most important specifications is the common mode rejection ratio (CMRR), which is a measure of how well the INA can block unwanted noise that appears on both inputs. This design helps INAs pick up very small physiological signals despite the existing noise, which is why they are commonly used in medical devices and monitoring equipment.

<img width="634" height="490" alt="ina" src="https://github.com/user-attachments/assets/3126d663-2c53-4bb3-ad34-b6b78c53ba2f" />

> Figure 1: A typical instrumentation amplifier topology.

<img width="634" height="144" alt="ina_eq" src="https://github.com/user-attachments/assets/74bee78a-79e3-4b5f-b31f-7242a13171a2" />

> Equation 1: Transfer function of typical instrumentation amplifier topology.

## Design Requirements
INAs in medical devices need to be very precise and reliable because they measure extremely small signals from the body. Because of this, the INA should minimize noise, have high input impedance, and offer excellent common-mode rejection, which minimizes interference from surrounding noise. It also needs stable gain and low drift to ensure that the signal stays accurate over time and across temperature changes. Since the INA receives signals from electrodes attached to the patient, safety features such as electrical isolation and input protection are very important. For wearable biomedical devices, keeping power consumption low is also important to preserve battery life. Meeting these requirements lead to clean, accurate signals, which ensures reliable monitoring and accurate diagnosis.

## Applications in Medical Devices
INAs are used in many types of medical devices that measure the electrical physiological signals from the body. One common example is the ECG, which records the electrical signals produced by the heart. The INA boosts these small signals so they can be displayed and analyzed to check heart health. An EEG measures the electrical activity of the brain. Again, the INA helps amplify these small signals from the brain. They are also used in EMG to measure muscle activity, where strong noise rejection is needed because of motion and electrical interference. In addition, INAs are found in blood pressure monitors, pulse oximeters, and biosensors, where they amplify signals from sensors or photodiodes. In all of these applications, the INA acts as the first stage that converts weak physiological signals into stronger, cleaner electrical signals for processing and interpretation.

<img width="634" height="300" alt="Screenshot 2025-11-06 at 3 27 16 PM" src="https://github.com/user-attachments/assets/5e59e24f-3187-4aa7-853f-fe5e996dc79f" />

> Figure 2: Example ECG circuit using an INA.

## Circuit Implementation Considerations
When using INAs in medical devices, the circuit must be designed carefully to keep the signal clear and stable. Because noise from power lines or motion is hard to avoid, low pass and high pass filters are used to help reduce these effects. Proper shielding and grounding also help reduce external electrical noise. The gain of the INA is usually set with resistors so that the signal strength can be accurately controlled. Some designs include calibration circuits to make sure measurements stay consistent over time. In some biomedical devices, many integrated circuits combine the INA, low pass and high pass filters, and analog-to-digital converters (ADCs) on a single chip. 

## Challenges 
Even though INAs are very useful in medical devices, there are always going to be some challenges and limitations. Small errors such as offset drift and temperature changes can affect measurement accuracy over time. Unwanted noise from the surroundings, body movement, or other sources can easily disrupt weak physiological signals. Designing wearable or portable systems requires carefully balancing power efficiency with the demands of accuracy and signal integrity. Additionally, size and cost constraints can limit the use of high performance components. 

## Future Trends and Conclusion
INAs will continue to play an important role in the future of medical devices like the ECG, EEG, and EMG. Ongoing improvements to make them more power efficient and more integrated, which is essential for the growing field of wearable medical devices. Advances in low power CMOS technology allow these INAs to run longer on batteries while maintaining high accuracy. As medical systems move toward wireless and continuous monitoring, INAs will be key to capturing clean, reliable physiological signals. In the future, they are expected to work closely with AI based signal processing to provide faster and more precise health analysis. Overall, INAs remain a vital part of modern and emerging medical devices, supporting accurate diagnosis and better patient care.

## References
https://www.electronics-tutorials.ws/opamp/instrumentation-amplifier.html
<br>https://www.analog.com/media/en/training-seminars/design-handbooks/designers-guide-instrument-amps-complete.pdf
<br>https://www.archivemarketresearch.com/reports/instrumentation-amplifiers-496704#summary
<br>https://pmc.ncbi.nlm.nih.gov/articles/PMC9961860/
<br>https://www.allaboutcircuits.com/technical-articles/practical-uses-of-instrumentation-amplifiers/
<br>https://www.robots.ox.ac.uk/~neil/teaching/lectures/med_elec/notes2.pdf

## Image and Equation References
<br>https://en.wikipedia.org/wiki/Instrumentation_amplifier
<br>https://www.circuitlab.com/circuit/9x6jt5m74u23/ecg-circuit-christopher-iuliucci/




