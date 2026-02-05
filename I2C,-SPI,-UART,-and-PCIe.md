## Introduction

An integrated circuit rarely works in isolation within modern electronic systems. Microcontrollers need to communicate with sensors, and processors have to communicate with memory chips peripheral devices. This communication is done through serial communication protocols that carry information sequentially over one or more signal lines. Unlike parallel communication, where many bits are sent at one time over many wires, serial protocols send bits one after the other, reducing wiring complexity and hence increasing signal integrity over long distances.

This article looks at four popular serial communication protocols: Inter-Integrated Circuit (I2C), Serial Peripheral Interface (SPI), Universal Asynchronous Receiver/transmitter (UART), and Peripheral Component Interconnect Express (PCIe). Each of these protocols has its own goals, and its unique advantages and disadvantages. Understanding these differences becomes vital for the design of embedded systems and IoT devices.

Although all four protocols transmit data serially, they were developed in response to very different technological constraints and eras. I2C, SPI, and UART emerged alongside early microcontrollers, where minimizing pin count, hardware cost, and implementation complexity were primary concerns. In contrast, PCIe was designed decades later to address the growing bandwidth demands of modern processors and high-speed peripherals. As a result, these protocols reflect fundamentally different design philosophies, ranging from simplicity and minimalism to layered architectures optimized for performance and reliability.

**Note on Terminology:** Older documentation and resources often refer to master and slave devices, but we have used controller and peripheral for the new terminology. The newly favored terms have become standard across the electronics industry, adopted by the larger standard organizations. The concepts remain the same; only the nomenclature has been changed to be more inclusive and more professional.

## Inter-Integrated Circuit (I2C)

Developed by Philips Semiconductor in 1982, I2C is a multi-controller, multi-device serial-protocol that provides inter-IC communication over short distances. The design uses just two bidirectional lines: Serial Data (SDA) and Serial Clock (SCL), thus making it very space-efficient.

With multiple peripheral devices connected to the same two wires on the I2C bus, these peripheral devices are given unique 7-bit addresses, with a provision in the I2C extension scheme for 10-bit addresses. This addressing mechanism permits the controller to choose which device it wants to receive data from. The controller commands all communication by generating clock signals on the SCL line and transmitting the target device's address over the SDA line. Once addressed, the peripheral device sends an acknowledgment bit, and then data transfer takes place.

Data is transmitted one byte at a time, with each transmission being acknowledged by the receiver. It is up to the controller to either read from or write to the peripheral device. When the communication session is over, the controller issues a STOP condition (defined as a low-to-high transition on the SDA line while SCL is high) to free the bus for other transactions.

### Advantages and Disadvantages

I2C's main advantage is its simplicity and low pin-count. Sharing the same bus with just two wires is capable of connecting dozens of devices, making this method perfect for systems with limited GPIO pin availability. This protocol can also run in multi-controller configurations where more than one controller device can control the bus, though arbitration logic is needed for such a configuration.

Nevertheless, I2C has its share of limitations. Standard mode operates at a mere 100 Kbit/s, while fast mode and high-speed mode run at 400 Kbit/s and 3.4 Mbit/s, respectively. This remains significantly slower than PCIe or SPI. Furthermore, the shared bus setup means only one device can communicate at one time, thereby posing possible bottlenecks under busy system conditions. The protocol is also prone to problems with capacitance when operating on longer cables, thus restricting practical transmission distances to only a few meters.

### Common Applications

I2C proliferation in the embedded system field is for interworking low-speed peripheral devices, especially temperature sensors, real-time clocks and calendars, EEPROM, and LCD displays. Its simplicity makes it an ideal choice for hobbyist work, such as our capstone project using the raspberry Pi.

## Serial Peripheral Interface (SPI)

SPI is a synchronous serial communication protocol for full-duplex communication between a controller and one or more peripheral devices. Unlike I2C, no single body standardized SPI; it was instead evolved as a de facto standard from implementations by Motorola and others.

SPI requires a minimum of four signal lines: Master Out Slave In (MOSI), Master In Slave Out (MISO), Serial Clock (SCLK), and Chip Select (CS). The controller generates the clock signal and controls which peripheral device is active via the CS line specific to that peripheral. Thus a system with multiple peripherals needs additional GPIO pins because every peripheral must have its own dedicated CS line.

Data transmission in SPI occurs simultaneously in both directions: while a controller sends data over MOSI, it can simultaneously receive data over MISO, with the operation being synchronized through SCLK. This full-duplex capability makes for efficient bidirectional communication without the turn-around delays present in half-duplex protocols like I2C.

### Advantages and Disadvantages
The speed and simplicity of SPI are its major benefits. SPI can achieve much higher rates at which it transmits data compared to I2C because it does not need the overhead of addressing and acknowledgment bits. SPI usually works at speeds of 10 Mbps or more. Furthermore, the protocol is much flexible with respect to to clock polarity and phase.

The most significant disadvantage of the SPI is the pin count. For every peripheral device, there will be an extra CS line, thus exhausting the GPIO pins pretty quickly in a system with many peripheral devices. Also, SPI doesn't have built-in acknowledgment; therefore, the controller cannot automatically determine whether the message was received correctly. Flow control and error checking are required at the application level when needed.

### Common Applications
SPI is frequently utilized for high-speed communication with SD cards, display controllers, and ADCs, DACs, and flash memory chips. Its speed advantage makes it suitable for applications requiring higher data transfer rates, e.g., audio processing or high-resolution displays.

## Universal Asynchronous Receiver-Transmitter (UART)

UART dates back to teleprinter systems in the 1960s and is one of the oldest serial communication protocols and the simplest. Unlike I2C and SPI, which require a shared clock signal between devices, UART is asynchronous.

The basic operation of UART communication requires two wires: TX (transmit) and RX (receive). For full-duplex communication, the TX pin of one device connects to the RX pin of the other device and vice versa. Connecting the TX pin of one device to the TX pin of another is a common error that can be frustrating. The devices must agree on several parameters beforehand: baud rate (bits per second), data bits (typically 8), stop bits (usually 1 or 2), and parity (for error checking).

UART transmission starts with a start bit (logical low), followed by the data bits, an optional parity bit, and one or more stop bits (logical high). The receiver uses the start bit to synchronize its internal clock and sample the incoming data bits at the appropriate time. Since there is no clock to synchronize between devices, good timing is essential; otherwise, if the two devices drift in terms of clock rate, data corruption may occur.

### Advantages and Disadvantages

The greatest advantage is simplicity. Two wires and no clock signal is a very simple hardware interface and very easy to design around. The point-to-point nature of the protocol further reduces complexity, since every UART connection is intended to be used between only two devices. The point-to-point nature means there is no concern about bus arbitration.

This asynchronous nature of communication is the greatest disadvantage of UART. Both devices must have identical communication parameters set, and any drift in clock will cause information to be lost. Standard baud rates range from 9600 to 115200 bps, but higher rates can certainly be attained when design calculations are conjugated and cared for. The standard UART is not built to support a multi-peripheral configuration, so to connect multiple devices you would need several TX and RX lines.

### Common Applications

UART is used for many purposes: serial consoles, GPS modules, Bluetooth modules (such as the HC-05), and communication between microcontrollers. Its simplicity makes it a widespread choice.

## Peripheral Component Interconnect Express (PCIe)

PCIe is a new, complex, and highly performant protocol. It is a successor to PCI and PCI-X, and is a high-speed serial expansion bus standard for use in (mainly) computers and servers to connect CPUs with peripheral devices such as graphic cards, SSDs, and network cards. 

PCIe defines point-to-point serial links called "lanes". Each lane consists of two differential signal pairs, one for the transmitting signal and the other for the receiving signal, making a total of 4 wires or traces in each lane. PCIe links are built from multiple lanes (x1, x4, x8, x16, or x32) that scale the bandwidth. 

The three basic layers of PCIe are: the Transaction Layer, which creates and manages the request and completion packets; the Data Link Layer, which ensures data integrity through sequence numbers and error checking; and the Physical Layer, which is responsible for the actual transmission of data as electrical signals along each lane. Communication is thus high performance and has built-in error detection and correction.

### Advantages and Disadvantages

The greatest advantage of PCIe is its immense bandwidth. PCIe 3.0 gives about 1 GB/s per lane; while PCIe 4.0 doubles this to 2 GB/s. PCIe 5.0 reaches up to 4 GB/s per lane. Therefore, the theoretical bidirectional bandwidth possible with a PCIe 5.0 x16 is up to 64 GB/s, far above any of the protocols discussed and probably beyond what most peripherals are capable of handling.

The only major disadvantage is its complexity. Sophisticated hardware and software are needed for setup; thus, it would be impractical for a simple embedded system or low-cost application. PCIe devices are also far more expensive relative to I2C or SPI peripherals. 

### Common Applications

PCI Express is the standard interface for graphics cards, NVMe solid state drives (SSDs), network interface cards, and other high-performance expansion cards in today's computers. It found its way into data centers as well, and for other telecommunications infrastructure applications that require increased bandwidth. 

## Comparison table

| Feature | I2C | SPI | UART | PCIe 5.0 |
| ------- | --- | --- | ---- | -------- |
| Wires | 2 | 4+ | 2 | Multiple lanes |
| Max Speed | 3.4 Mbps | 10+ Mbps | 115.2 kbps (typical) | 32 GT/s per lane |
| Communication | Half-duplex | Full-duplex | Full-duplex | Full-duplex |
|Topology|Multi-controller, multi-peripheral|single-controller, multi-peripheral|Point-to-point|Point-to-point|
|Synchronous|Yes|Yes|No|Yes|
| Complexity | Low | Low | Very low | high |
|Typical Range | Few meters| Few meters | Few meters | Trace-level |
|Cost|Low|Low|Low|High|

When selecting a communication protocol, several factors should guide the decision. For low-speed sensors and peripherals with limited GPIO availability, I2C offers the best balance of simplicity and functionality. When higher speeds are needed and GPIO pins are available, SPI provides superior performance. For simple point-to-point connections, particularly in configuration and debugging scenarios, UART remains the easiest option. For applications demanding extreme bandwidth and sophisticated features, PCIe is unmatched, though its complexity and cost must be justified by the requirements.

## Design Considerations and Trade-Offs in Protocol Selection

Beyond raw specifications such as speed or pin count, selecting an appropriate serial communication protocol often depends on system-level design constraints and environmental factors. Power consumption, scalability, software complexity, and reliability under real-world conditions all play important roles in determining which protocol is most suitable for a given application.

Power efficiency is a particularly important consideration in battery-powered and energy-constrained systems such as wearable devices, wireless sensors, and IoT nodes. Protocols like I2C and UART tend to be more power-efficient due to their lower operating speeds and simpler electrical requirements. SPI, while faster, may consume more power because of higher clock rates and increased pin switching activity. PCIe, with its high-speed differential signaling and sophisticated link management, is optimized for performance rather than power efficiency and is therefore unsuitable for low-power embedded applications.

Scalability and expandability are also critical factors. I2C’s addressing mechanism allows many devices to coexist on the same bus, but address conflicts and bus contention can arise as systems grow larger. SPI scales poorly in terms of pin usage, since each additional peripheral requires a separate chip-select line. UART does not scale at all beyond point-to-point links without additional hardware such as multiplexers. PCIe, by contrast, was explicitly designed for scalability, allowing systems to add or remove devices dynamically while maintaining high throughput and standardized software support.

Software and debugging complexity further distinguish these protocols. I2C and SPI typically rely on relatively simple driver implementations and are well-supported by microcontroller libraries. UART is often the easiest to debug because transmitted data can be easily monitored using basic tools such as USB-to-serial adapters or logic analyzers. PCIe, however, requires complex firmware, drivers, and operating system support, making development and debugging significantly more challenging and time-consuming.

Finally, reliability and error handling must be considered. I2C provides basic acknowledgment but lacks robust error correction, making it vulnerable in noisy environments. SPI and UART leave most error detection to higher software layers. PCIe stands apart in this respect, with built-in mechanisms for error detection, retransmission, and link training, ensuring reliable communication even at extremely high data rates.

These considerations highlight that no single protocol is universally superior. Instead, each protocol represents a carefully chosen balance of trade-offs, shaped by the technological needs of its time and the applications it was designed to serve. Engineers must therefore evaluate both technical requirements and practical constraints when integrating communication protocols into modern electronic systems.

## Conclusion
Serial communication protocols form the backbone of modern electronic systems, enabling components to exchange information efficiently. I2C, SPI, UART, and PCIe each occupy distinct niches in this ecosystem. I2C excels at connecting multiple low-speed devices with minimal wiring. SPI provides faster data transfer when pins are available and full-duplex operation is needed. UART offers unmatched simplicity for point-to-point connections. PCIe delivers exceptional performance for demanding applications in computing and data infrastructure.

Understanding the strengths and limitations of each protocol empowers engineers to make informed decisions when designing systems. As the technology continues to evolve, each of these protocols adapt and coexist, each serving the needs of different applications while together enabling the connected world today.

## References

- [Analog Devices, Intro to SPI](https://www.analog.com/en/resources/analog-dialogue/articles/introduction-to-spi-interface.html)

- [I2C bus specification and user manual](https://www.nxp.com/docs/en/user-guide/UM10204.pdf)

- [Sparkfun, Serial Peripheral Interface](https://learn.sparkfun.com/tutorials/serial-peripheral-interface-spi/all)

- [Circuit Basics, Basics of UART Communication](https://www.circuitbasics.com/basics-uart-communication/)

- [Texas Instruments, understanding the I2C bus](https://www.ti.com/lit/an/slva704/slva704.pdf )

- [Wikipedia, PCI Express](https://en.wikipedia.org/wiki/PCI_Express)

- [TechTarget, PCIe](https://www.techtarget.com/searchdatacenter/definition/PCI-Express)

- [PCI SIG, specifications](https://pcisig.com/specifications)

- [Serial Protocols Compared](https://www.embedded.com/serial-protocols-compared/)