## Using ns3 dce for testing - Efforts and Results

- Due to the l2 and l3 experiments, we had a thought that the ns3 might itself be a problem and it could never pump packets at 10gbps. We did not have any concrete proof though and thus needed to confirm if this was the case.
- We tried using ns3-dce and run iperf->iperf using ns3-stack as well as Linux stack to confirm if this was the case. We faced some issues with setting up and running dce but managed to do so.

### Results (Rate:10Gbps Packet Size:1460B):
- OnOff Application:
