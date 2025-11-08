# Mixed-Signal AI-Accelerators

<img width="703" height="322" alt="image" src="https://github.com/user-attachments/assets/08827199-c902-49d7-86c7-19e43d7346fd" />

## Overview

Artificial intelligence has grown at a relentless rate in recent times, becoming used in every aspect of daily life. The rise of large scale deep learning models, such as LLMS like GPT, have emphasized the importance of AI use, but also the enormous energy and computational requirements it demands. These models take trillions of arithmetic operation to train, and even more memory movement, increasingly requiring more complex and optimized hardware. Even during inference, the large size of model parameters has made it difficult to run models on conventional digital processors. This has prompted research efforts into how analog and mixed-signal circuitry can help improve the computation efficiency of these neural network operations.

As these computational and energy costs increase, conventional digital hardware is hitting limits in terms of efficiency and scalability. One of the main limitations within processors and their Von-Neuman architectures is with data movement between the compute unit and memory. Each transfer of model parameters takes orders of magnitude more energy than the operations using those parameters.  This leads to inefficiencies particularly in edge devices and data centers operating at scale, where energy needs are very large. To overcome this, researchers are starting to turn to mixed-signal and analog in-memory computing that performs operations in the same place where the data is being stored. By exploiting physical circuits laws, these architectures can execute thousands of operations within the memory arrays, decreasing memory movement and energy consumption for AI computation. This article will discuss in detail how analog and mixed signal chips can help with AI acceleration.

## Core Principles

### Analog In-Memory Compute

Traditional digital accelerators fetch weights from memory, execute multiply accumulate (MAC) operations on them, and then send the results back to memory. Analog in-memory computing exploits voltage and current within these memory cells to compute operations. The foundation of In memory compute is a resistive crossbar array, where at every intersection sits a device whose programmable resistance value encodes a network weight. An input vector of voltages is applied to this array, and current flows in each device according to the resistance due to Ohms law. Each column collects the sum of currents, which represents the weighted sum of the inputs. In total, this operation is the same as a matrix-vector multiplication, but computed in analog circuitry. 

 

<img width="770" height="666" alt="image" src="https://github.com/user-attachments/assets/e6bea254-62ae-4039-9c6c-ab6aba4cb8f5" />

Figure 1: Example of crossbar matrix multiplication circuit

### Mixed Signal Dataflow

Each inference cycle follows these steps:

1. **Digital Input Preparation:**
    
    The previous neural network layer in memory produces a vector of activation values to be sent to the current layer. These inputs are stored in buffers and formatted with the same bit precision expected by the digital to analog converters. 
    
2. **Digital-to-Analog Conversion:**
    
    Each digital input value is converted into an analog voltage by a DAC. These voltages are applied to the rows of the in-memory crossbar array, stimulating the start of the matrix-vector multiplication of the neural network computation.
    
3. **Analog Computation:**
    
    The voltages are electrically affected by the conductance values of the crossbar’s memory circuit, generating column currents proportional to the weighted sums of inputs and weights. 
    
4. **Analog-to-Digital Conversion:**
    
    These column currents are then sensed and converted back into digital values using ADCs. Each converted value represents a neuron’s pre-activation output which is the total of all its weighted inputs.
    
5. **Digital Post-Processing:**
    
    The digitized outputs are then sent to digital processing units for activation functions, normalization, pooling, and inter-layer routing. These functions are better done digitally rather than in the analog domain. The results then become the set of digital inputs for the next neural network layer
    

By performing a majority of the matrix computation in memory, analog AI acceleration bypasses the energy efficiency issues described in digital accelerators. Large numbers of MAC operations can occur locally in parallel, reducing memory bandwidth requirements and energy per operation. Thus, analog accelerators can achieve extremely high throughput and energy efficiency, making them especially useful for edge AI and low-power inference applications.

## Memory Device Circuits

### SRAM

- SRAM based memory cells store data as electrical charge stored in a latch made from transistors. They are usually made of six transistors, four that make up a latch that stores the current information in memory, and two that are used for accessing through read and write operations
- Input voltage can control how much current flows through transistors, essentially performing the computation by how much current is conducted
- There are many ways to optimize these SRAM circuits. Designers can modify the cells to improve stability and enable more efficient in-memory computing within the same basic SRAM framework.
- SRAM memory offers high-speed parallel computation using standard CMOS circuitry, but is volatile with limited analog precision and higher power consumption. It is still the standard memory circuit used for Analog in-memory computation.

<img width="779" height="502" alt="image" src="https://github.com/user-attachments/assets/39f7de66-6c6c-4b9c-9706-93f80dc09ec9" />

Figure 2: Some common examples of SRAM memory layouts

<img width="427" height="251" alt="image" src="https://github.com/user-attachments/assets/23beccba-1fef-4579-b82f-fe55da5c837a" />

Figure 3: SRAM circuit schematic
Source: https://www.researchgate.net/figure/Standard-6T-SRAM-cell-circuit_fig1_301740255

### RRAM

- Resistive Random-Access Memory is a non-volatile memory circuit that stores data as different resistance states within a metal, insulator, metal structure. The resistance changes when voltage pulses move ions or form conductive filaments in the oxide layer.
- For computation, each RRAM cell’s resistance represents a neural network weight. When input voltages are applied, the resulting currents are proportional to the product of voltage and conductance, and sum along the columns.
- RRAM memory is extremely dense and energy efficient by requiring much less area. It also is non-volatile and supports massive crossbar array computation. However it has limited precision due to variation in resistance and nonlinear I-V characteristics, while also being more difficult to program/write the analog resistance values into the circuit.

<img width="1005" height="463" alt="image" src="https://github.com/user-attachments/assets/2b18ed9d-0f22-47f7-a2e0-e0722117a38f" />

Figure 4: Layout of RRAM memory 
Image Source: https://www.cnblogs.com/sasasatori/p/18265821

### Phase Change Memory (PCM)

- Phase change memory is based on phase-change material which can exist in two states: amorphous state, which has a disordered atomic structure and low resistance, and crystalline state which is an ordered lattice with high resistance.
- By applying short, controlled electric pulses, the device can be switched between these states, and can also be partially in-between states.
- Computation works in a similar way to RRAM, where voltages interact with resistance values in the cell, which cause currents to flow as an output
- PCM memory offers similar advantages to RRAM circuits as it is non-volatile and denser than SRAM circuits. Resistance values can be tuned better through partial crystallization, thus creating more linear and predictable outputs. It however has slow writing speeds, requiring heating to switch states.

## Challenges

While analog in-memory computing introduces large improvements in energy efficiency, it also introduces new challenges that don’t exist in digital accelerators. Digital hardware uses discrete mathematical operations which ensure higher precision and are less prone to noise. Analog systems use continuous electrical signals which can vary with temperature, fabrication differences, and device aging. This introduces nonlinearity and noise, restricting analog accelerators to around 4–8 bit precision while digital systems use 16–32-bit precision. And even with the ability to bypass the memory bandwidth energy efficiency issue, analog arrays require DACs and ADCs at their boundaries, which can consume a significant amount of power if not optimized.

Overall, the development in analog in-memory computing is important to achieve efficient AI inference, especially for edge devices and low-power applications.  For example, analog accelerators would be more useful for AI workloads in IoT devices, autonomous sensors, or mobile processors. Achieving digital-like precision and scalability still remains a challenge, making digital accelerators still the most flexible option for general AI uses, and in data center environments where energy efficiency isn’t a huge issue.

## Current Research Examples

Research on mixed-signal AI acceleration continues to show how useful analog computation will be for future AI inference application. IBM developed an example of an analog in-memory computing chip called IBM HERMES that was able to reach the current AI acceleration standards. This chip features 64 cores of 256 x 256 crossbar array PCM memory cells. Every core includes an ADC to convert back to the digital domain and digital processing units that handle the additional nonlinear operations such as activations and scaling. Each also has DAC programming units for writing the weights into memory before the start of computation. The chip also includes a global processor that does more complex tasks like long short-term memory (LSTM) computations and coordinates control communication across the components on the chip. This chip exemplifies a updated mixed-signal architecture that uses analog computation in PCM memory for the parallel matrix-vector computation, and then shifts to the digital domain for the other operations and control signaling.  

The chip’s testing results demonstrated that in-memory computing will be useful in real-world applications. Neural networks running on the chip were tested on the CIFAR-10 image-classification dataset, and achieved 92.81 % accuracy, which was only 1% less than the software baseline used. The chip also achieved a throughput of 400 giga-operations per second per square millimeter for 8-bit matrix multiplications which was over 15 times higher density than any previous analog in-memory computation chips. This competent accuracy level with such a drastic energy efficiency improvement highlights these chips ability to be used in specific applications where energy is a more important constraint than accuracy. 

<img width="624" height="707" alt="image" src="https://github.com/user-attachments/assets/8ae5c46b-12e7-49ed-acbc-47e0940863f2" />

Figure 5: Example of one analog compute core in IBM HERMES project chip

## References

[1] M. Le Gallo *et al.*, “A 64-core mixed-signal in-memory compute chip based on phase-change memory for deep neural network inference,” *Nature Electronics*, vol. 6, pp. 680–693, Sept. 2023, doi: 10.1038/s41928-023-01010-1. 

[2] B. Murmann, “Mixed-signal compute and memory fabrics for deep neural networks,” in *Analog Circuits for Machine Learning, Current/Voltage/Temperature Sensors, and High-speed Communication*, P. Harpe *et al.*, Eds. Springer, 2022, pp. 3–25, doi: 10.1007/978-3-030-91741-8_1. 

[3] J.-S. Seo *et al.*, “Digital versus analog artificial intelligence accelerators: Advances, trends, and emerging designs,” *IEEE Solid-State Circuits Magazine*, vol. 14, no. 3, pp. 65–85, Summer 2022, doi: 10.1109/MSSC.2022.3182935. 

[4] P. Bowen, G. Regev, N. Regev, B. U. Pedroni, E. Hanson, and Y. Chen, “Analog, in-memory compute architectures for artificial intelligence,” *arXiv preprint*, arXiv:2302.06417, Feb. 2023. 

[5] A. Redaelli, E. Petroni, and R. Annunziata, “Material and process engineering challenges in Ge-rich GST for embedded PCM,” *Materials Science in Semiconductor Processing*, vol. 137, p. 106184, 2022, doi: 10.1016/j.mssp.2021.106184. 

[6] P. Harpe, F. Sebastiano, S. Makinwa, J. M. Correll, Z. Zhang, W. D. Lu, M. P. Flynn, and Others, *Analog Circuits for Machine Learning, Current/Voltage/Temperature Sensors, and High-Speed Communication.* Cham, Switzerland: Springer Nature, 2022. doi: 10.1007/978-3-030-91741-8

[7] F. Zahoor, F. A. Hussin, U. B. Isyaku, S. Gupta, F. A. Khanday, A. Chattopadhyay, and H. Abbas, “Resistive random access memory: Introduction to device mechanism, materials and application to neuromorphic computing,” *Discover Nano*, vol. 18, no. 1, p. 36, Mar. 2023, doi: 10.1186/s11671-023-03775-y.