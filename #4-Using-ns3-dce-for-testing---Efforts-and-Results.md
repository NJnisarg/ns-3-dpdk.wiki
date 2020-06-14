## Using ns3 dce for testing - Efforts and Results

- Due to the l2 and l3 experiments, we had a thought that the ns3 might itself be a problem and it could never pump packets at 10gbps. We did not have any concrete proof though and thus needed to confirm if this was the case.
- We tried using ns3-dce and run iperf->iperf using ns3-stack as well as Linux stack to confirm if this was the case. We faced some issues with setting up and running dce but managed to do so.
- The results obtained from ns3-dce were not as expected and this caused even more confusion.

### Results (Rate:10Gbps Packet Size:1460B):
- Ns3 stack:100Mbps
- Linux stack: 315 Mbps
- iperf->iperf: 800Mbps
