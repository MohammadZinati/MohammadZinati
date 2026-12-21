# Hi, I’m Mohammad Zinati 👋

**Hardware Development Engineer · Industrial Embedded Systems**

I design industrial PLC modules, from the first schematic and multilayer PCB layout to prototype bring-up and validation. I use simulation to guide design decisions, then check those decisions against measurements on the bench.

I’m especially interested in how PCB stackups, return paths, and power distribution affect signal integrity and electromagnetic emissions.

## Engineering notes

### [How much does PCB layer order affect radiated emissions?](https://www.linkedin.com/posts/mohammad-zinati-2222a15a_pcbdesign-hardwaredesign-emc-activity-7496639209324253184-FDD0)

I compared two four-layer stackups in Ansys SIwave, keeping the board geometry and excitation the same. At 960 MHz, the simulated far-field levels differed by about **31 dB**. The result was specific to that board, but it shows why I check layer order early in a design.

### [Can an input filter reduce noise without destabilizing a DC/DC converter?](https://www.linkedin.com/posts/mohammad-zinati-2222a15a_ltspice-based-conducted-emission-analysis-activity-7392894880601145344-s3jk)

In a six-part LTspice series, I explored conducted emissions from a TPS5430 buck converter. I compared common-mode and differential-mode filtering, then checked the filter’s output impedance against the converter’s input impedance using Middlebrook’s criterion.

## Tools I use

| Task | Tools |
| --- | --- |
| Schematic capture and multilayer PCB layout | Altium Designer |
| Circuit simulation and filter design | LTspice, PSpice |
| Signal integrity, power integrity, and EMI analysis | HyperLynx, Ansys SIwave, Cadence Sigrity |

---

Working on a similar board? [Connect with me on LinkedIn](https://www.linkedin.com/in/mohammad-zinati/) to compare simulation results and bench measurements.
