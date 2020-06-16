## Trying out the Netmap NetDevice - Efforts and results

### What we did:
- We setup the NetmapNetDevice in our systems to test its performance on the 10Gbps NIC ports.
- Use this repository and wiki to setup Netmap codebase onto system: [Netmap repo](https://github.com/pasquimp/ns-3-dev-git/wiki). Follow the instructions and you should have a working installation.
- After that, we ran their default on/off application to test the performance. We got degraded results mentioned in the results section below.
- Netmap had provided the program([L2 Send program](https://github.com/pasquimp/ns-3-dev-git/blob/socis-next/src/fd-net-device/examples/fd-emu-send.cc)) to pump packets from L2 of the ns3 stack to see the max capacity of NetmapNetDevice. We tried running those and obtained the stats as mentioned below.
- Inspired by their design, we also wrote code for pumping packets from L2 and L3 for DpdkNetDevice, which is outlined in the wiki pages.
- Also we added program to send packets from L3 using NetmapNetDevice by using the ns3 L3 APIs like the `Send` function and constructing an IP packet and sending it via the `Send` function in a loop. Again we collected the stats and throughput mentioned below.
- Based on the stats we felt that ns3 network stack might be a bottleneck.

### Results(for Netmap):
- L2 Send: 8.7 Gbps
- L3 Send: 4.5 Gbps
- on/off Application: ~1 Gbps

### Resources:
- [Netmap repo](https://github.com/pasquimp/ns-3-dev-git/wiki).
- [Netmap Paper](https://dl.acm.org/doi/pdf/10.1145/3150928.3150966?download=true)