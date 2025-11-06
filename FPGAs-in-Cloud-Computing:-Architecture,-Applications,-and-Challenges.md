# FPGAs in Cloud Computing: Architecture, Applications, and Challenges

## Introduction:

Modern cloud data centers rely on specialized hardware to accelerate workloads such as machine learning, searching databases, and network processing. These applications require a combination of high-performance computing and the flexibility to adapt as algorithms change. One solution cloud providers propose is utilizing both specialized hardware accelerators and general-purpose processors, such as the CPU (Central Processing Unit). Figure 1 demonstrates the architecture of heterogeneous computing systems that combine general-purpose processors with specialized accelerators such as GPUs (Graphics Processing Units) and FPGAs (Field Programmable Gate Arrays).


<img width="623" height="399" alt="image" src="https://github.com/user-attachments/assets/c5c2b00b-ade6-4d05-a392-1ecf3e72853b" />

**Figure 1**. General Architecture of a Heterogeneous Computing System. 

**Source**: https://doc.sling.si/en/workshops/hls-for-fpga/01-intro/02-hetero-computing/ 

One of the most adaptable accelerators is the FPGA. FPGAs are reconfigurable integrated circuits that are made up of thousands of programmable logic elements connected through a configurable routing network. After fabrication, hardware engineers can program the device to implement custom digital circuits for any application. This quality is what makes the FPGA faster, more flexible, and more energy efficient than CPUs for specialized workloads. 


<img width="774" height="400" alt="image" src="https://github.com/user-attachments/assets/9113f050-b139-48c3-9ecf-1b9f06f770c3" />

**Figure 2**. Diagram of the Zynq UltraScale+ MPSoC: FPGA-SoC

**Source**: https://www.aldec.com/en/company/blog/180--arm-based-soc-co-emulation-using-zynq-boards

Modern FPGAs often include embedded processor cores, forming an FPGA-SoC (FPGA-System on Chip) as shown in Figure 2. This allows for hardware-software co-design where acceleration can occur on the FPGA while software manages control and communication. These characteristics make the FPGA well-suited for cloud environments where workloads vary and computation must scale. This article will explore how FPGAs are being utilized in cloud environments as well as the challenges and opportunities they present. 

## FPGA Background and Overview:
At the lowest level, the FPGA is built up of a grid of configurable logic blocks (CLBs) connected by programmable routing. Each CLB contains several Adaptive Logic Modules (ALMs) as shown in Figure 3. 

The core of an ALM is the lookup table (LUT) that stores an 8-entry truth table to implement combinational logic. Each ALM also contains a full adder, multiplexors, and registers. The full adder allows for arithmetic computation, multiplexors control data flow, and registers store state for sequential logic. By reconfiguring how thousands of ALMs are interconnected, an FPGA can be programmed to implement custom hardware such as neural network accelerators, network interface cards (NICs), and various other custom hardware.


<img width="461" height="330" alt="image" src="https://github.com/user-attachments/assets/0b5526f0-5aa2-432b-bb82-944aad5df045" />

**Figure 3**. Stratix 10 FPGA and SoC ALM Block Diagram

**Source**: https://www.intel.com/content/www/us/en/docs/programmable/683458/current/adaptive-logic-module-alm.html

## Why FPGAs in the Cloud?

Cloud workloads often consist of specialized, parallel operations such as AI inference, search ranking, and encryption. CPUs provide general-purpose computation but are inefficient for highly parallel workloads. GPUs handle highly parallel workloads but lack flexibility for control-flow-heavy and custom workloads. FPGAs provide flexibility and performance to accelerate different algorithms. 

Additionally, FPGAs' reprogrammability allows for cloud providers to repurpose existing hardware as workloads evolve. The same hardware used for search ranking can be later reprogrammed for accelerated neural network inference and encryption. 

The applications of FPGAs in cloud computing environments include:
- Real-time search ranking and filtering
- Software Defined Networking (SDN) rule processing
- Machine learning inference
- Encryption and compression tasks

## Deployment Models & Cloud Architecture

### 1. On-Server PCIe Model (Microsoft’s Project Catapult)

Microsoft Azure’s initial approach in Project Catapult was to allocate one FPGA per server blade connected through PCI Express. The FPGA functions as a co-processor to accelerate latency-sensitive tasks while the CPU executes more general-purpose control tasks. Multiple FPGAs are interconnected in a torus network to share workloads across multiple racks of servers. As a result, Microsoft Azure was able to deploy FPGAs in data centers and achieve up to 95% throughput in web search services [1]. 


<img width="782" height="360" alt="image" src="https://github.com/user-attachments/assets/d5cac1b8-1ac6-4a0c-9eee-234e34be558a" />

**Figure 4**. Project Catapult datacenter topology and FPGA integration.

**Source**: https://www.microsoft.com/en-us/research/wp-content/uploads/2016/10/Cloud-Scale-Acceleration-Architecture.pdf

### 2. Network-Attached Model (“Bump in the Wire”)

Microsoft Azure later introduced a network-attached configuration that places the FPGAs between the network interface cards and the top-of-rack (TOR) switches[6]. Traffic passes through the FPGA before racing the CPU, allowing the FPGA to perform inline encryption and software-defined networking (SDN) acceleration. Microsoft shows that the bump-in-the-wire FPGA configuration maintains line-rate 40 Gb/s throughput and sub-10 µs round-trip latencies across thousands of nodes, enabling cloud services to handle more than twice the offered load compared to a purely software path [2].


<img width="496" height="245" alt="image" src="https://github.com/user-attachments/assets/0e2a7e47-e493-4149-9484-69252618526c" />

**Figure 5**. Azure SmartNIC “Bump-in-the-wire” Architecture

**Source**: https://www.microsoft.com/en-us/research/wp-content/uploads/2018/03/Azure_SmartNIC_NSDI_2018.pdf

### 3. FPGA-as-a-Service (AWS F1 Instances)

Amazon Web Services (AWS) takes a different approach to offer an FPGA as a service. Each F1 instance provides access to one or more Xilinx UltraScale+ FPGAs, which customers can program using Amazon’s hardware development kit and runtime API[4]. This allows customers to deploy custom accelerators for genomic analysis, video transcoding, and financial modeling in a virtualized cloud environment. 


<img width="596" height="333" alt="image" src="https://github.com/user-attachments/assets/eec662b8-9be0-43d7-8744-f60ad6a5e38e" />

**Figure 6**. AWS EC2 F1 Instance Architecture

**Source**: https://arxiv.org/pdf/2209.11158

## Use Cases and Real-World Examples:
- Search and Recommendation Systems: Microsoft’s FPGAs accelerate Bing’s search ranking pipeline 
- Machine Learning: Low-latency inference, such as object detection in video streams or recommendation systems
- Networking and Security: Inline encryption, compression, and deep packet inspection benefit from FPGAs’ deterministic performance
- Scientific and Financial Computing: In AWS F1, customers deploy FPGA accelerators for genome sequencing, risk modeling, and algorithmic trading.

The Future of FPGA Acceleration in Datacenters and the Cloud (Bobda et al.) notes that FPGAs increasingly serve as part of heterogeneous data centers, including CPUs, GPUs, and custom ASICs[3]. 

## Challenges and Limitations:
- **System and Design Complexity**: 
Integrating FPGAs into large-scale cloud infrastructures introduces significant architectural complexity. Each server must coordinate data movement, clock domains, and coherence between CPUs, network interfaces, and FPGA cards.

- **Security Risks**: 
In multi-tenant clouds, shared FPGA resources can expose users to side-channel attacks. Research such as SoK: On the Security Challenges and Risks of Multi-Tenant FPGAs in the Cloud (Zeitouni et al., 2020) explores solutions for secure isolation and bitstream protection [5].

- **Power and Resource Utilization**:
Deploying one FPGA per server introduces significant power and cooling demands. Each FPGA draws only tens of watts, but scaling to thousands of units results in substantial total power consumption. This demonstrates that power and resource utilization a major constraints in deploying FPGAs in the cloud.

## Conclusion:
FPGAs extend the flexibility of cloud computing. Their reconfigurable logic enables data centers to accelerate a wide range of workloads without committing to fixed silicon. Architectures such as Microsoft’s Project Catapult and AWS F1 demonstrate that programmable hardware can scale efficiently across thousands of servers. FPGAs face challenges in complexity, security, and power, but remain a key step toward a more adaptable and heterogeneous cloud.

**Word Count**: 1107

## References:

[1] https://www.microsoft.com/en-us/research/wp-content/uploads/2016/02/Catapult_ISCA_2014.pdf

[2] https://www.microsoft.com/en-us/research/wp-content/uploads/2016/10/Cloud-Scale-Acceleration-Architecture.pdf

[3] https://www.bu.edu/caadlab/Shahzad_TRETS2022.pdf

[4] https://aws.amazon.com/blogs/aws/ec2-f1-instances-with-fpgas-now-generally-available/

[5] https://arxiv.org/pdf/2009.13914](https://arxiv.org/pdf/2009.13914)

[6] https://www.microsoft.com/en-us/research/wp-content/uploads/2018/03/Azure_SmartNIC_NSDI_2018.pdf