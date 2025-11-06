# Introduction
Instrumentation amplifiers, also called INAs, are amplifiers used to boost very small voltage differences, while ignoring unwanted noise that appears on both inputs. Compared to standard operational amplifiers (op-amps), they provide much higher input impedance, precise gain control, and strong common mode noise rejection, which makes them especially useful for measuring tiny signals in electrically noisy settings. In medical devices, INAs are essential for capturing physiological signals such as electrocardiograms (ECGs), electroencephalograms (EEGs), and electromyograms (EMGs). These signals are usually in the range of microvolts, therefore accurate and stable amplification is very important for reliable readings. For that reason, INAs have become an important part of many modern medical devices and diagnostic systems.

# Principles of Operation
An INA uses three op-amps and works by amplifying the small voltage differences between the two input signals while canceling out any voltage that both signals share. The first two op-amps act as input buffers, giving the INA a high input impedance so it doesn’t load the signal. The third op-amp produces the differential output. The overall gain is set with a single external resistor, making it simple to adjust the level of amplification with high accuracy. One of the most important specifications is the common mode rejection ratio (CMRR), which is a measure of how well the INA can block unwanted noise that appears on both inputs. This design helps INAs pick up very small physiological signals despite the existing noise, which is why they are commonly used in medical devices and monitoring equipment.

<img width="650" height="420" alt="ina" src="https://github.com/user-attachments/assets/3126d663-2c53-4bb3-ad34-b6b78c53ba2f" />

> Figure 1: A typical instrumentation amplifier topology.

<img width="634" height="144" alt="ina_eq" src="https://github.com/user-attachments/assets/74bee78a-79e3-4b5f-b31f-7242a13171a2" />

> Equation 1: Transfer function of typical instrumentation amplifier topology.