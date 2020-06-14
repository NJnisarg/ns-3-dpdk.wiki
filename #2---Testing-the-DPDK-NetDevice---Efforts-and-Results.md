## Testing the DPDK NetDevice - Efforts and Results

- iperf->iperf (between Generator and SUT) results in a throughput of 6.7 Gbps.
- Running OnOff application with a 1Gbps application rate on SUT and iperf on Generator saturated the 1Gbps(which was as expected).
- On increasing the application rate to 10Gbps, the throughput of UDP packets is saturated at 1Gbps.
- The pcap generated at the sender side of ns-3 showed that the packets are pumped from the sender side at 10Gbps. Initially, we thought that receiver had issues and could not receive packets at 10Gbps.
- The discussion here considers running OnOff application on SUT and iperf on Generator. Using OnOff application on SUT resulted in severe degradation of throughput and hence we did not do any further experiments on it.
- We used GDB to try and trace the path of the packet once it is received at the receiver. We were unable to find any problem here.
- We took a few more observations and figured that sender itself was unable to send packets at 10Gbps. The pcap still shows 10Gbps but that is not the actual rate of packets sent out from the NIC.
- One of the tests was to use the script dpdk-procinfo. This script shows the number of sent and received packets. Also, it shows the number of bytes sent and received. These stats are realtime and seeing this we figured that sender cannot send packets at 10Gbps.
- After this, we tried running profiling tools to measure CPU stats. We used Intel Vtune for this. The stats calculated from this show that effective server utilization was too low. 
- As the problem is now confirmed on the sending side, we tried increasing BURST_SIZE and FILE_DESCRIPTOR_SIZE. This also did not affect the statistics obtained.
- Later we found that Vtune might be itself cause performance issues on the machine and thus the results obtained from it were discarded.
- We tried using 1GBhugepages instead of the standard 4MB Hugepages. This also did not affect results much.
- Also, we tried to go on the path of considering if there is a memcopy operation involved. We found that there is indeed a packet copy taking place when the packet is sent to the NIC. 
- Also, we noticed that there were no packet drops even when the sender application was pumping at 10gbps but the sender NIC was not sending at 10Gbps. We never got to understand how is this even possible. So for example, if the sender is running for 10 seconds at 10Gbps rate, then the receiver would keep on receiving packets for about 100 seconds at 1Gbps.
