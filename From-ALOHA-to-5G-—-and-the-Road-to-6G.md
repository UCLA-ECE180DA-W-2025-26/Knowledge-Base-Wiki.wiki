# From ALOHA to 5G — and the Road to 6G

**Key takeaways**

- Wireless networks evolved from **contention** (send-and-retry) to **coordination** (scheduled, orthogonal resources).
- ALOHA never disappeared: it lives on in modern **random access** (e.g., 5G PRACH) and **grant-free** uplink patterns.
- 5G’s big leap is **spatial engineering** (massive MIMO + beams) plus a **programmable core** (slicing + edge).
- 6G likely pushes further: **sub-THz**, **cell-free/distributed MIMO**, **programmable environments (RIS)**, and **AI-native control**.

## Introduction

This article traces the evolution of wireless networking from the groundbreaking ALOHA system of the 1970s through the 5G era and into the emerging landscape of 6G. At its core, this journey reflects a fundamental shift from simple, decentralized contention-based access to highly coordinated, structured systems powered by orthogonal resources, massive MIMO, and intelligent beamforming. We explore how ALOHA's elegant simplicity—"send now, retry later"—remains relevant today as the initial handshake in modern cellular networks, while examining the radical transformations coming with 6G: sub-terahertz spectrum, cell-free architectures, reconfigurable intelligent surfaces, and AI-native control. Understanding this trajectory helps us see not just how networks became faster, but *why* they evolved the way they did and where they're headed next.

## Why ALOHA mattered

In the early 1970s, the University of Hawaiʻi’s ALOHA network let many users share one channel by transmitting whenever they had data and retrying after a random delay if a collision occurred. That mindset—contention over coordination—was wonderfully simple. It inspired Ethernet and Wi-Fi families and, even today, remains the fastest way for a device to say “hey, I’m here” without asking permission first.

The catch: when many users try at once, collisions rise quickly. That’s fine for light, sporadic traffic, but not for a city of phones streaming video. The cellular path solved this by keeping ALOHA for the first hello and relying on planned, scheduled access for everything after.

## The cellular arc

Across generations, the theme is clear: **less randomness, more orthogonality and spatial engineering**.

| Generation | Core shift | Access / scheduling idea (headline) |
|---|---|---|
| 1G–3G | Analog → digital voice/data; early packetization | Increasing coordination via time/code sharing + power control |
| 4G (LTE) | All‑IP mobile broadband | OFDM resource grid scheduled per user; MIMO becomes mainstream |
| 5G (NR) | Programmable platform (RAN + core + edge) | Flexible OFDM numerology; massive MIMO/beamforming; mixed scheduled + grant‑free uplink |

<img width="789" height="423" alt="1g-5g" src="https://github.com/user-attachments/assets/2c26e2cb-ae59-4014-a448-e962fb261454" />

## Where ALOHA still shows up in 5G

Even the most coordinated system needs a first handshake:

- **PRACH (Random Access Channel):** A phone picks a preamble and transmits it without a grant. The base station replies with timing and a temporary ID, then resolves any contention if two devices picked the same preamble.
- **Grant-free / configured-grant uplink:** For tiny, sporadic IoT payloads, 5G can skip per-packet scheduling, letting devices send immediately on configured resources. This trims latency and energy, trading a little collision risk for simplicity—very much in ALOHA's spirit.

```mermaid
sequenceDiagram
    participant UE as UE
    participant gNB as gNB

    UE->>gNB: Msg1 — PRACH preamble
    gNB-->>UE: Msg2 — Random Access Response (RAR)
    UE->>gNB: Msg3 — RRC request (scheduled)
    gNB-->>UE: Msg4 — Contention resolution
```

| Mechanism | Where it shows up | What triggers it | Collision handling | Best for |
|---|---|---|---|---|
| Pure ALOHA | Classic ALOHAnet (and “send now, retry later” ideas) | Transmit anytime | Retransmit after random delay | Very light, sporadic traffic |
| 5G PRACH random access | Initial attach, handover, (re)entry | UE sends preamble without grant | Contention resolution procedure | Fast “hello” / network entry |
| Configured grant (grant‑free) | Small uplink bursts | Preconfigured resources | Possible collisions (managed by design) | Low-latency IoT / sporadic uplink |

Once a device is in, the network flips to scheduled OFDM + (massive) MIMO for predictable latency, high spectral efficiency, and reliability.

## What 5G actually changed

- **Beams everywhere:** Massive MIMO concentrates energy toward users and reuses spectrum in space. This is how mmWave becomes practical and how sub-6 GHz cells serve many users at once.
- **Flexible numerology:** The waveform adapts to use cases: wide channels for peak rates; shorter symbols for low latency and tight control loops.
- **Three service profiles:** eMBB (broadband), URLLC (ultra-reliable low-latency), and mMTC (massive IoT) live side-by-side on the same infrastructure via network slicing.
- **Edge & cloud integration:** Compute moves closer to the user so interactive and real-time apps (AR/VR, gaming, robotics) hit their latency budgets.

In short, 5G turned the RAN + core into a programmable platform with beams, slices, and edge compute.

## 6G: What's likely next

<img width="620" height="305" alt="6g" src="https://github.com/user-attachments/assets/46db6d91-2fad-4384-9c7e-0d67b6e4a028" />


Standards aren't set yet, but the research community and industry roadmaps are converging on a handful of bets:

1. **Sub-THz spectrum** — Pushing above today's mmWave toward the low terahertz range unlocks huge contiguous bandwidths for extreme peak rates and very precise positioning/sensing. Expect narrower beams, shorter ranges, new RF silicon, and clever relays/repeaters to tame blockage.

2. **Cell-free / distributed MIMO** — Instead of one big tower with many antennas, many small access points cooperate to serve each user simultaneously. The goal is no "cell edge" at all—more uniform throughput and graceful mobility—powered by tight synchronization and fast fronthaul.

3. **Reconfigurable Intelligent Surfaces (RIS)** — Think of walls, poles, or billboards coated with low-power metasurfaces that steer or reflect radio waves. The environment becomes programmable, filling dead zones and bending energy around corners without adding a full base station.

4. **Integrated Sensing and Communications (ISAC)** — Waveforms and hardware that sense while they communicate. Networks localize devices, detect gestures, track motion, and map environments alongside data transfer—useful for robots, cars, and smart spaces.

5. **AI-native air interface** — Learning isn't just for the core anymore. Expect ML to manage beams, predict channels, compress feedback, optimize scheduling, and even decide what to transmit (task/semantic communications) instead of treating every bit as equal.

6. **Non-Terrestrial Networks (NTN)** — LEO satellites, high-altitude platforms, and UAV relays tie into terrestrial RAN so coverage becomes truly global—useful for disaster response, maritime/aviation, and rural inclusion.

7. **Sustainability and zero-energy IoT** — Dense sensor deployments only work if the network cuts energy per bit and supports battery-free devices (harvesting and backscatter). End-to-end energy accounting—from radios to transport to compute—becomes a top-level KPI.

8. **Stronger privacy and security by design** — Post-quantum cryptography, hardware roots of trust, and jamming-resilient designs move from optional to mandatory, especially as networks control infrastructure and vehicles.

## What stays the same vs. what changes (5G → 6G)

| Theme | Stays the same (principle) | Changes with 6G (direction) | Practical implication |
|---|---|---|---|
| Initial access | Random access remains the fastest way to say “hello.” | More devices + NTN links + tighter latency goals push smarter access control | Better contention management and prediction-driven access |
| Efficiency | Scheduled, orthogonal resources stay the backbone for sustained data | More “resources” become controllable: distributed antennas and programmable environments (RIS) | Scheduling extends beyond time/frequency into space and environment |
| Spatial reuse | Beams and feedback loops continue to drive spectral efficiency | Ultra‑narrow beams + cell‑free cooperation tighten synchronization needs | More calibration/sync complexity, but more uniform performance |
| System design | Reliability/security/energy always matter | Energy + security become first‑class constraints from day one | End-to-end design: radios, transport, compute, and trust chain |

## What this means for builders

- **Tiny devices:** Contention-based or configured-grant uplinks keep getting easier and cheaper.
- **Interactive systems (AR/VR, teleoperation, robotics):** Plan to use 6G’s edge + sensing capabilities, not just raw bandwidth.
- **Cities and campuses:** Expect mixes of distributed antennas, RIS panels, and edge servers—more software-defined radio spaces than traditional cell sites.
- **Global services:** NTN makes “works anywhere” a realistic target.


## Sources


N. Abramson, “THE ALOHA SYSTEM—Another alternative for computer communications,” AFIPS FJCC, 1970. https://www.eng.hawaii.edu/wp-content/uploads/2020/06/abramson19xx-THE-ALOHA-SYSTEM%E2%80%94Another-alternative-for-computer-communications.pdf

Univ. of Hawaiʻi College of Engineering, “ALOHAnet.” https://www.eng.hawaii.edu/about/history/alohanet/

IEEE Milestones (ETHW), “Ethernet LAN (1973–1985) — inspired by ALOHAnet.” 
https://ieeemilestones.ethw.org/Milestone-Proposal%3AEthernet_Local_Area_Network_%28LAN%29%2C_1973-1985

3GPP TS 38.300, “NR; Overall description; Stage-2,” Release 18. https://www.3gpp.org/ftp/Specs/archive/38_series/38.300/


3GPP/ETSI TS 38.211, “NR; Physical channels and modulation,” (PRACH details). 
https://www.etsi.org/deliver/etsi_ts/138200_138299/138211/15.03.00_60/ts_138211v150300p.pdf

3GPP/ARIB TS 38.321, “NR; MAC protocol specification,” (random access & configured-grant uplink). https://www.arib.or.jp/english/html/overview/doc/T120_T23_v2_00/2_T120/ARIB-STD-T120/Rel15/38/A38321-f90.pdf


ITU-R Recommendation M.2160, “Framework and overall objectives of IMT-2030,” 2023. 
https://www.itu.int/dms_pubrec/itu-r/rec/m/R-REC-M.2160-0-202311-I%21%21PDF-E.pdf

H.Q. Ngo et al., “Cell-Free Massive MIMO Versus Small Cells,” IEEE TWC, 2017. 
https://dl.acm.org/doi/abs/10.1109/twc.2017.2655515

C.E. Worka et al., “RIS-assisted NTN-based 6G communications: survey,” Sensors, 2024. 
https://pmc.ncbi.nlm.nih.gov/articles/PMC11548345/

A. Liu et al., “A Survey on Fundamental Limits of Integrated Sensing and Communication (ISAC),” 2022. 
https://iris.uniroma1.it/retrieve/99a30546-b1c1-42f2-b3b9-7973fd74233e/Liu_A%20Survey_2022.pdf

Nokia, “Toward a 6G AI-Native Air Interface,” white paper. 
https://www.nokia.com/asset/210299/

Z. Lu et al., “Semantics-Empowered Communications: A Tutorial-cum-Survey,” IEEE Comst., 2024. https://dl.acm.org/doi/abs/10.1109/COMST.2023.3333342

3GPP, “Non-Terrestrial Networks (Release-17) overview.” 
https://arxiv.org/pdf/1902.07678

S. Chang et al., “Development in Ambient Backscatter Communications,” IET MAP, 2023. 
https://researchportal.hw.ac.uk/files/103740184/IET_Microwaves_Antenna_Prop_-_2023_-_Chang_-_Development_in_ambient_backscatter_communications.pdf

NIST FIPS 203 & 204, “ML-KEM (Kyber) & ML-DSA (Dilithium) Post-Quantum Standards,” 2024.  https://csrc.nist.gov/pubs/fips/203/final



## Images Sources

https://tridenstechnology.com/generations-of-mobile-networks/

https://www.fierce-network.com/sponsored/6g-will-make-ubiquitous-cellular-connectivity-reality